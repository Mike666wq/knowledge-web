<script setup>
// 窄屏边缘悬浮入口：
//   - 左边缘「目录」→ 鼠标悬停 / 点击 从左侧滑出 VitePress 侧栏（笔记树）
//   - 右边缘「本页目录」→ 鼠标悬停 / 点击 从右侧滑出大纲
// 只在 VitePress 自己隐藏了对应面板的宽度下出现（侧栏 <960、大纲 <1280），
// 面板本体复用现有 DOM，这里只负责开关状态（在 <html> 上加 class，CSS 见 custom.css）。
//
// 鼠标用 pointerenter/pointerleave（pointerType === 'mouse'）触发悬停；
// 触屏没有 hover，用 click 切换；键盘聚焦后 Enter/Space 也走 click。
import { ref, watch, onMounted, onBeforeUnmount } from 'vue'
import { useData } from 'vitepress'

const { page } = useData()

const showTreeTab = ref(false)    // <960 且页面确实有侧栏
const showOutlineTab = ref(false) // <1280 且页面确实有右侧大纲

const treeOpen = ref(false)
const outlineOpen = ref(false)
// 鼠标是否正悬停在某个按钮上（用来让“悬停已打开”时点击不再反向关闭）
const treeHovered = ref(false)
const outlineHovered = ref(false)
let closeTimer = null

let sidebarEl = null
let asideEl = null

function applyClasses() {
  const root = document.documentElement
  root.classList.toggle('edge-tree-open', treeOpen.value)
  root.classList.toggle('edge-outline-open', outlineOpen.value)
}

// watch（非 watchEffect）：SSR 阶段不执行，避免访问 document
watch([treeOpen, outlineOpen], applyClasses)

function cancelClose() { clearTimeout(closeTimer) }
// 留一点缓冲，方便鼠标从按钮移到面板上
function scheduleClose() {
  cancelClose()
  closeTimer = setTimeout(() => { treeOpen.value = false; outlineOpen.value = false }, 200)
}
function openTree() { cancelClose(); outlineOpen.value = false; treeOpen.value = true }
function openOutline() { cancelClose(); treeOpen.value = false; outlineOpen.value = true }
function toggleTree() { cancelClose(); const next = !treeOpen.value; outlineOpen.value = false; treeOpen.value = next }
function toggleOutline() { cancelClose(); const next = !outlineOpen.value; treeOpen.value = false; outlineOpen.value = next }

function onEnterTree(e) { if (e.pointerType === 'mouse') { treeHovered.value = true; openTree() } }
function onLeaveTree(e) { if (e.pointerType === 'mouse') { treeHovered.value = false; scheduleClose() } }
function onEnterOutline(e) { if (e.pointerType === 'mouse') { outlineHovered.value = true; openOutline() } }
function onLeaveOutline(e) { if (e.pointerType === 'mouse') { outlineHovered.value = false; scheduleClose() } }
// 鼠标悬停已经打开时，点击不再反向关闭；触屏/键盘没有 hover，走 toggle
function onTabClickTree() { if (!treeHovered.value) toggleTree() }
function onTabClickOutline() { if (!outlineHovered.value) toggleOutline() }

function onKeydown(e) {
  if (e.key === 'Escape') { treeOpen.value = false; outlineOpen.value = false }
}
// 面板里点了链接（站内跳转）后自动收起
function onPanelLinkClick(e) {
  if (e.target.closest('a')) { treeOpen.value = false; outlineOpen.value = false }
}

function unbindPanels() {
  sidebarEl?.removeEventListener('pointerenter', onEnterTree)
  sidebarEl?.removeEventListener('pointerleave', onLeaveTree)
  sidebarEl?.removeEventListener('click', onPanelLinkClick)
  asideEl?.removeEventListener('pointerenter', onEnterOutline)
  asideEl?.removeEventListener('pointerleave', onLeaveOutline)
  asideEl?.removeEventListener('click', onPanelLinkClick)
}

function bindPanels() {
  unbindPanels()
  sidebarEl = document.querySelector('.VPSidebar')
  asideEl = document.querySelector('.aside')
  sidebarEl?.addEventListener('pointerenter', onEnterTree)
  sidebarEl?.addEventListener('pointerleave', onLeaveTree)
  sidebarEl?.addEventListener('click', onPanelLinkClick)
  asideEl?.addEventListener('pointerenter', onEnterOutline)
  asideEl?.addEventListener('pointerleave', onLeaveOutline)
  asideEl?.addEventListener('click', onPanelLinkClick)
}

// 重新探测 DOM + 视口宽度（挂载、resize、路由切换后都调用）
function refresh() {
  bindPanels()
  const vw = window.innerWidth
  showTreeTab.value = !!sidebarEl && vw < 960
  showOutlineTab.value = !!asideEl && vw < 1280
  if (!showTreeTab.value) treeOpen.value = false
  if (!showOutlineTab.value) outlineOpen.value = false
  applyClasses()
}

onMounted(() => {
  refresh()
  window.addEventListener('resize', refresh)
  window.addEventListener('keydown', onKeydown)
})

// SPA 路由切换后 VitePress 可能重渲染侧栏/大纲，等一帧再重新绑定
watch(() => page.value.relativePath, () => { requestAnimationFrame(refresh) })

onBeforeUnmount(() => {
  cancelClose()
  unbindPanels()
  window.removeEventListener('resize', refresh)
  window.removeEventListener('keydown', onKeydown)
  document.documentElement.classList.remove('edge-tree-open', 'edge-outline-open')
})
</script>

<template>
  <button
    v-if="showTreeTab"
    type="button"
    class="edge-tab edge-tab--left"
    :class="{ 'is-open': treeOpen }"
    :aria-expanded="treeOpen"
    aria-label="展开 / 收起目录树"
    @pointerenter="onEnterTree"
    @pointerleave="onLeaveTree"
    @click="onTabClickTree"
  >
    <svg viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round">
      <line x1="4" y1="6" x2="20" y2="6" />
      <line x1="4" y1="12" x2="20" y2="12" />
      <line x1="4" y1="18" x2="20" y2="18" />
    </svg>
    <span class="edge-tab__text">目录</span>
  </button>

  <button
    v-if="showOutlineTab"
    type="button"
    class="edge-tab edge-tab--right"
    :class="{ 'is-open': outlineOpen }"
    :aria-expanded="outlineOpen"
    aria-label="展开 / 收起本页目录"
    @pointerenter="onEnterOutline"
    @pointerleave="onLeaveOutline"
    @click="onTabClickOutline"
  >
    <span class="edge-tab__text">本页目录</span>
    <svg viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round">
      <line x1="4" y1="6" x2="16" y2="6" />
      <line x1="8" y1="12" x2="20" y2="12" />
      <line x1="4" y1="18" x2="16" y2="18" />
    </svg>
  </button>
</template>

<style scoped>
.edge-tab {
  position: fixed;
  top: 50%;
  z-index: 47;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  padding: 10px 8px;
  border: 0.5px solid var(--vp-c-divider);
  background: var(--vp-c-bg-soft, #fff);
  color: var(--vp-c-text-2);
  font-size: 12px;
  font-weight: 600;
  line-height: 1;
  cursor: pointer;
  box-shadow: 0 4px 18px rgba(0, 0, 0, 0.12);
  transition: color 0.2s ease, background 0.2s ease, transform 0.2s ease;
}

.edge-tab:hover,
.edge-tab.is-open {
  color: var(--vp-c-brand-1);
  background: var(--vp-c-bg);
}

.edge-tab__text {
  writing-mode: vertical-rl;
  letter-spacing: 0.08em;
}

.edge-tab--left {
  left: 0;
  transform: translateY(-50%);
  border-left: none;
  border-radius: 0 12px 12px 0;
}
.edge-tab--left:hover { transform: translateY(-50%) translateX(2px); }

.edge-tab--right {
  right: 0;
  transform: translateY(-50%);
  border-right: none;
  border-radius: 12px 0 0 12px;
}
.edge-tab--right:hover { transform: translateY(-50%) translateX(-2px); }

@media (max-width: 480px) {
  .edge-tab { font-size: 11px; padding: 8px 6px; }
}
</style>
