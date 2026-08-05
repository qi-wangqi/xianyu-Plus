<script setup lang="ts">
import { ref } from 'vue'
import { getAccountStatusText, formatTime } from '@/utils'
import type { Account } from '@/types'

import IconEdit from '@/components/icons/IconEdit.vue'
import IconTrash from '@/components/icons/IconTrash.vue'
import IconEmpty from '@/components/icons/IconEmpty.vue'
import IconLink from '@/components/icons/IconLink.vue'

type AutomationSection = 'rate' | 'flower' | 'polish'

interface Props {
  accounts: Account[]
  loading?: boolean
}

interface Emits {
  (e: 'edit', account: Account): void
  (e: 'delete', id: number): void
  (e: 'toggleEnabled', account: Account): void
  (e: 'resumeAutomation', account: Account): void
  (e: 'refreshAvatar', account: Account): void
  (e: 'connection', account: Account): void
  (e: 'automationSettings', account: Account, section: AutomationSection): void
  (e: 'polishShortcut', account: Account): void
}

const props = defineProps<Props>()
const emit = defineEmits<Emits>()

const failedAvatarIds = ref<Set<number>>(new Set())

const isEnabled = (value?: number) => value === 1
const canToggleEnabled = (account: Account) => account.status !== undefined && account.status !== null

const getInitial = (account: Account) => (account.accountNote || account.unb || '鱼').charAt(0)

const canShowAvatar = (account: Account) => Boolean(account.avatarUrl) && !failedAvatarIds.value.has(account.id)

const hideAvatar = (accountId: number) => {
  failedAvatarIds.value = new Set(failedAvatarIds.value).add(accountId)
}

const refreshAvatar = (account: Account) => {
  const next = new Set(failedAvatarIds.value)
  next.delete(account.id)
  failedAvatarIds.value = next
  emit('refreshAvatar', account)
}

const getItemPolishStatus = (account: Account) => {
  if (!isEnabled(account.itemPolishEnabled)) return '关闭'
  return account.itemPolishScheduleTime ? `开启 · ${account.itemPolishScheduleTime}` : '开启'
}

const getStatusColor = (status: number) => {
  if (status === 0) return 'var(--xy-status-muted)'
  const type = getAccountStatusText(status).type
  if (type === 'success') return 'var(--xy-status-success)'
  if (type === 'warning') return 'var(--xy-status-warning)'
  if (type === 'danger') return 'var(--xy-status-danger)'
  return 'var(--xy-status-info)'
}

const getStatusDescription = (status: number) => {
  if (status === 1) return '账号已启用 · 当前状态正常'
  if (status === 0) return '账号已禁用 · 连接与自动化已暂停'
  if (status === -2) return '账号已启用 · 等待完成平台验证'
  if (status === -1) return '账号已启用 · 请检查连接状态'
  return '账号已启用 · 请检查当前状态'
}
</script>

<template>
  <div class="account-table">
    <!-- Empty State -->
    <div v-if="!loading && accounts.length === 0" class="empty-state">
      <div class="empty-state__icon"><IconEmpty /></div>
      <p class="empty-state__text">暂无账号数据</p>
      <p class="empty-state__hint">点击右上角"扫码添加"或"手动添加"接入第一个闲鱼账号</p>
    </div>

    <!-- Account Cards -->
    <div v-else class="account-card-list" :class="{ 'account-card-list--loading': loading }">
      <article v-for="account in accounts" :key="account.id" class="account-card">
        <!-- 上行：身份 + 状态 + 自动化开关 -->
        <div class="account-card__main">
          <div class="account-card__identity">
            <span class="account-card__avatar-wrap">
              <button
                type="button"
                class="account-card__avatar"
                title="刷新闲鱼头像"
                @click="refreshAvatar(account)"
              >
                <img v-if="canShowAvatar(account)" :src="account.avatarUrl" alt="闲鱼账号头像" @error="hideAvatar(account.id)" />
                <span v-else>{{ getInitial(account) }}</span>
              </button>
              <i
                class="account-card__status-dot"
                :style="{ background: getStatusColor(account.status) }"
                :title="getAccountStatusText(account.status).text"
              ></i>
            </span>
            <div class="account-card__info">
              <strong class="account-card__name">{{ account.unb ? `账号：${account.unb}` : '未命名账号' }}</strong>
              <span class="account-card__meta">
                UNB {{ account.unb }} · ID {{ account.id }} ·
                <b :style="{ color: getStatusColor(account.status) }">{{ getAccountStatusText(account.status).text }}</b>
              </span>
            </div>
          </div>

          <div class="account-card__switches">
            <button
              type="button"
              class="auto-switch"
              :class="{ 'auto-switch--on': isEnabled(account.autoRateEnabled) }"
              title="配置自动评价"
              @click="emit('automationSettings', account, 'rate')"
            >
              <span class="auto-switch__label">评价</span>
              <span class="auto-switch__track"><i></i></span>
            </button>
            <button
              type="button"
              class="auto-switch"
              :class="{ 'auto-switch--on': isEnabled(account.autoAskFlower) }"
              title="配置自动小红花"
              @click="emit('automationSettings', account, 'flower')"
            >
              <span class="auto-switch__label">小红花</span>
              <span class="auto-switch__track"><i></i></span>
            </button>
            <button
              type="button"
              class="auto-switch"
              :class="{ 'auto-switch--on': isEnabled(account.itemPolishEnabled) }"
              title="配置每日自动擦亮"
              @click="emit('automationSettings', account, 'polish')"
            >
              <span class="auto-switch__label">擦亮</span>
              <span class="auto-switch__track"><i></i></span>
            </button>
          </div>
        </div>

        <!-- 下行：时间 + 操作 -->
        <div class="account-card__sub">
          <div class="account-card__time">
            <span>最近更新 {{ formatTime(account.updatedTime) }}</span>
            <button type="button" class="account-card__polish-link" @click="emit('polishShortcut', account)">擦亮记录</button>
          </div>
          <div class="account-card__actions">
            <button
              type="button"
              class="ac-action"
              :class="account.status === 0 ? 'ac-action--enable' : 'ac-action--warning'"
              :disabled="!canToggleEnabled(account)"
              :title="canToggleEnabled(account) ? '' : '当前账号需先处理连接或验证问题'"
              @click="emit('toggleEnabled', account)"
            >{{ account.status === 0 ? '启用账号' : '禁用账号' }}</button>
            <button type="button" class="ac-action ac-action--info" @click="emit('connection', account)">
              <IconLink /><span>账号详情</span>
            </button>
            <button type="button" class="ac-action ac-action--info" @click="emit('edit', account)">
              <IconEdit /><span>编辑</span>
            </button>
            <button type="button" class="ac-action ac-action--danger" @click="emit('delete', account.id)">
              <IconTrash /><span>删除</span>
            </button>
          </div>
        </div>
      </article>
    </div>
  </div>
</template>

<style scoped>
/* ============================================================
   AccountTable — 两行卡片（统一桌面/移动端结构）
   ============================================================ */

.account-card-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding: 2px;
}

.account-card-list--loading {
  opacity: 0.5;
  pointer-events: none;
}

.account-card {
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding: 14px 16px;
  border: 1px solid var(--xy-border-soft);
  border-radius: var(--r);
  background: var(--xy-surface);
  box-shadow: var(--xy-shadow-sm);
  transition: border-color var(--xy-transition), box-shadow var(--xy-transition);
}

@media (hover: hover) {
  .account-card:hover {
    border-color: var(--xy-border);
    box-shadow: var(--xy-shadow-md);
  }
}

/* --- 上行 --- */
.account-card__main {
  display: flex;
  align-items: center;
  gap: 16px;
  flex-wrap: wrap;
}

.account-card__identity {
  flex: 1 1 240px;
  min-width: 0;
  display: flex;
  align-items: center;
  gap: 12px;
}

.account-card__avatar-wrap {
  position: relative;
  flex: 0 0 auto;
  width: 44px;
  height: 44px;
}

.account-card__avatar {
  width: 100%;
  height: 100%;
  display: grid;
  place-items: center;
  padding: 0;
  overflow: hidden;
  border: none;
  border-radius: 50%;
  background: var(--xy-surface-hover);
  color: var(--xy-muted);
  font-size: 17px;
  font-weight: 700;
  cursor: pointer;
}

.account-card__status-dot {
  position: absolute;
  top: -2px;
  right: -2px;
  z-index: 1;
  width: 13px;
  height: 13px;
  border-radius: 50%;
  border: 2.5px solid var(--xy-surface);
  box-sizing: content-box;
}

.account-card__avatar img {
  width: 100%;
  height: 100%;
  display: block;
  object-fit: cover;
}

.account-card__avatar:focus-visible {
  outline: 2px solid var(--xy-info);
  outline-offset: 2px;
}

.account-card__info {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.account-card__name {
  color: var(--xy-ink);
  font-size: 15px;
  font-weight: 650;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.account-card__meta {
  display: block;
  min-width: 0;
  overflow: hidden;
  color: var(--xy-text-faint);
  font-size: 12px;
  font-variant-numeric: tabular-nums;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.account-card__meta b {
  font-weight: 600;
}

.account-card__switches {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-shrink: 0;
  margin-left: auto;
}

.auto-switch {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 5px 9px 5px 10px;
  border: 1px solid var(--xy-border);
  border-radius: 999px;
  background: var(--xy-surface);
  color: var(--xy-muted);
  cursor: pointer;
  font-size: 12px;
  font-weight: 500;
  transition: border-color var(--xy-transition), background var(--xy-transition), color var(--xy-transition);
  -webkit-tap-highlight-color: transparent;
}

.auto-switch__label {
  line-height: 1;
}

.auto-switch__track {
  position: relative;
  width: 30px;
  height: 18px;
  display: inline-block;
  border-radius: 999px;
  background: var(--xy-border);
  transition: background var(--xy-transition);
}

.auto-switch__track i {
  position: absolute;
  top: 2px;
  left: 2px;
  width: 14px;
  height: 14px;
  border-radius: 50%;
  background: #fff;
  box-shadow: 0 1px 2px rgba(0, 0, 0, .2);
  transition: transform var(--xy-transition);
}

.auto-switch:hover {
  background: var(--xy-surface-hover);
}

.auto-switch--on {
  border-color: rgba(22, 139, 73, .35);
  background: var(--xy-status-success-soft);
  color: var(--xy-status-success);
}

.auto-switch--on .auto-switch__track {
  background: var(--xy-status-success);
}

.auto-switch--on .auto-switch__track i {
  transform: translateX(12px);
}

/* --- 下行 --- */
.account-card__sub {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  flex-wrap: wrap;
  padding-top: 12px;
  border-top: 1px solid var(--xy-border-soft);
}

.account-card__time {
  display: flex;
  align-items: center;
  gap: 12px;
  color: var(--xy-text-faint);
  font-size: 12px;
}

.account-card__polish-link {
  padding: 0;
  border: 0;
  background: transparent;
  color: var(--xy-info);
  cursor: pointer;
  font-size: 12px;
}

.account-card__polish-link:hover {
  text-decoration: underline;
}

.account-card__actions {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

.ac-action {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 5px;
  height: 32px;
  padding: 0 12px;
  border: 1px solid var(--xy-border);
  border-radius: var(--r-sm);
  background: var(--xy-surface);
  color: var(--xy-muted);
  cursor: pointer;
  font-size: 12px;
  font-weight: 550;
  transition: border-color var(--xy-transition), background var(--xy-transition), color var(--xy-transition);
  -webkit-tap-highlight-color: transparent;
}

.ac-action svg {
  width: 14px;
  height: 14px;
}

.ac-action:disabled {
  opacity: .48;
  cursor: not-allowed;
}

.ac-action:active {
  transform: scale(0.97);
}

.ac-action--enable {
  color: var(--xy-status-success);
  border-color: rgba(22, 139, 73, .3);
  background: var(--xy-status-success-soft);
}

.ac-action--enable:hover {
  background: rgba(22, 139, 73, .14);
}

.ac-action--warning {
  color: var(--xy-status-warning);
  border-color: rgba(164, 102, 0, .3);
  background: var(--xy-status-warning-soft);
}

.ac-action--warning:hover {
  background: rgba(164, 102, 0, .14);
}

.ac-action--info {
  color: var(--xy-info);
  border-color: rgba(45, 111, 206, .28);
  background: var(--xy-info-soft);
}

.ac-action--info:hover {
  background: rgba(45, 111, 206, .14);
}

.ac-action--danger {
  color: var(--xy-status-danger);
  border-color: rgba(216, 60, 50, .28);
  background: var(--xy-status-danger-soft);
}

.ac-action--danger:hover {
  background: rgba(216, 60, 50, .14);
}

/* --- Empty State --- */
.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 60px 16px;
  gap: 10px;
}

.empty-state__icon {
  width: 48px;
  height: 48px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--xy-text-faint);
  opacity: 0.35;
}

.empty-state__icon svg {
  width: 36px;
  height: 36px;
}

.empty-state__text {
  color: var(--xy-text-faint);
  font-size: 14px;
  font-weight: 550;
}

.empty-state__hint {
  margin: 0;
  color: var(--xy-text-faint);
  font-size: 12px;
}

/* --- Responsive --- */
@media screen and (max-width: 1180px) {
  .account-card__sub {
    flex-direction: column;
    align-items: flex-start;
  }

  .account-card__actions {
    width: 100%;
  }

  .ac-action {
    flex: 1;
  }
}

@media screen and (max-width: 760px) {
  .account-card {
    padding: 12px 14px;
  }

  .account-card__main {
    gap: 12px;
  }

  .account-card__identity {
    flex: 1 1 100%;
  }

  .account-card__switches {
    width: 100%;
    margin-left: 0;
    justify-content: flex-start;
  }

  .auto-switch {
    flex: 1;
    justify-content: center;
  }

  .empty-state {
    padding: 40px 16px;
  }
}
</style>
