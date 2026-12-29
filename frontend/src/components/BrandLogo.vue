<template>
  <div class="brand-logo" :class="[`is-${theme}`, `size-${size}`]">
    <svg class="brand-mark" viewBox="0 0 48 48" aria-hidden="true">
      <defs>
        <linearGradient :id="gradId" x1="0%" y1="0%" x2="100%" y2="100%">
          <stop offset="0%" stop-color="#17615D" />
          <stop offset="55%" stop-color="#0F766E" />
          <stop offset="100%" stop-color="#115E59" />
        </linearGradient>
      </defs>
      <rect x="3" y="3" width="42" height="42" rx="12" :fill="`url(#${gradId})`" />
      <rect
        x="3.75"
        y="3.75"
        width="40.5"
        height="40.5"
        rx="11.25"
        fill="none"
        stroke="#2DD4BF"
        stroke-opacity="0.8"
        stroke-width="1.5"
      />
      <!-- 文档主体 -->
      <path
        d="M15.5 12.5h11.2l6.8 6.8v14.2a2 2 0 0 1-2 2H15.5a2 2 0 0 1-2-2v-19a2 2 0 0 1 2-2z"
        fill="none"
        stroke="#F0FDFA"
        stroke-width="2"
        stroke-linejoin="round"
      />
      <path
        d="M26.7 12.5v5.8a1 1 0 0 0 1 1h5.8"
        fill="none"
        stroke="#F0FDFA"
        stroke-width="2"
        stroke-linejoin="round"
      />
      <!-- 文档内容线条 -->
      <path
        d="M18.5 24h8.5M18.5 28h6"
        fill="none"
        stroke="#5EEAD4"
        stroke-width="2"
        stroke-linecap="round"
      />
      <!-- 检索放大镜（薄荷青点缀） -->
      <circle cx="29.5" cy="29.5" r="4.6" fill="#2DD4BF" stroke="#0F3D3E" stroke-width="1.6" />
      <path
        d="M33 33l4.6 4.6"
        fill="none"
        stroke="#2DD4BF"
        stroke-width="2.4"
        stroke-linecap="round"
      />
    </svg>
    <div class="brand-text">
      <span class="brand-name">企业私有文档库检索问答系统</span>
      <span v-if="subtitle" class="brand-sub">PRIVATE DOCUMENT RETRIEVAL &amp; QA</span>
    </div>
  </div>
</template>

<script setup>
defineProps({
  // dark：用于深色背景（文字为浅色）；light：用于浅色背景（文字为深墨绿）
  theme: { type: String, default: 'light' },
  // sm：顶栏；lg：登录页品牌区
  size: { type: String, default: 'sm' },
  subtitle: { type: Boolean, default: false },
})

const gradId = `brand-mark-grad-${Math.random().toString(36).slice(2, 9)}`
</script>

<style scoped>
.brand-logo {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  line-height: 1;
  user-select: none;
}

.brand-mark {
  flex-shrink: 0;
  filter: drop-shadow(0 2px 4px rgba(15, 61, 62, 0.22));
}

.brand-text {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.brand-name {
  font-weight: 700;
  letter-spacing: 0.5px;
  white-space: nowrap;
}

.brand-sub {
  font-size: 10px;
  letter-spacing: 1.2px;
  white-space: nowrap;
}

/* 尺寸 */
.size-sm .brand-mark {
  width: 34px;
  height: 34px;
}
.size-sm .brand-name {
  font-size: 17px;
}

.size-lg .brand-logo,
.size-lg {
  gap: 16px;
}
.size-lg .brand-mark {
  width: 68px;
  height: 68px;
}
.size-lg .brand-name {
  font-size: 28px;
  letter-spacing: 1px;
}
.size-lg .brand-sub {
  font-size: 11px;
  letter-spacing: 2px;
}

/* 深色背景配色 */
.is-dark .brand-name {
  color: #ffffff;
}
.is-dark .brand-sub {
  color: rgba(153, 246, 228, 0.82);
}

/* 浅色背景配色 */
.is-light .brand-name {
  color: var(--brand-ink);
}
.is-light .brand-sub {
  color: var(--brand-mint-deep);
}
</style>
