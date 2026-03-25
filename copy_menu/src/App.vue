<template>
  <div class="app-root">
    <!-- NuevoPlatillo Modal Overlay -->
    <div v-if="editingDish" class="app-modal-overlay" @click="editingDish = null">
      <div class="app-modal-content" @click.stop>
        <NuevoPlatillo
          :editing-dish="editingDish"
          @save="onSaveDish"
          @cancel="editingDish = null"
        />
      </div>
    </div>

    <!-- Menu View -->
    <div v-show="currentView !== 'content'" class="app-section app-menu">
      <MenuView
        :dishes="dishes"
        :generated-text="generatedText"
        @edit="onEditDish"
        @delete="onDeleteDish"
        @update="onUpdateDish"
        @generate="onGenerate"
        @copy="onCopy"
      />
    </div>

    <!-- Content Creator (Compartir) -->
    <div v-show="currentView === 'content'" class="app-section app-content">
      <ContentCreator
        :dishes="dishes"
        :generated-text="generatedText"
        @copy="onCopy"
        @update-text="generatedText = $event"
        @back="currentView = 'menu'"
      />
    </div>

    <!-- Navigation tabs for mobile -->
    <div class="app-tabs">
      <button
        class="app-tab"
        :class="{ active: currentView === 'menu' }"
        @click="currentView = 'menu'"
      >
        Menú
      </button>
      <button
        class="app-tab"
        :class="{ active: currentView === 'content' }"
        @click="currentView = 'content'"
      >
        Compartir
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'
import NuevoPlatillo from './components/NuevoPlatillo.vue'
import MenuView from './components/MenuView.vue'
import ContentCreator from './components/ContentCreator.vue'

const STORAGE_KEY = 'morning-table-v1'

function loadDishes() {
  try {
    const saved = localStorage.getItem(STORAGE_KEY)
    return saved ? JSON.parse(saved) : []
  } catch {
    return []
  }
}

const dishes = ref(loadDishes())
const editingDish = ref(null)
const generatedText = ref('')
const currentView = ref('menu')

watch(
  dishes,
  (val) => {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(val))
  },
  { deep: true },
)

function onSaveDish(dish) {
  if (dish.id) {
    const idx = dishes.value.findIndex((d) => d.id === dish.id)
    if (idx !== -1) dishes.value.splice(idx, 1, dish)
  } else {
    dishes.value.push({ ...dish, id: Date.now(), active: true })
  }
  editingDish.value = null
  buildText()
}

function onEditDish(dish) {
  editingDish.value = { ...dish, variants: dish.variants.map((v) => ({ ...v })) }
}

function onDeleteDish(id) {
  dishes.value = dishes.value.filter((d) => d.id !== id)
  buildText()
}

function onUpdateDish(updatedDish) {
  const idx = dishes.value.findIndex((d) => d.id === updatedDish.id)
  if (idx !== -1) dishes.value.splice(idx, 1, updatedDish)
  buildText()
}

function onGenerate() {
  buildText()
  currentView.value = 'content'
}

function buildText() {
  const active = dishes.value.filter((d) => d.active)
  if (!active.length) {
    generatedText.value = ''
    return
  }

  const CATEGORIES = ['Desayuno', 'Comida', 'Bebida', 'Postre']
  let text = '*¡Buenos días!* ☀️\n\n'
  text += '_Estos son nuestros platillos de hoy en *Como en casa*:_\n\n'

  CATEGORIES.forEach((cat) => {
    const group = active.filter((d) => d.category === cat)
    if (!group.length) return
    group.forEach((d) => {
      const price = d.price > 0 ? ` — $${Number(d.price).toFixed(2)}` : ''
      text += `✦ *${d.name}*${price}\n`
      if (d.description) text += `  ${d.description}\n`
      const av = d.variants.filter((v) => v.active)
      if (av.length) {
        text +=
          '  _Opciones:_ ' +
          av
            .map((v) => (v.price > 0 ? `${v.name} (+$${Number(v.price).toFixed(2)})` : v.name))
            .join(', ') +
          '\n'
      }
    })
  })

  text += '\n*¡Te esperamos para empezar bien el día!*'

  generatedText.value = text
}

function onCopy() {
  navigator.clipboard.writeText(generatedText.value)
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:ital,wght@0,400;0,600;0,700;0,800;1,800&family=Be+Vietnam+Pro:wght@400;500;600;700&display=swap');

*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  background: #f8f6f5;
  font-family: 'Be Vietnam Pro', sans-serif;
}

.app-root {
  display: flex;
  flex-direction: row;
  align-items: flex-start;
  min-height: 100vh;
  background: #f8f6f5;
  position: relative;
}

.app-section {
  display: flex;
  flex: 1;
  min-height: 100vh;
}

.app-menu {
  width: 100%;
}

.app-content {
  width: 100%;
}

/* Modal overlay */
.app-modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  padding: 16px;
}

.app-modal-content {
  background: white;
  border-radius: 12px;
  max-width: 600px;
  width: 100%;
  max-height: 90vh;
  overflow-y: auto;
  box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1);
}

/* Tabs for mobile navigation */
.app-tabs {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  height: 60px;
  background: rgba(248, 246, 245, 0.95);
  border-top: 1px solid #f2f0f0;
  display: flex;
  justify-content: space-around;
  align-items: center;
  padding-bottom: env(safe-area-inset-bottom);
  z-index: 100;
}

.app-tab {
  flex: 1;
  height: 60px;
  border: none;
  background: transparent;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: 'Be Vietnam Pro', sans-serif;
  font-size: 14px;
  font-weight: 600;
  color: #5b5b5b;
  transition: all 0.2s;
}

.app-tab.active {
  color: #8c4a00;
  background: #fdd355;
}

@media (min-width: 1024px) {
  .app-root {
    flex-direction: row;
  }

  .app-section {
    max-width: none;
  }

  .app-menu {
    flex: 1;
    width: auto;
    display: flex !important;
  }

  .app-content {
    width: 770px;
    min-width: 770px;
    display: flex !important;
  }

  .app-tabs {
    display: none;
  }
}

/* Scrollbar */
::-webkit-scrollbar {
  width: 4px;
}
::-webkit-scrollbar-track {
  background: transparent;
}
::-webkit-scrollbar-thumb {
  background: #e4e2e2;
  border-radius: 2px;
}
</style>
