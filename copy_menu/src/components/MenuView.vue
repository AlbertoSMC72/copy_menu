<template>
  <div class="menu-view">
    <!-- Header -->
    <div class="mv-header-bar">
      <div class="mv-brand">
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
    <div class="mv-body">
      <!-- Empty state -->
      <div v-if="dishes.length === 0" class="mv-empty">
        <p>Aún no has agregado platillos.<br />Usa el panel izquierdo para comenzar.</p>
        <button 
          class="mv-empty-add-btn"
          @click="
            $emit('edit', {
              id: null,
              name: '',
              category: 'Desayuno',
              description: '',
              price: 0,
              variants: [],
              active: true,
            })
          "
        >
          <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
            <path d="M10 0C4.48 0 0 4.48 0 10C0 15.52 4.48 20 10 20C15.52 20 20 15.52 20 10C20 4.48 15.52 0 10 0ZM15 11H11V15H9V11H5V9H9V5H11V9H15V11Z" fill="#FFF0E7"/>
          </svg>
          Agregar Receta
        </button>
      </div>

      <!-- Category groups -->
      <template v-for="cat in CATEGORIES" :key="cat">
        <div v-if="dishesByCategory(cat).length > 0" class="mv-category">
          <!-- Category header -->
          <div class="mv-cat-header">
            <div class="mv-cat-title">
              <component :is="catIconComponent(cat)" />
              <span>{{ cat.toUpperCase() }}S</span>
            </div>
            <button
              class="mv-agregar-btn"
              @click="
                $emit('edit', {
                  id: null,
                  name: '',
                  category: cat,
                  description: '',
                  price: 0,
                  variants: [],
                  active: true,
                })
              "
            >
              <svg width="11" height="11" viewBox="0 0 11 11" fill="none">
                <path d="M4.5 6H0V4.5H4.5V0H6V4.5H10.5V6H6V10.5H4.5V6Z" fill="#FFF0E7" />
              </svg>
              Agregar Platillo
            </button>
          </div>

          <!-- Dish cards -->
          <div class="mv-dishes">
            <DishCard
              v-for="dish in dishesByCategory(cat)"
              :key="dish.id"
              :dish="dish"
              @edit="$emit('edit', dish)"
              @delete="$emit('delete', dish.id)"
              @update="$emit('update', $event)"
            />
          </div>
        </div>
      </template>

      <!-- Generate button -->
      <button class="mv-generate-btn" @click="$emit('generate')">
        <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
          <path
            d="M8.6 14.6L15.65 7.55L14.25 6.15L8.6 11.8L5.75 8.95L4.35 10.35L8.6 14.6V14.6M10 20C8.61667 20 7.31667 19.7375 6.1 19.2125C4.88333 18.6875 3.825 17.975 2.925 17.075C2.025 16.175 1.3125 15.1167 0.7875 13.9C0.2625 12.6833 0 11.3833 0 10C0 8.61667 0.2625 7.31667 0.7875 6.1C1.3125 4.88333 2.025 3.825 2.925 2.925C3.825 2.025 4.88333 1.3125 6.1 0.7875C7.31667 0.2625 8.61667 0 10 0C11.3833 0 12.6833 0.2625 13.9 0.7875C15.1167 1.3125 16.175 2.025 17.075 2.925C17.975 3.825 18.6875 4.88333 19.2125 6.1C19.7375 7.31667 20 8.61667 20 10C20 11.3833 19.7375 12.6833 19.2125 13.9C18.6875 15.1167 17.975 16.175 17.075 17.075C16.175 17.975 15.1167 18.6875 13.9 19.2125C12.6833 19.7375 11.3833 20 10 20V20"
            fill="#FFF0E7"
          />
        </svg>
        Generar menu
      </button>

      <!-- Generated Text Preview -->
      <div v-if="generatedText" class="mv-generated-preview">
        <div class="mv-gen-header">
          <h3 class="mv-gen-title">Vista Previa</h3>
          <button class="mv-gen-copy-btn" @click="$emit('copy')">
            <svg width="16" height="16" viewBox="0 0 16 16" fill="none">
              <path
                d="M3 2H1V15C1 15.5304 1.21071 16.0391 1.58579 16.4142C1.96086 16.7893 2.46957 17 3 17H13V15M5 1C5 0.734784 5.10536 0.480429 5.29289 0.292893C5.48043 0.105357 5.73478 0 6 0H14C14.2652 0 14.5196 0.105357 14.7071 0.292893C14.8946 0.480429 15 0.734784 15 1V10C15 10.2652 14.8946 10.5196 14.7071 10.7071C14.5196 10.8946 14.2652 11 14 11H6C5.73478 11 5.48043 10.8946 5.29289 10.7071C5.10536 10.5196 5 10.2652 5 10V1Z"
                fill="#8C4A00"
              />
            </svg>
            Copiar
          </button>
        </div>
        <div class="mv-gen-content">
          <div v-for="(line, i) in parsedLines" :key="i" class="mv-gen-line" v-html="line"></div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import DishCard from './DishCard.vue'
import { h, computed } from 'vue'

const props = defineProps({ dishes: Array, generatedText: String })
defineEmits(['edit', 'delete', 'update', 'generate', 'copy'])

const CATEGORIES = ['Desayuno', 'Comida', 'Bebida', 'Postre']

function dishesByCategory(cat) {
  return props.dishes.filter((d) => d.category === cat)
}

const parsedLines = computed(() => {
  if (!props.generatedText) return []
  return props.generatedText.split('\n').map((line) => {
    let html = line
    html = html.replace(/\*([^*]+)\*/g, '<strong>$1</strong>')
    html = html.replace(/_([^_]+)_/g, '<em>$1</em>')
    return html
  })
})

const CAT_ICONS = {
  Desayuno: () =>
    h(
      'svg',
      { width: 28, height: 28, viewBox: '0 0 28 28', fill: 'none' },
      h('path', {
        d: 'M12.5 3.75V0H15V3.75H12.5ZM12.5 27.5V23.75H15V27.5H12.5ZM23.75 15V12.5H27.5V15H23.75ZM0 15V12.5H3.75V15H0ZM22.125 7.125L20.375 5.375L22.5625 3.125L24.375 4.9375L22.125 7.125ZM4.9375 24.375L3.125 22.5625L5.375 20.375L7.125 22.125L4.9375 24.375ZM22.5625 24.375L20.375 22.125L22.125 20.375L24.375 22.5625L22.5625 24.375ZM5.375 7.125L3.125 4.9375L4.9375 3.125L7.125 5.375L5.375 7.125ZM13.75 21.25C11.6667 21.25 9.89583 20.5208 8.4375 19.0625C6.97917 17.6042 6.25 15.8333 6.25 13.75C6.25 11.6667 6.97917 9.89583 8.4375 8.4375C9.89583 6.97917 11.6667 6.25 13.75 6.25C15.8333 6.25 17.6042 6.97917 19.0625 8.4375C20.5208 9.89583 21.25 11.6667 21.25 13.75C21.25 15.8333 20.5208 17.6042 19.0625 19.0625C17.6042 20.5208 15.8333 21.25 13.75 21.25ZM13.75 18.75C15.1458 18.75 16.3281 18.2656 17.2969 17.2969C18.2656 16.3281 18.75 15.1458 18.75 13.75C18.75 12.3542 18.2656 11.1719 17.2969 10.2031C16.3281 9.23438 15.1458 8.75 13.75 8.75C12.3542 8.75 11.1719 9.23438 10.2031 10.2031C9.23438 11.1719 8.75 12.3542 8.75 13.75C8.75 15.1458 9.23438 16.3281 10.2031 17.2969C11.1719 18.2656 12.3542 18.75 13.75 18.75Z',
        fill: '#8C4A00',
      }),
    ),
  Comida: () =>
    h(
      'svg',
      { width: 19, height: 25, viewBox: '0 0 19 25', fill: 'none' },
      h('path', {
        d: 'M3.75 25V13.5625C2.6875 13.2708 1.79688 12.6875 1.07812 11.8125C0.359375 10.9375 0 9.91667 0 8.75V0H2.5V8.75H3.75V0H6.25V8.75H7.5V0H10V8.75C10 9.91667 9.64062 10.9375 8.92188 11.8125C8.20312 12.6875 7.3125 13.2708 6.25 13.5625V25H3.75ZM16.25 25V15H12.5V6.25C12.5 4.52083 13.1094 3.04688 14.3281 1.82812C15.5469 0.609375 17.0208 0 18.75 0V25H16.25Z',
        fill: '#8C4A00',
      }),
    ),
  Bebida: () =>
    h(
      'svg',
      { width: 20, height: 24, viewBox: '0 0 20 24', fill: 'none' },
      h('path', {
        d: 'M4 24V14H0L3 0H17L20 14H16V24H4ZM6 22H14V14H6V22ZM4.25 12H15.75L13.75 2H6.25L4.25 12Z',
        fill: '#8C4A00',
      }),
    ),
  Postre: () =>
    h(
      'svg',
      { width: 22, height: 20, viewBox: '0 0 22 20', fill: 'none' },
      h('path', {
        d: 'M0 20V18H22V20H0ZM1 17V11C1 9.61667 1.4375 8.4375 2.3125 7.4625C3.1875 6.4875 4.28333 5.93333 5.6 5.8L7 0H15L16.4 5.8C17.7167 5.93333 18.8125 6.4875 19.6875 7.4625C20.5625 8.4375 21 9.61667 21 11V17H1ZM3 15H19V11C19 10.1667 18.7083 9.45833 18.125 8.875C17.5417 8.29167 16.8333 8 16 8H6C5.16667 8 4.45833 8.29167 3.875 8.875C3.29167 9.45833 3 10.1667 3 11V15Z',
        fill: '#8C4A00',
      }),
    ),
}

function catIconComponent(cat) {
  return CAT_ICONS[cat] || CAT_ICONS.Comida
}
</script>

<style scoped>
.menu-view {
  flex: 1;
  min-height: 100vh;
  background: #f8f6f5;
  display: flex;
  flex-direction: column;
  border-right: 1px solid #f2f0f0;
}

/* Header bar */
.mv-header-bar {
  height: 64px;
  padding: 0 24px;
  background: linear-gradient(180deg, #f2f0f0 0%, rgba(242, 240, 240, 0) 100%), #f8f6f5;
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.mv-brand {
  display: flex;
  align-items: center;
  gap: 12px;
}
.mv-brand span {
  color: #8c4a00;
  font-size: 18px;
  font-family: 'Plus Jakarta Sans', sans-serif;
  font-style: italic;
  font-weight: 800;
  line-height: 28px;
}

/* Body */
.mv-body {
  padding: 0 24px 48px;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.mv-empty {
  text-align: center;
  color: #78716c;
  font-size: 14px;
  font-family: 'Be Vietnam Pro', sans-serif;
  padding: 60px 20px;
  line-height: 1.6;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 24px;
}

.mv-empty-add-btn {
  padding: 14px 32px;
  background: linear-gradient(169deg, #8c4a00 0%, #fca151 100%);
  border: none;
  border-radius: 8px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  color: #fff0e7;
  font-size: 16px;
  font-family: 'Be Vietnam Pro', sans-serif;
  font-weight: 700;
  line-height: 24px;
  box-shadow: 0px 4px 6px -4px rgba(0, 0, 0, 0.1);
  transition: opacity 0.15s;
}

.mv-empty-add-btn:hover {
  opacity: 0.92;
}

/* Category */
.mv-category {
  display: flex;
  flex-direction: column;
  gap: 32px;
}
.mv-cat-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: 16px;
  border-bottom: 2px solid rgba(140, 74, 0, 0.2);
}
.mv-cat-title {
  display: flex;
  align-items: center;
  gap: 12px;
  color: #2e2f2f;
  font-size: 30px;
  font-family: 'Liberation Sans', 'Arial', sans-serif;
  font-weight: 800;
  text-transform: uppercase;
  line-height: 36px;
}
.mv-agregar-btn {
  padding: 10px 24px;
  background: #8c4a00;
  border-radius: 8px;
  border: none;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
  color: #fff0e7;
  font-size: 14px;
  font-family: 'Liberation Sans', 'Arial', sans-serif;
  font-weight: 700;
  line-height: 20px;
  box-shadow: 0px 1px 2px rgba(0, 0, 0, 0.05);
  transition: opacity 0.15s;
}
.mv-agregar-btn:hover {
  opacity: 0.88;
}

.mv-dishes {
  display: flex;
  flex-direction: column;
  gap: 0;
}

/* Generate button */
.mv-generate-btn {
  width: 100%;
  padding: 20px;
  background: linear-gradient(169deg, #8c4a00 0%, #fca151 100%);
  box-shadow: 0px 12px 32px rgba(140, 74, 0, 0.15);
  border-radius: 12px;
  border: none;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  color: white;
  font-size: 20px;
  font-family: 'Be Vietnam Pro', sans-serif;
  font-weight: 700;
  line-height: 28px;
  margin-top: 8px;
  transition: opacity 0.15s;
}
.mv-generate-btn:hover {
  opacity: 0.92;
}

/* Generated preview section */
.mv-generated-preview {
  padding: 24px;
  background: white;
  border-radius: 12px;
  border: 1px solid #f2f0f0;
  margin-top: 24px;
}

.mv-gen-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
  padding-bottom: 16px;
  border-bottom: 2px solid #f2f0f0;
}

.mv-gen-title {
  color: #2e2f2f;
  font-size: 16px;
  font-family: 'Plus Jakarta Sans', sans-serif;
  font-weight: 700;
  margin: 0;
}

.mv-gen-copy-btn {
  padding: 10px 16px;
  background: #8c4a00;
  border: none;
  border-radius: 8px;
  color: #fff0e7;
  font-size: 12px;
  font-family: 'Be Vietnam Pro', sans-serif;
  font-weight: 700;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
  transition: opacity 0.15s;
}

.mv-gen-copy-btn:hover {
  opacity: 0.88;
}

.mv-gen-content {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.mv-gen-line {
  color: #2e2f2f;
  font-size: 14px;
  font-family: 'Be Vietnam Pro', sans-serif;
  font-weight: 400;
  line-height: 22px;
}

.mv-gen-line strong {
  font-weight: 700;
  color: #8c4a00;
}

.mv-gen-line em {
  font-style: italic;
  color: #5b5b5b;
}
</style>
