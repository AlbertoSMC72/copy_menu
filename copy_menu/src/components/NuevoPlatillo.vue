<template>
  <div class="nuevo-platillo">
    <!-- Header -->
    <div class="np-header-wrap">
      <div class="np-header">
        <div class="np-back-btn">
          <svg width="16" height="16" viewBox="0 0 16 16" fill="none">
            <path
              d="M3.825 9L9.425 14.6L8 16L0 8L8 0L9.425 1.4L3.825 7H16V9H3.825V9"
              fill="#8C4A00"
            />
          </svg>
        </div>
        <span class="np-title">{{ form.id ? 'Editar Platillo' : 'Nuevo Platillo' }}</span>
      </div>
      <div class="np-divider"></div>
    </div>

    <!-- Body -->
    <div class="np-body">
      <!-- Fields group -->
      <div class="np-fields">
        <!-- Nombre -->
        <div class="np-field">
          <label class="np-label">Nombre del Platillo</label>
          <div class="np-input-wrap">
            <input v-model="form.name" class="np-input" placeholder="Ej. Chilaquiles Divorciados" />
          </div>
        </div>

        <!-- Categoría -->
        <div class="np-field">
          <label class="np-label">Categoría</label>
          <div class="np-cat-pills">
            <button
              v-for="cat in categories"
              :key="cat"
              class="np-cat-pill"
              :class="{ active: form.category === cat }"
              @click="form.category = cat"
            >
              {{ cat }}
            </button>
          </div>
        </div>

        <!-- Descripción -->
        <div class="np-field">
          <label class="np-label">Descripción breve</label>
          <div class="np-textarea-wrap">
            <textarea
              v-model="form.description"
              class="np-textarea"
              placeholder="Describe los ingredientes y el sabor..."
            ></textarea>
          </div>
        </div>

        <!-- Precio Base -->
        <div class="np-field">
          <label class="np-label">Precio Base</label>
          <div class="np-price-wrap">
            <span class="np-price-symbol">$</span>
            <input
              v-model="form.price"
              type="number"
              min="0"
              step="0.5"
              class="np-price-input"
              placeholder="0.00"
            />
          </div>
        </div>
      </div>

      <!-- Variantes -->
      <div class="np-variants-section">
        <div class="np-variants-header">
          <div class="np-variants-title-wrap">
            <h2 class="np-variants-title">Variantes</h2>
            <p class="np-variants-subtitle">Personaliza los extras del<br />platillo</p>
          </div>
          <button class="np-add-variant-btn" @click="addVariant">
            <svg width="9" height="9" viewBox="0 0 9 9" fill="none">
              <path
                d="M3.5 4.66667H0V3.5H3.5V0H4.66667V3.5H8.16667V4.66667H4.66667V8.16667H3.5V4.66667V4.66667"
                fill="#2E2F2F"
              />
            </svg>
            <span>Añadir<br />Variante</span>
          </button>
        </div>

        <div class="np-variants-list">
          <!-- Variant cards -->
          <div v-for="(v, i) in form.variants" :key="i" class="np-variant-card">
            <div class="np-variant-info">
              <input v-model="v.name" class="np-variant-name-input" placeholder="Nombre variante" />
              <div class="np-variant-price-row">
                <span class="np-variant-price-sign">+$</span>
                <input
                  v-model="v.price"
                  type="number"
                  min="0"
                  step="0.5"
                  class="np-variant-price-input"
                  placeholder="0.00"
                />
              </div>
            </div>
            <button class="np-remove-btn" @click="removeVariant(i)">
              <svg width="16" height="18" viewBox="0 0 16 18" fill="none">
                <path
                  d="M3 18C2.45 18 1.97917 17.8042 1.5875 17.4125C1.19583 17.0208 1 16.55 1 16V3H0V1H5V0H11V1H16V3H15V16C15 16.55 14.8042 17.0208 14.4125 17.4125C14.0208 17.8042 13.55 18 13 18H3ZM13 3H3V16H13V3ZM5 14H7V5H5V14ZM9 14H11V5H9V14Z"
                  fill="#AC292E"
                />
              </svg>
            </button>
          </div>

          <!-- Nueva opción -->
          <button class="np-nueva-opcion" @click="addVariant">
            <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
              <path
                d="M9.00003 15H11V11H15V9H11V5H9.00003V9H5.00003V11H9.00003V15V15M10 20C8.6167 20 7.3167 19.7375 6.10003 19.2125C4.88336 18.6875 3.82503 17.975 2.92503 17.075C2.02503 16.175 1.31253 15.1167 0.787531 13.9C0.262531 12.6833 3.05176e-05 11.3833 3.05176e-05 10C3.05176e-05 8.61667 0.262531 7.31667 0.787531 6.1C1.31253 4.88333 2.02503 3.825 2.92503 2.925C3.82503 2.025 4.88336 1.3125 6.10003 0.7875C7.3167 0.2625 8.6167 0 10 0C11.3834 0 12.6834 0.2625 13.9 0.7875C15.1167 1.3125 16.175 2.025 17.075 2.925C17.975 3.825 18.6875 4.88333 19.2125 6.1C19.7375 7.31667 20 8.61667 20 10C20 11.3833 19.7375 12.6833 19.2125 13.9C18.6875 15.1167 17.975 16.175 17.075 17.075C16.175 17.975 15.1167 18.6875 13.9 19.2125C12.6834 19.7375 11.3834 20 10 20V20M10 18C12.2334 18 14.125 17.225 15.675 15.675C17.225 14.125 18 12.2333 18 10C18 7.76667 17.225 5.875 15.675 4.325C14.125 2.775 12.2334 2 10 2C7.7667 2 5.87503 2.775 4.32503 4.325C2.77503 5.875 2.00003 7.76667 2.00003 10C2.00003 12.2333 2.77503 14.125 4.32503 15.675C5.87503 17.225 7.7667 18 10 18V18"
                fill="#5B5B5B"
              />
            </svg>
            <span>Nueva opción</span>
          </button>
        </div>
      </div>

      <!-- Save button -->
      <div class="np-save-section">
        <button class="np-save-btn" @click="save">
          <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
            <path
              d="M8.6 14.6L15.65 7.55L14.25 6.15L8.6 11.8L5.75 8.95L4.35 10.35L8.6 14.6V14.6M10 20C8.61667 20 7.31667 19.7375 6.1 19.2125C4.88333 18.6875 3.825 17.975 2.925 17.075C2.025 16.175 1.3125 15.1167 0.7875 13.9C0.2625 12.6833 0 11.3833 0 10C0 8.61667 0.2625 7.31667 0.7875 6.1C1.3125 4.88333 2.025 3.825 2.925 2.925C3.825 2.025 4.88333 1.3125 6.1 0.7875C7.31667 0.2625 8.61667 0 10 0C11.3833 0 12.6833 0.2625 13.9 0.7875C15.1167 1.3125 16.175 2.025 17.075 2.925C17.975 3.825 18.6875 4.88333 19.2125 6.1C19.7375 7.31667 20 8.61667 20 10C20 11.3833 19.7375 12.6833 19.2125 13.9C18.6875 15.1167 17.975 16.175 17.075 17.075C16.175 17.975 15.1167 18.6875 13.9 19.2125C12.6833 19.7375 11.3833 20 10 20V20"
              fill="#FFF0E7"
            />
          </svg>
          <span>{{ form.id ? 'Actualizar Platillo' : 'Guardar Platillo' }}</span>
        </button>
        <button v-if="form.id" class="np-cancel-btn" @click="$emit('cancel')">Cancelar</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'

const props = defineProps({ editingDish: Object })
const emit = defineEmits(['save', 'cancel'])

const categories = ['Desayuno', 'Comida', 'Bebida', 'Postre']

const defaultForm = () => ({
  id: null,
  name: '',
  category: 'Desayuno',
  description: '',
  price: '',
  variants: [],
})

const form = ref(defaultForm())

watch(
  () => props.editingDish,
  (dish) => {
    if (dish) {
      form.value = { ...dish, variants: dish.variants.map((v) => ({ ...v })) }
    } else {
      form.value = defaultForm()
    }
  },
  { immediate: true },
)

function addVariant() {
  form.value.variants.push({ name: '', price: 0, active: true })
}

function removeVariant(i) {
  form.value.variants.splice(i, 1)
}

function save() {
  if (!form.value.name.trim()) return
  emit('save', {
    ...form.value,
    price: parseFloat(form.value.price) || 0,
    variants: form.value.variants
      .filter((v) => v.name.trim())
      .map((v) => ({
        name: v.name.trim(),
        price: parseFloat(v.price) || 0,
        active: v.active !== false,
      })),
  })
  form.value = defaultForm()
}
</script>

<style scoped>
.nuevo-platillo {
  width: 390px;
  min-width: 390px;
  min-height: 100vh;
  background: #f8f6f5;
  display: flex;
  flex-direction: column;
  position: relative;
  padding-bottom: 100px;
  border-right: 1px solid #f2f0f0;
}

/* Header */
.np-header-wrap {
  background: #f8f6f5;
}
.np-header {
  padding: 16px 24px;
  display: flex;
  align-items: center;
  gap: 16px;
}
.np-back-btn {
  padding: 8px;
  border-radius: 9999px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
}
.np-title {
  color: #8c4a00;
  font-size: 20px;
  font-family: 'Plus Jakarta Sans', sans-serif;
  font-weight: 700;
  line-height: 28px;
}
.np-divider {
  height: 1px;
  background: #f2f0f0;
  opacity: 0.5;
}

/* Body */
.np-body {
  padding: 0 24px;
  display: flex;
  flex-direction: column;
  gap: 40px;
  padding-top: 32px;
}

.np-fields {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

/* Field */
.np-field {
  display: flex;
  flex-direction: column;
  gap: 8px;
}
.np-label {
  color: #5b5b5b;
  font-size: 14px;
  font-family: 'Be Vietnam Pro', sans-serif;
  font-weight: 600;
  line-height: 20px;
  padding-left: 4px;
}

/* Input */
.np-input-wrap {
  background: #f2f0f0;
  border-radius: 12px;
  padding: 18px 16px 19px;
}
.np-input {
  width: 100%;
  background: transparent;
  border: none;
  outline: none;
  font-size: 18px;
  font-family: 'Be Vietnam Pro', sans-serif;
  font-weight: 400;
  color: #2e2f2f;
}
.np-input::placeholder {
  color: rgba(119, 119, 118, 0.5);
}

/* Category pills */
.np-cat-pills {
  background: #f2f0f0;
  border-radius: 12px;
  padding: 6px;
  display: inline-flex;
  gap: 4px;
}
.np-cat-pill {
  padding: 10px 24px;
  border-radius: 8px;
  border: none;
  font-family: 'Be Vietnam Pro', sans-serif;
  font-size: 14px;
  font-weight: 700;
  color: #78716c;
  background: transparent;
  cursor: pointer;
  transition: all 0.15s;
  line-height: 20px;
}
.np-cat-pill.active {
  background: #fdd355;
  color: #5d4800;
}

/* Textarea */
.np-textarea-wrap {
  background: #f2f0f0;
  border-radius: 12px;
  padding: 16px;
}
.np-textarea {
  width: 100%;
  min-height: 84px;
  background: transparent;
  border: none;
  outline: none;
  font-size: 16px;
  font-family: 'Be Vietnam Pro', sans-serif;
  font-weight: 400;
  color: #2e2f2f;
  line-height: 24px;
  resize: vertical;
}
.np-textarea::placeholder {
  color: rgba(119, 119, 118, 0.5);
}

/* Price */
.np-price-wrap {
  background: #f2f0f0;
  border-radius: 12px;
  height: 60px;
  display: flex;
  align-items: center;
  padding: 0 16px;
  gap: 8px;
}
.np-price-symbol {
  color: #8c4a00;
  font-size: 20px;
  font-family: 'Be Vietnam Pro', sans-serif;
  font-weight: 700;
  line-height: 28px;
}
.np-price-input {
  flex: 1;
  background: transparent;
  border: none;
  outline: none;
  font-size: 20px;
  font-family: 'Plus Jakarta Sans', sans-serif;
  font-weight: 700;
  color: #2e2f2f;
}
.np-price-input::placeholder {
  color: rgba(119, 119, 118, 0.5);
}

/* Variants section */
.np-variants-section {
  display: flex;
  flex-direction: column;
  gap: 24px;
}
.np-variants-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  padding: 0 4px;
}
.np-variants-title {
  font-size: 24px;
  font-family: 'Plus Jakarta Sans', sans-serif;
  font-weight: 800;
  color: #2e2f2f;
  line-height: 32px;
}
.np-variants-subtitle {
  font-size: 14px;
  font-family: 'Be Vietnam Pro', sans-serif;
  font-weight: 500;
  color: #5b5b5b;
  line-height: 20px;
  margin-top: 4px;
}
.np-add-variant-btn {
  padding: 8px 16px;
  background: #e4e2e2;
  border-radius: 9999px;
  border: none;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
  font-family: 'Be Vietnam Pro', sans-serif;
  font-size: 14px;
  font-weight: 700;
  color: #2e2f2f;
  line-height: 20px;
  text-align: center;
  transition: background 0.15s;
}
.np-add-variant-btn:hover {
  background: #d5d3d3;
}

/* Variant list */
.np-variants-list {
  display: flex;
  flex-direction: column;
}
.np-variant-card {
  height: auto;
  min-height: 80px;
  padding: 16px;
  background: white;
  border-radius: 12px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2px;
  gap: 12px;
  flex-wrap: wrap;
}
.np-variant-info {
  display: flex;
  flex-direction: column;
  gap: 2px;
  flex: 1;
  min-width: 120px;
}
.np-variant-name-input {
  background: transparent;
  border: none;
  outline: none;
  font-size: 16px;
  font-family: 'Be Vietnam Pro', sans-serif;
  font-weight: 700;
  color: #2e2f2f;
  line-height: 24px;
  min-width: 0;
  width: 100%;
}
.np-variant-price-row {
  display: flex;
  align-items: center;
  gap: 2px;
  width: 100%;
  flex-wrap: wrap;
}
.np-variant-price-sign {
  color: #8c4a00;
  font-size: 14px;
  font-family: 'Plus Jakarta Sans', sans-serif;
  font-weight: 600;
  line-height: 20px;
}
.np-variant-price-input {
  background: transparent;
  border: none;
  outline: none;
  font-size: 14px;
  font-family: 'Plus Jakarta Sans', sans-serif;
  font-weight: 600;
  color: #8c4a00;
  flex: 1;
  min-width: 60px;
  max-width: 80px;
}
.np-remove-btn {
  background: transparent;
  border: none;
  cursor: pointer;
  padding: 8px;
  opacity: 0.7;
  transition: opacity 0.15s;
  display: flex;
  align-items: center;
  flex-shrink: 0;
}
.np-remove-btn:hover {
  opacity: 1;
}

/* Nueva opción */
.np-nueva-opcion {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  padding: 24px;
  border-radius: 12px;
  outline: 2px solid rgba(174, 173, 172, 0.3);
  background: transparent;
  border: none;
  cursor: pointer;
  font-size: 16px;
  font-family: 'Be Vietnam Pro', sans-serif;
  font-weight: 700;
  color: #5b5b5b;
  width: 100%;
  transition: outline-color 0.15s;
  margin-top: 4px;
}
.np-nueva-opcion:hover {
  outline-color: rgba(174, 173, 172, 0.6);
}

/* Save */
.np-save-section {
  padding-top: 24px;
  display: flex;
  flex-direction: column;
  gap: 10px;
}
.np-save-btn {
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
  color: #fff0e7;
  font-size: 20px;
  font-family: 'Plus Jakarta Sans', sans-serif;
  font-weight: 800;
  line-height: 28px;
  transition: opacity 0.15s;
}
.np-save-btn:hover {
  opacity: 0.92;
}
.np-cancel-btn {
  width: 100%;
  padding: 14px;
  background: #e4e2e2;
  border-radius: 12px;
  border: none;
  cursor: pointer;
  font-size: 16px;
  font-family: 'Be Vietnam Pro', sans-serif;
  font-weight: 600;
  color: #5b5b5b;
  transition: background 0.15s;
}
.np-cancel-btn:hover {
  background: #d5d3d3;
}

/* Bottom Nav */
.np-bottom-nav {
  position: fixed;
  bottom: 0;
  left: 0;
  width: 390px;
  padding: 8px 28px 24px;
  background: rgba(248, 246, 245, 0.8);
  box-shadow: 0px -12px 32px rgba(140, 74, 0, 0.06);
  border-radius: 24px 24px 0 0;
  backdrop-filter: blur(6px);
  display: flex;
  align-items: center;
  gap: 4px;
}
.np-nav-item {
  flex: 1;
  padding: 8px 16px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2px;
  cursor: pointer;
  border-radius: 16px;
}
.np-nav-item.active {
  background: #fdd355;
}
.np-nav-item span {
  font-size: 10px;
  font-family: 'Be Vietnam Pro', sans-serif;
  font-weight: 500;
  color: #78716c;
  line-height: 15px;
}
.np-nav-item.active span {
  color: #2e2f2f;
}
</style>
