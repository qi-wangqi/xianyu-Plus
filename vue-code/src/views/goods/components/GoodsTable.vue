<script setup lang="ts">
import { computed, ref, onMounted, onUnmounted } from 'vue'
import { getGoodsStatusText, formatPrice } from '@/utils'
import type { GoodsItemWithConfig } from '@/api/goods'

import IconEmpty from '@/components/icons/IconEmpty.vue'
import IconTrash from '@/components/icons/IconTrash.vue'
import IconImage from '@/components/icons/IconImage.vue'
import IconCheck from '@/components/icons/IconCheck.vue'
import IconSparkle from '@/components/icons/IconSparkle.vue'

interface Props {
  goodsList: GoodsItemWithConfig[]
  loading?: boolean
  selectedGoodsIds?: string[]
  accountNames?: Record<number, string>
  showAccount?: boolean
}

interface Emits {
  (e: 'view', item: GoodsItemWithConfig): void
  (e: 'toggleAutoDelivery', item: GoodsItemWithConfig, value: boolean): void
  (e: 'toggleAutoReply', item: GoodsItemWithConfig, value: boolean): void
  (e: 'configure', item: GoodsItemWithConfig): void
  (e: 'delete', item: GoodsItemWithConfig): void
  (e: 'toggleSelect', item: GoodsItemWithConfig, selected: boolean): void
  (e: 'toggleSelectPage', selected: boolean): void
}

const props = defineProps<Props>()
const emit = defineEmits<Emits>()

const goodsKey = (item: GoodsItemWithConfig) => `${item.item.xianyuAccountId}:${item.item.xyGoodId}`
const selectedGoodsSet = computed(() => new Set(props.selectedGoodsIds || []))
const allPageSelected = computed(() => props.goodsList.length > 0
  && props.goodsList.every(item => selectedGoodsSet.value.has(goodsKey(item))))
const isGoodsSelected = (item: GoodsItemWithConfig) => selectedGoodsSet.value.has(goodsKey(item))
const accountName = (item: GoodsItemWithConfig) =>
  props.accountNames?.[item.item.xianyuAccountId] || `账号 ${item.item.xianyuAccountId}`

const isMobile = ref(false)
const checkScreenSize = () => {
  isMobile.value = window.innerWidth < 768
}

onMounted(() => {
  checkScreenSize()
  window.addEventListener('resize', checkScreenSize)
})

onUnmounted(() => {
  window.removeEventListener('resize', checkScreenSize)
})

const getStatusColor = (status: number) => {
  const info = getGoodsStatusText(status)
  switch (info.type) {
    case 'success': return '#30D158'
    case 'warning': return '#FF9F0A'
    case 'info': return 'rgba(28,28,30,.55)'
    default: return '#0A84FF'
  }
}

const getStatusBg = (status: number) => {
  const info = getGoodsStatusText(status)
  switch (info.type) {
    case 'success': return 'rgba(48,209,88,.2)'
    case 'warning': return 'rgba(255,159,10,.18)'
    case 'info': return 'rgba(120,120,128,.12)'
    default: return 'rgba(10,132,255,.15)'
  }
}

// 图片加载失败处理
const handleImgError = (e: Event) => {
  const img = e.target as HTMLImageElement
  img.style.display = 'none'
}
</script>

<template>
  <!-- Mobile: Card View -->
  <div v-if="isMobile" class="card-list" :class="{ 'card-list--loading': loading }">
    <div
      v-for="item in goodsList"
      :key="goodsKey(item)"
      class="goods-card"
      @click="emit('view', item)"
    >
      <label class="goods-card__select" @click.stop>
        <input
          class="goods-select-checkbox"
          type="checkbox"
          :checked="isGoodsSelected(item)"
          @change="emit('toggleSelect', item, ($event.target as HTMLInputElement).checked)"
        />
        <span>选择</span>
      </label>
      <!-- 图片区域（含悬浮标题） -->
      <div class="goods-card__image-wrap">
        <img
          v-if="item.item.coverPic"
          :src="item.item.coverPic"
          class="goods-card__image"
          @error="handleImgError"
        />
        <div v-else class="goods-card__image-placeholder">
          <IconImage />
        </div>

        <!-- 状态标签 -->
        <span
          class="goods-card__status"
          :style="{
            color: getStatusColor(item.item.status),
            background: getStatusBg(item.item.status)
          }"
        >
          {{ getGoodsStatusText(item.item.status).text }}
        </span>

        <!-- 玻璃渐变悬浮层：标题 + 价格 -->
        <div class="goods-card__overlay">
          <div class="goods-card__title-wrap">
            <div class="goods-card__title">{{ item.item.title }}</div>
            <div v-if="showAccount" class="goods-card__account">{{ accountName(item) }}</div>
          </div>
          <div class="goods-card__meta">
            <span class="goods-card__price">{{ formatPrice(item.item.soldPrice) }}</span>
            <div class="goods-card__tags">
              <span v-if="item.xianyuAutoDeliveryOn === 1" class="goods-card__mode-tag goods-card__mode-tag--delivery">{{ item.autoDeliveryType === 2 ? '卡密发货' : '文本发货' }}</span>
              <span v-if="item.xianyuAutoReplyOn === 1" class="goods-card__mode-tag goods-card__mode-tag--ai">AI</span>
              <span v-if="item.xianyuKeywordReplyOn === 1" class="goods-card__mode-tag goods-card__mode-tag--keyword">关键词</span>
              <span v-if="item.productDefaultReplyOn === 1" class="goods-card__mode-tag goods-card__mode-tag--default">默认回复</span>
            </div>
          </div>
        </div>
      </div>

      <!-- 底部操作栏 -->
      <div class="goods-card__actions">
        <button
          class="goods-card__action goods-card__action--config"
          @click.stop="emit('configure', item)"
        >
          <IconSparkle />
          <span>配置</span>
        </button>
        <button
          class="goods-card__action goods-card__action--delete"
          @click.stop="emit('delete', item)"
        >
          <IconTrash />
          <span>删除</span>
        </button>
      </div>
    </div>

    <!-- Empty State -->
    <div v-if="!loading && goodsList.length === 0" class="empty-state">
      <div class="empty-state__icon"><IconEmpty /></div>
      <p class="empty-state__text">暂无商品数据</p>
    </div>
  </div>

  <!-- Desktop/Tablet: Table View -->
  <div v-else class="table-container" :class="{ 'table-container--loading': loading }">
    <table class="table" v-if="goodsList.length > 0">
      <thead class="table__head">
        <tr>
          <th class="table__th table__th--select">
            <input
              class="goods-select-checkbox"
              type="checkbox"
              :checked="allPageSelected"
              aria-label="全选本页商品"
              @change="emit('toggleSelectPage', ($event.target as HTMLInputElement).checked)"
            />
          </th>
          <th class="table__th table__th--image">图片</th>
          <th class="table__th">商品标题</th>
          <th v-if="showAccount" class="table__th table__th--account">所属账号</th>
          <th class="table__th table__th--price">价格</th>
          <th class="table__th table__th--sku">规格</th>
          <th class="table__th table__th--status">状态</th>
          <th class="table__th table__th--switch">发货模式</th>
          <th class="table__th table__th--switch">回复模式</th>
          <th class="table__th table__th--actions">操作</th>
        </tr>
      </thead>
      <tbody class="table__body">
        <tr v-for="item in goodsList" :key="goodsKey(item)" class="table__tr">
          <td class="table__td table__td--select">
            <input
              class="goods-select-checkbox"
              type="checkbox"
              :checked="isGoodsSelected(item)"
              :aria-label="`选择商品 ${item.item.title}`"
              @change="emit('toggleSelect', item, ($event.target as HTMLInputElement).checked)"
            />
          </td>
          <td class="table__td table__td--image">
            <div class="goods-thumb">
              <img
                v-if="item.item.coverPic"
                :src="item.item.coverPic"
                class="goods-thumb__img"
                @error="handleImgError"
                @click="emit('view', item)"
              />
              <div v-else class="goods-thumb__placeholder">
                <IconImage />
              </div>
            </div>
          </td>
          <td class="table__td table__td--title" @click="emit('view', item)">
            <div class="goods-title-cell">
              <span class="goods-title-cell__name">{{ item.item.title }}</span>
              <span class="goods-title-cell__id">ID: {{ item.item.xyGoodId }}</span>
            </div>
          </td>
          <td v-if="showAccount" class="table__td table__td--account">
            <span class="goods-title-cell__account">{{ accountName(item) }}</span>
          </td>
          <td class="table__td table__td--price">
            <span class="price-text">{{ formatPrice(item.item.soldPrice) }}</span>
          </td>
          <td class="table__td table__td--sku">
            <span v-if="item.item.skuCount > 1" class="sku-count-tag">{{ item.item.skuCount }}规格</span>
            <span v-else class="sku-count-tag sku-count-tag--single">1</span>
          </td>
          <td class="table__td table__td--status">
            <span
              class="status-tag"
              :style="{
                color: getStatusColor(item.item.status),
                background: getStatusBg(item.item.status)
              }"
            >
              {{ getGoodsStatusText(item.item.status).text }}
            </span>
          </td>
          <td class="table__td table__td--switch">
            <span v-if="item.xianyuAutoDeliveryOn === 1" class="reply-mode-tag reply-mode-tag--delivery">{{ item.autoDeliveryType === 2 ? '卡密' : '文本' }}</span>
            <span v-else class="reply-mode-tag reply-mode-tag--off">-</span>
          </td>
          <td class="table__td table__td--switch">
            <div class="reply-mode-tags">
              <span v-if="item.xianyuAutoReplyOn === 1" class="reply-mode-tag reply-mode-tag--ai">AI</span>
              <span v-if="item.xianyuKeywordReplyOn === 1" class="reply-mode-tag reply-mode-tag--keyword">关键词</span>
              <span v-if="item.productDefaultReplyOn === 1" class="reply-mode-tag reply-mode-tag--default">默认</span>
              <span v-if="item.xianyuAutoReplyOn !== 1 && item.xianyuKeywordReplyOn !== 1 && item.productDefaultReplyOn !== 1" class="reply-mode-tag reply-mode-tag--off">-</span>
            </div>
          </td>
          <td class="table__td table__td--actions">
            <button class="table__action table__action--sync" @click="emit('configure', item)">
              <IconSparkle />
              <span>配置</span>
            </button>
            <button class="table__action table__action--detail" @click="emit('view', item)">
              <IconCheck />
              <span>详情</span>
            </button>
            <button class="table__action table__action--delete" @click="emit('delete', item)">
              <IconTrash />
              <span>删除</span>
            </button>
          </td>
        </tr>
      </tbody>
    </table>

    <!-- Empty State -->
    <div v-if="!loading && goodsList.length === 0" class="empty-state">
      <div class="empty-state__icon"><IconEmpty /></div>
      <p class="empty-state__text">暂无商品数据</p>
    </div>
  </div>
</template>

<style scoped>
/* ============================================================
   GoodsTable — 扁平化设计（统一使用 --xy-* 令牌）
   ============================================================ */

/* ============================================================
   Mobile Card View
   ============================================================ */
.card-list {
  display: flex;
  flex-direction: column;
  gap: 10px;
  padding: 16px;
  padding-bottom: 24px;
  min-height: 100%;
}

.goods-card {
  position: relative;
  background: var(--xy-surface);
  border: 1px solid var(--xy-border);
  border-radius: var(--r);
  overflow: hidden;
  transition: border-color var(--xy-transition), box-shadow var(--xy-transition);
  box-shadow: var(--xy-shadow-sm);
  cursor: pointer;
}

@media (hover: hover) {
  .goods-card:hover {
    box-shadow: var(--xy-shadow-md);
    border-color: var(--xy-border);
  }
}

.goods-card:active {
  transform: scale(0.98);
}

.goods-card__select {
  position: absolute;
  top: 10px;
  left: 10px;
  z-index: 4;
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 4px 7px;
  color: #fff;
  background: rgba(0, 0, 0, 0.42);
  border-radius: 14px;
  font-size: 11px;
  cursor: pointer;
}

.goods-select-checkbox {
  width: 16px;
  height: 16px;
  margin: 0;
  accent-color: var(--xy-info);
  cursor: pointer;
}

.goods-card__image-wrap {
  position: relative;
  width: 100%;
  height: 220px;
  background: var(--xy-surface-hover);
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.goods-card__image {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.goods-card__image-placeholder {
  color: var(--xy-text-faint);
  opacity: 0.3;
}

.goods-card__image-placeholder svg {
  width: 32px;
  height: 32px;
}

.goods-card__status {
  position: absolute;
  top: 8px;
  right: 8px;
  font-size: 11px;
  font-weight: 600;
  padding: 3px 8px;
  border-radius: 12px;
  line-height: 1;
  z-index: 2;
}

/* 渐变悬浮层（无模糊） */
.goods-card__overlay {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  z-index: 1;
  background: linear-gradient(to top, rgba(0, 0, 0, .5), rgba(0, 0, 0, 0) 55%);
}

/* 渐变过渡区：标题区域 */
.goods-card__title-wrap {
  padding: 24px 12px 6px;
}

.goods-card__title {
  font-size: 13px;
  font-weight: 600;
  color: #fff;
  line-height: 1.4;
  overflow: hidden;
  text-overflow: ellipsis;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  text-shadow: 0 1px 4px rgba(0, 0, 0, 0.4);
}

.goods-card__account {
  width: fit-content;
  margin-top: 5px;
  padding: 2px 7px;
  color: #fff;
  background: rgba(10, 132, 255, 0.78);
  border-radius: 10px;
  font-size: 10px;
  font-weight: 600;
}

/* 底部价格 + 按钮行 */
.goods-card__meta {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  padding: 6px 12px 12px;
}

.goods-card__price {
  font-size: 16px;
  font-weight: 700;
  color: #fff;
  flex-shrink: 0;
  text-shadow: 0 1px 3px rgba(0, 0, 0, 0.3);
}

.goods-card__id {
  font-size: 11px;
  color: rgba(255, 255, 255, 0.6);
  font-family: 'SF Mono', 'Menlo', monospace;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.goods-card__row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 10px;
}

.goods-card__switches {
  display: flex;
  gap: 6px;
  align-items: center;
  flex-shrink: 0;
}

.goods-card__switch {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  height: 26px;
  padding: 0 8px;
  font-size: 11px;
  font-weight: 500;
  color: rgba(255, 255, 255, 0.85);
  background: rgba(0, 0, 0, 0.35);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 13px;
  cursor: pointer;
  transition: background var(--xy-transition);
  -webkit-tap-highlight-color: transparent;
}

.goods-card__switch svg {
  width: 12px;
  height: 12px;
}

.goods-card__switch--on {
  color: #fff;
  background: rgba(52, 199, 89, 0.6);
  border-color: rgba(52, 199, 89, 0.7);
}

/* 底部操作栏 */
.goods-card__actions {
  display: flex;
  gap: 8px;
  padding: 10px 12px;
  border-top: 1px solid var(--xy-border-soft);
  background: transparent;
}

.goods-card__action {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 4px;
  flex: 1;
  height: 32px;
  font-size: 12px;
  font-weight: 500;
  border-radius: var(--r-sm);
  border: 1px solid;
  cursor: pointer;
  transition: border-color var(--xy-transition), background var(--xy-transition);
  -webkit-tap-highlight-color: transparent;
  background: transparent;
}

.goods-card__action svg {
  width: 13px;
  height: 13px;
}

.goods-card__action--config {
  color: var(--xy-info);
  border-color: rgba(45, 111, 206, .25);
}

.goods-card__action--config:hover {
  background: var(--xy-info-soft);
}

.goods-card__action--delete {
  color: var(--xy-status-danger);
  border-color: rgba(216, 60, 50, .25);
}

.goods-card__action--delete:hover {
  background: var(--xy-status-danger-soft);
}

.goods-card__action:active {
  transform: scale(0.97);
}

/* ============================================================
   Desktop Table View
   ============================================================ */
.table-container {
  min-height: 100%;
}

.table {
  width: 100%;
  border-collapse: separate;
  border-spacing: 0;
  font-size: 13px;
}

/* Table Head */
.table__head {
  position: sticky;
  top: 0;
  z-index: 10;
}

.table__th {
  text-align: left;
  padding: 12px 16px;
  font-size: 12px;
  font-weight: 600;
  color: var(--xy-ink);
  letter-spacing: .4px;
  background: var(--xy-surface-hover);
  border-bottom: 1px solid var(--xy-border);
  white-space: nowrap;
  user-select: none;
}

.table__th--select { width: 38px; padding-right: 4px; text-align: center; }
.table__th--image { width: 64px; }
.table__th--price { width: 100px; text-align: right; }
.table__th--sku { width: 70px; text-align: center; }
.table__th--status { width: 80px; }
.table__th--switch { width: 90px; text-align: center; }
.table__th--actions { width: 130px; text-align: center; }

/* Table Body */
.table__tr {
  transition: background var(--xy-transition);
}

.table__tr:not(:last-child) .table__td {
  border-bottom: 1px solid var(--xy-border-soft);
}

.table__tr:hover .table__td {
  background: var(--xy-surface-hover);
}

.table__td {
  padding: 10px 16px;
  color: var(--xy-ink);
  white-space: nowrap;
  background: transparent;
  transition: background var(--xy-transition);
  line-height: 1.5;
}

.table__td--select {
  width: 38px;
  padding-right: 4px;
  text-align: center;
}

/* Thumbnail */
.goods-thumb {
  width: 44px;
  height: 44px;
  border-radius: var(--r-sm);
  overflow: hidden;
  background: var(--xy-surface-hover);
  display: flex;
  align-items: center;
  justify-content: center;
}

.goods-thumb__img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  cursor: pointer;
  transition: transform var(--xy-transition);
}

.goods-thumb__img:hover {
  transform: scale(1.08);
}

.goods-thumb__placeholder {
  color: var(--xy-text-faint);
  opacity: 0.3;
}

.goods-thumb__placeholder svg {
  width: 18px;
  height: 18px;
}

/* Title Cell */
.table__td--title {
  cursor: pointer;
}

.goods-title-cell {
  display: flex;
  flex-direction: column;
  gap: 2px;
  min-width: 0;
}

.goods-title-cell__name {
  font-weight: 500;
  color: var(--xy-ink);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  max-width: 300px;
}

.goods-title-cell__id {
  font-size: 11px;
  color: var(--xy-text-faint);
  font-family: 'SF Mono', 'Menlo', monospace;
}

.goods-title-cell__account {
  width: fit-content;
  margin-top: 2px;
  padding: 2px 7px;
  color: var(--xy-info);
  background: var(--xy-info-soft);
  border-radius: 10px;
  font-size: 11px;
  font-weight: 600;
}

.table__th--account,
.table__td--account {
  width: 120px;
  text-align: left;
}

/* Price */
.table__td--price {
  text-align: right;
}

/* SKU Count */
.table__td--sku {
  text-align: center;
}

.sku-count-tag {
  display: inline-flex;
  align-items: center;
  padding: 2px 6px;
  font-size: 10px;
  font-weight: 500;
  border-radius: 4px;
  color: var(--xy-status-warning);
  background: var(--xy-status-warning-soft);
  white-space: nowrap;
}

.sku-count-tag--single {
  color: var(--xy-text-faint);
  background: transparent;
  font-weight: 400;
}

.price-text {
  font-size: 14px;
  font-weight: 600;
  color: var(--xy-price);
  font-variant-numeric: tabular-nums;
}

/* Status */
.status-tag {
  display: inline-flex;
  align-items: center;
  font-size: 12px;
  font-weight: 500;
  padding: 3px 10px;
  border-radius: 20px;
  line-height: 1;
}

/* Toggle Switch */
.table__td--switch {
  text-align: center;
}

.toggle-btn {
  display: inline-flex;
  align-items: center;
  background: none;
  border: none;
  cursor: pointer;
  padding: 4px;
  -webkit-tap-highlight-color: transparent;
}

.toggle-btn__track {
  width: 44px;
  height: 26px;
  border-radius: 13px;
  background: var(--xy-border);
  position: relative;
  transition: background var(--xy-transition);
  display: block;
}

.toggle-btn--on .toggle-btn__track {
  background: var(--xy-status-success);
}

.toggle-btn__thumb {
  width: 22px;
  height: 22px;
  border-radius: 50%;
  background: #fff;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.15);
  position: absolute;
  top: 2px;
  left: 2px;
  transition: transform var(--xy-transition);
}

.toggle-btn--on .toggle-btn__thumb {
  transform: translateX(18px);
}

/* Action Buttons in Table */
.table__td--actions {
  text-align: center;
}

.table__action {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 4px;
  height: 30px;
  padding: 0 8px;
  font-size: 12px;
  font-weight: 500;
  border-radius: var(--r-sm);
  border: none;
  cursor: pointer;
  transition: background var(--xy-transition);
  -webkit-tap-highlight-color: transparent;
  background: transparent;
}

.table__action svg {
  width: 13px;
  height: 13px;
}

.table__action--config {
  color: var(--xy-info);
}

.table__action--config:hover {
  background: var(--xy-info-soft);
}

.table__action--detail {
  color: var(--xy-status-success);
}

.table__action--detail:hover {
  background: var(--xy-status-success-soft);
}

.table__action--sync {
  color: var(--xy-info);
}

.table__action--sync:hover {
  background: var(--xy-info-soft);
}

.table__action--delete {
  color: var(--xy-status-danger);
}

.table__action--delete:hover {
  background: var(--xy-status-danger-soft);
}

.table__action:active {
  transform: scale(0.95);
}

/* ============================================================
   Empty State
   ============================================================ */
.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 60px 16px;
  gap: 12px;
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
  font-size: 14px;
  color: var(--xy-text-faint);
}

/* ============================================================
   Loading State
   ============================================================ */
.card-list--loading,
.table-container--loading {
  opacity: 0.5;
  pointer-events: none;
}

/* ============================================================
   Responsive
   ============================================================ */
@media screen and (max-width: 480px) {
  .card-list {
    padding: 12px;
    gap: 8px;
  }

  .goods-card__image-wrap {
    height: 190px;
  }

  .goods-card__title {
    font-size: 12px;
  }

  .goods-card__price {
    font-size: 15px;
  }

  .goods-card__switch {
    height: 24px;
    padding: 0 7px;
    font-size: 11px;
  }

  .goods-card__action {
    height: 30px;
    font-size: 11px;
  }
}

/* ============================================================
   Delivery Type Tag
   ============================================================ */
.delivery-type-tag {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 4px 10px;
  font-size: 12px;
  font-weight: 500;
  border-radius: var(--r-sm);
  white-space: nowrap;
}

.delivery-type-tag--text {
  color: var(--xy-info);
  background: var(--xy-info-soft);
}

.delivery-type-tag--kami {
  color: #9b59b6;
  background: rgba(155, 89, 182, 0.08);
}

.delivery-type-tag--off {
  color: var(--xy-text-faint);
}

.reply-mode-tags {
  display: flex;
  gap: 4px;
  justify-content: center;
  flex-wrap: wrap;
}

.reply-mode-tag {
  display: inline-flex;
  align-items: center;
  padding: 2px 6px;
  font-size: 10px;
  font-weight: 500;
  border-radius: 4px;
  white-space: nowrap;
}

.reply-mode-tag--ai {
  color: var(--xy-status-info);
  background: rgba(0, 122, 255, 0.1);
}

.reply-mode-tag--keyword {
  color: #34c759;
  background: rgba(52, 199, 89, 0.1);
}

.reply-mode-tag--default {
  color: #b7791f;
  background: rgba(237, 180, 59, 0.16);
}

.reply-mode-tag--delivery {
  color: #af52de;
  background: rgba(175, 82, 222, 0.1);
}

.reply-mode-tag--off {
  color: var(--xy-text-faint);
}

.goods-card__mode-tag {
  display: inline-flex;
  align-items: center;
  padding: 1px 5px;
  font-size: 10px;
  font-weight: 500;
  border-radius: 3px;
  white-space: nowrap;
}

.goods-card__mode-tag--ai {
  color: var(--xy-status-info);
  background: rgba(0, 122, 255, 0.1);
}

.goods-card__mode-tag--keyword {
  color: #34c759;
  background: rgba(52, 199, 89, 0.1);
}

.goods-card__mode-tag--default {
  color: #b7791f;
  background: rgba(237, 180, 59, 0.16);
}

.goods-card__mode-tag--delivery {
  color: #af52de;
  background: rgba(175, 82, 222, 0.1);
}

.goods-card__tags {
  display: flex;
  gap: 4px;
  flex-wrap: wrap;
}

.goods-card__type-tag {
  display: inline-flex;
  align-items: center;
  padding: 2px 6px;
  font-size: 10px;
  font-weight: 500;
  border-radius: 4px;
  white-space: nowrap;
}

.goods-card__type-tag--text {
  color: var(--xy-info);
  background: var(--xy-info-soft);
}

.goods-card__type-tag--kami {
  color: #9b59b6;
  background: rgba(155, 89, 182, 0.1);
}
</style>
