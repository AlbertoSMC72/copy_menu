<template>
  <div class="content-creator">
    <!-- Header bar -->
    <div class="cc-header-bar">
      <div class="cc-brand">
        <svg width="18" height="18" viewBox="0 0 18 18" fill="none">
          <path
            d="M1.4 18L0 16.6L10.25 6.35C9.95 5.65 9.90833 4.85833 10.125 3.975C10.3417 3.09167 10.8167 2.3 11.55 1.6C12.4333 0.716667 13.4167 0.2 14.5 0.05C15.5833 -0.1 16.4667 0.166667 17.15 0.85C17.8333 1.53333 18.1 2.41667 17.95 3.5C17.8 4.58333 17.2833 5.56667 16.4 6.45C15.7 7.18333 14.9083 7.65833 14.025 7.875C13.1417 8.09167 12.35 8.05 11.65 7.75L10.4 9L18 16.6L16.6 18L9 10.45L1.4 18ZM4.35 9.45L1.35 6.45C0.45 5.55 0 4.475 0 3.225C0 1.975 0.45 0.9 1.35 0L7.55 6.25L4.35 9.45Z"
            fill="#8C4A00"
          />
        </svg>
        <span>Como en casa</span>
      </div>
    </div>

    <!-- Body -->
    <div class="cc-body">
      <!-- Title section -->
      <div class="cc-title-section">
        <span class="cc-eyebrow">Content Creator</span>
        <h1 class="cc-title">Generate Daily Share</h1>
        <p class="cc-subtitle">
          Preview and share your daily specials with your community across social platforms.
        </p>
      </div>

      <!-- Preview + actions -->
      <div class="cc-main">
        <!-- WhatsApp preview card -->
        <div class="cc-preview-outer">
          <div class="cc-preview-inner">
            <!-- Decorative glow -->
            <div class="cc-glow"></div>

            <!-- WA Label -->
            <div class="cc-wa-label">
              <svg width="8" height="8" viewBox="0 0 8 8" fill="none">
                <rect width="8" height="8" rx="4" fill="#705900" />
              </svg>
              <span>WhatsApp Preview</span>
            </div>

            <!-- Preview content -->
            <div class="cc-preview-content" v-if="generatedText">
              <div
                v-for="(line, i) in parsedLines"
                :key="i"
                class="cc-preview-line"
                :class="line.type"
                v-html="line.html"
              ></div>
            </div>
            <div class="cc-preview-empty" v-else>
              <p>
                Agrega platillos al menú y presiona <strong>"Generar menu"</strong> para ver el
                preview aquí.
              </p>
            </div>
          </div>
        </div>

        <!-- Action buttons -->
        <div class="cc-actions">
          <button class="cc-copy-btn" :class="{ copied }" @click="copy">
            <svg width="17" height="20" viewBox="0 0 17 20" fill="none">
              <path
                d="M6 16C5.45 16 4.97917 15.8042 4.5875 15.4125C4.19583 15.0208 4 14.55 4 14V2C4 1.45 4.19583 0.979167 4.5875 0.5875C4.97917 0.195833 5.45 0 6 0H15C15.55 0 16.0208 0.195833 16.4125 0.5875C16.8042 0.979167 17 1.45 17 2V14C17 14.55 16.8042 15.0208 16.4125 15.4125C16.0208 15.8042 15.55 16 15 16H6ZM6 14H15V2H6V14ZM2 20C1.45 20 0.979167 19.8042 0.5875 19.4125C0.195833 19.0208 0 18.55 0 18V4H2V18H13V20H2Z"
                fill="#FFF0E7"
              />
            </svg>
            <span>{{ copied ? '¡Copiado!' : 'Copy Text' }}</span>
          </button>
          <button class="cc-modify-btn">
            <svg width="18" height="18" viewBox="0 0 18 18" fill="none">
              <path
                d="M2 16H3.425L13.2 6.225L11.775 4.8L2 14.575V16ZM0 18V13.75L13.2 0.575C13.4 0.391667 13.6208 0.25 13.8625 0.15C14.1042 0.05 14.3583 0 14.625 0C14.8917 0 15.15 0.05 15.4 0.15C15.65 0.25 15.8667 0.4 16.05 0.6L17.425 2C17.625 2.18333 17.7708 2.4 17.8625 2.65C17.9542 2.9 18 3.15 18 3.4C18 3.66667 17.9542 3.92083 17.8625 4.1625C17.7708 4.40417 17.625 4.825 17.425 4.825L4.25 18H0ZM12.475 5.525L11.775 4.8L13.2 6.225L12.475 5.525Z"
                fill="#2E2F2F"
              />
            </svg>
            <span>Modify Selection</span>
          </button>
        </div>
      </div>

      <!-- Quick Share -->
      <div class="cc-quick-share">
        <div class="cc-qs-header">Quick Share</div>
        <div class="cc-qs-list">
          <!-- WhatsApp Business -->
          <div class="cc-qs-item">
            <div class="cc-qs-left">
              <div class="cc-qs-icon cc-qs-wa">
                <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
                  <path
                    d="M0 20V2C0 1.45 0.195833 0.979167 0.5875 0.5875C0.979167 0.195833 1.45 0 2 0H18C18.55 0 19.0208 0.195833 19.4125 0.5875C19.8042 0.979167 20 1.45 20 2V14C20 14.55 19.8042 15.0208 19.4125 15.4125C19.0208 15.8042 18.55 16 18 16H4L0 20ZM4 12H12V10H4V12ZM4 9H16V7H4V9ZM4 6H16V4H4V6Z"
                    fill="#25D366"
                  />
                </svg>
              </div>
              <div>
                <div class="cc-qs-name">WhatsApp Business</div>
                <div class="cc-qs-desc">Send to broadcast list</div>
              </div>
            </div>
            <svg width="8" height="12" viewBox="0 0 8 12" fill="none">
              <path d="M4.6 6L0 1.4L1.4 0L7.4 6L1.4 12L0 10.6L4.6 6Z" fill="#5B5B5B" />
            </svg>
          </div>
          <!-- Instagram Stories -->
          <div class="cc-qs-item">
            <div class="cc-qs-left">
              <div class="cc-qs-icon cc-qs-ig">
                <svg width="20" height="18" viewBox="0 0 20 18" fill="none">
                  <path
                    d="M10 14.5C11.25 14.5 12.3125 14.0625 13.1875 13.1875C14.0625 12.3125 14.5 11.25 14.5 10C14.5 8.75 14.0625 7.6875 13.1875 6.8125C12.3125 5.9375 11.25 5.5 10 5.5C8.75 5.5 7.6875 5.9375 6.8125 6.8125C5.9375 7.6875 5.5 8.75 5.5 10C5.5 11.25 5.9375 12.3125 6.8125 13.1875C7.6875 14.0625 8.75 14.5 10 14.5ZM10 12.5C9.3 12.5 8.70833 12.2583 8.225 11.775C7.74167 11.2917 7.5 10.7 7.5 10C7.5 9.3 7.74167 8.70833 8.225 8.225C8.70833 7.74167 9.3 7.5 10 7.5C10.7 7.5 11.2917 7.74167 11.775 8.225C12.2583 8.70833 12.5 9.3 12.5 10C12.5 10.7 12.2583 11.2917 11.775 11.775C11.2917 12.2583 10.7 12.5 10 12.5ZM2 18C1.45 18 0.979167 17.8042 0.5875 17.4125C0.195833 17.0208 0 16.55 0 16V4C0 3.45 0.195833 2.97917 0.5875 2.5875C0.979167 2.19583 1.45 2 2 2H5.15L7 0H13L14.85 2H18C18.55 2 19.0208 2.19583 19.4125 2.5875C19.8042 2.97917 20 3.45 20 4V16C20 16.55 19.8042 17.0208 19.4125 17.4125C19.0208 17.8042 18.55 18 18 18H2ZM2 16H18V4H13.95L12.125 2H7.875L6.05 4H2V16Z"
                    fill="#E1306C"
                  />
                </svg>
              </div>
              <div>
                <div class="cc-qs-name">Instagram Stories</div>
                <div class="cc-qs-desc">Generate Story Layout</div>
              </div>
            </div>
            <svg width="8" height="12" viewBox="0 0 8 12" fill="none">
              <path d="M4.6 6L0 1.4L1.4 0L7.4 6L1.4 12L0 10.6L4.6 6Z" fill="#5B5B5B" />
            </svg>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  dishes: Array,
  generatedText: String,
})
const emit = defineEmits(['copy'])

const copied = ref(false)

function copy() {
  emit('copy')
  copied.value = true
  setTimeout(() => (copied.value = false), 2000)
}

const parsedLines = computed(() => {
  if (!props.generatedText) return []
  return props.generatedText.split('\n').map((line) => {
    if (!line.trim()) return { type: 'empty', html: '&nbsp;' }
    if (line.startsWith('¡Buenos días')) return { type: 'greeting', html: line }
    if (line.startsWith('Estos son')) {
      const html = line.replace(
        'Como en casa',
        '<strong style="color:#8C4A00">Como en casa</strong>',
      )
      return { type: 'intro', html }
    }
    if (line.startsWith('✦')) {
      const rest = line.slice(1).trim()
      const colonIdx = rest.indexOf(':')
      if (colonIdx !== -1) {
        const bold = rest.slice(0, colonIdx + 1)
        const normal = rest.slice(colonIdx + 1)
        return {
          type: 'item',
          html: `<span style="color:#705900">✦</span> <strong>${bold}</strong>${normal}`,
        }
      }
      return { type: 'item', html: `<span style="color:#705900">✦</span> ${rest}` }
    }
    if (line.startsWith('  ')) return { type: 'sub', html: line.trim() }
    if (line.startsWith('¡Te esperamos')) return { type: 'cta', html: line }
    return { type: 'normal', html: line }
  })
})
</script>

<style scoped>
.content-creator {
  width: 770px;
  min-width: 770px;
  min-height: 100vh;
  background: #f8f6f5;
  display: flex;
  flex-direction: column;
}

/* Header */
.cc-header-bar {
  height: 64px;
  padding: 0 24px;
  background: linear-gradient(180deg, #f2f0f0 0%, rgba(242, 240, 240, 0) 100%), #f8f6f5;
  display: flex;
  align-items: center;
}
.cc-brand {
  display: flex;
  align-items: center;
  gap: 12px;
}
.cc-brand span {
  color: #8c4a00;
  font-size: 18px;
  font-family: 'Plus Jakarta Sans', sans-serif;
  font-weight: 700;
  line-height: 28px;
}

/* Body */
.cc-body {
  padding: 32px 24px 0;
  display: flex;
  flex-direction: column;
  gap: 40px;
}

/* Title */
.cc-title-section {
  display: flex;
  flex-direction: column;
  gap: 8px;
}
.cc-eyebrow {
  color: #5b5b5b;
  font-size: 10px;
  font-family: 'Be Vietnam Pro', sans-serif;
  font-weight: 400;
  text-transform: uppercase;
  letter-spacing: 1px;
  line-height: 15px;
}
.cc-title {
  color: #2e2f2f;
  font-size: 30px;
  font-family: 'Plus Jakarta Sans', sans-serif;
  font-weight: 800;
  line-height: 36px;
}
.cc-subtitle {
  color: #5b5b5b;
  font-size: 14px;
  font-family: 'Liberation Sans', 'Arial', sans-serif;
  font-weight: 400;
  line-height: 20px;
  max-width: 512px;
}

/* Main preview area */
.cc-main {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

/* Preview card */
.cc-preview-outer {
  padding: 4px;
  background: #f2f0f0;
  box-shadow: 0px 1px 2px rgba(0, 0, 0, 0.05);
  border-radius: 12px;
}
.cc-preview-inner {
  background: white;
  border-radius: 10px;
  padding: 32px;
  position: relative;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  gap: 24px;
}
.cc-glow {
  position: absolute;
  width: 128px;
  height: 128px;
  right: -48px;
  top: -48px;
  background: rgba(253, 211, 85, 0.1);
  border-radius: 9999px;
  filter: blur(32px);
  pointer-events: none;
}

/* WA label */
.cc-wa-label {
  display: flex;
  align-items: center;
  gap: 8px;
}
.cc-wa-label span {
  color: #705900;
  font-size: 11px;
  font-family: 'Be Vietnam Pro', sans-serif;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 1.1px;
  line-height: 16.5px;
}

/* Preview content */
.cc-preview-content {
  display: flex;
  flex-direction: column;
  gap: 4px;
}
.cc-preview-line {
  font-size: 16px;
  font-family: 'Be Vietnam Pro', sans-serif;
  font-weight: 400;
  color: #2e2f2f;
  line-height: 26px;
}
.cc-preview-line.greeting {
  font-size: 18px;
  font-weight: 500;
  line-height: 28px;
}
.cc-preview-line.item {
  padding-left: 8px;
  margin-bottom: 8px;
}
.cc-preview-line.sub {
  padding-left: 28px;
  font-size: 14px;
  color: #5b5b5b;
  margin-top: -4px;
}
.cc-preview-line.cta {
  color: #8c4a00;
  font-weight: 700;
}
.cc-preview-line.empty {
  height: 12px;
}
.cc-preview-empty {
  color: #78716c;
  font-size: 14px;
  font-family: 'Be Vietnam Pro', sans-serif;
  line-height: 1.6;
  padding: 20px 0;
}

/* Action buttons */
.cc-actions {
  display: flex;
  gap: 16px;
}
.cc-copy-btn {
  flex: 1;
  min-width: 160px;
  padding: 17px;
  background: linear-gradient(90deg, #8c4a00 0%, #fca151 100%);
  border-radius: 12px;
  border: none;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  color: #fff0e7;
  font-size: 16px;
  font-family: 'Liberation Sans', 'Arial', sans-serif;
  font-weight: 700;
  line-height: 24px;
  box-shadow:
    0px 4px 6px -4px rgba(0, 0, 0, 0.1),
    0px 10px 15px -3px rgba(0, 0, 0, 0.1);
  transition: opacity 0.15s;
}
.cc-copy-btn:hover {
  opacity: 0.9;
}
.cc-copy-btn.copied {
  background: #2d7a4a;
}

.cc-modify-btn {
  flex: 1;
  min-width: 160px;
  padding: 16px;
  background: #e4e2e2;
  border-radius: 12px;
  border: none;
  outline: 1px solid rgba(255, 255, 255, 0.1);
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  color: #2e2f2f;
  font-size: 16px;
  font-family: 'Liberation Sans', 'Arial', sans-serif;
  font-weight: 600;
  line-height: 24px;
  transition: background 0.15s;
  backdrop-filter: blur(2px);
}
.cc-modify-btn:hover {
  background: #d5d3d3;
}

/* Quick Share */
.cc-quick-share {
  padding: 24px;
  background: #f2f0f0;
  border-radius: 12px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}
.cc-qs-header {
  font-size: 16px;
  font-family: 'Plus Jakarta Sans', sans-serif;
  font-weight: 700;
  color: #2e2f2f;
  line-height: 24px;
}
.cc-qs-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.cc-qs-item {
  padding: 16px;
  background: white;
  border-radius: 8px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  cursor: pointer;
  transition: background 0.15s;
}
.cc-qs-item:hover {
  background: #fafafa;
}
.cc-qs-left {
  display: flex;
  align-items: center;
  gap: 12px;
}
.cc-qs-icon {
  width: 40px;
  height: 40px;
  border-radius: 9999px;
  display: flex;
  align-items: center;
  justify-content: center;
}
.cc-qs-wa {
  background: rgba(37, 211, 102, 0.1);
}
.cc-qs-ig {
  background: rgba(225, 48, 108, 0.1);
}
.cc-qs-name {
  font-size: 14px;
  font-family: 'Liberation Sans', 'Arial', sans-serif;
  font-weight: 700;
  color: #2e2f2f;
  line-height: 20px;
}
.cc-qs-desc {
  font-size: 10px;
  font-family: 'Liberation Sans', 'Arial', sans-serif;
  font-weight: 400;
  color: #5b5b5b;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  line-height: 15px;
}
</style>
