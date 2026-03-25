<template>
  <div class="dish-card">
    <!-- Card header -->
    <div class="dc-header">
      <div class="dc-title-wrap">
        <h3 class="dc-title">{{ dish.name }}</h3>
      </div>
      <div class="dc-actions">
        <button class="dc-icon-btn" @click="$emit('edit', dish)">
          <svg width="18" height="18" viewBox="0 0 18 18" fill="none">
            <path
              d="M2 16H3.425L13.2 6.225L11.775 4.8L2 14.575V16ZM0 18V13.75L13.2 0.575C13.4 0.391667 13.6208 0.25 13.8625 0.15C14.1042 0.05 14.3583 0 14.625 0C14.8917 0 15.15 0.05 15.4 0.15C15.65 0.25 15.8667 0.4 16.05 0.6L17.425 2C17.625 2.18333 17.7708 2.4 17.8625 2.65C17.9542 2.9 18 3.15 18 3.4C18 3.66667 17.9542 3.92083 17.8625 4.1625C17.7708 4.40417 17.625 4.825 17.425 4.825L4.25 18H0ZM12.475 5.525L11.775 4.8L13.2 6.225L12.475 5.525Z"
              fill="#5B5B5B"
            />
          </svg>
        </button>
        <button class="dc-icon-btn dc-delete" @click="$emit('delete', dish.id)">
          <svg width="16" height="18" viewBox="0 0 16 18" fill="none">
            <path
              d="M3 18C2.45 18 1.97917 17.8042 1.5875 17.4125C1.19583 17.0208 1 16.55 1 16V3H0V1H5V0H11V1H16V3H15V16C15 16.55 14.8042 17.0208 14.4125 17.4125C14.0208 17.8042 13.55 18 13 18H3ZM13 3H3V16H13V3ZM5 14H7V5H5V14ZM9 14H11V5H9V14Z"
              fill="#AC292E"
            />
          </svg>
        </button>
        <!-- Dish toggle -->
        <label class="dc-toggle">
          <input type="checkbox" :checked="dish.active" @change="toggleDish" />
          <span class="dc-toggle-track">
            <span class="dc-toggle-thumb"></span>
          </span>
        </label>
      </div>
    </div>

    <!-- Description -->
    <p v-if="dish.description" class="dc-desc">{{ dish.description }}</p>
    <p v-else class="dc-desc">
      Selecciona las variantes que se ofrecerán con este plato base. Al desactivarlas aquí, se
      eliminarán del menú del cliente.
    </p>

    <!-- Variants -->
    <div class="dc-variants" v-if="dish.variants.length > 0">
      <div v-for="(v, i) in dish.variants" :key="i" class="dc-variant-row">
        <div class="dc-variant-info">
          <span class="dc-variant-name">{{ v.name }}</span>
          <span class="dc-variant-price">{{
            v.price > 0 ? `+$${Number(v.price).toFixed(2)}` : 'Gratis'
          }}</span>
        </div>
        <label class="dc-toggle">
          <input type="checkbox" :checked="v.active" @change="toggleVariant(i, $event)" />
          <span class="dc-toggle-track">
            <span class="dc-toggle-thumb"></span>
          </span>
        </label>
      </div>

      <!-- Add variant inline -->
      <button class="dc-add-variant" @click="addVariantInline">
        <svg width="11" height="11" viewBox="0 0 11 11" fill="none">
          <path d="M4.5 6H0V4.5H4.5V0H6V4.5H10.5V6H6V10.5H4.5V6Z" fill="#5B5B5B" />
        </svg>
        Añadir Variante
      </button>
    </div>

    <div v-else class="dc-variants">
      <button class="dc-add-variant" @click="addVariantInline">
        <svg width="11" height="11" viewBox="0 0 11 11" fill="none">
          <path d="M4.5 6H0V4.5H4.5V0H6V4.5H10.5V6H6V10.5H4.5V6Z" fill="#5B5B5B" />
        </svg>
        Añadir Variante
      </button>
    </div>
  </div>
</template>

<script setup>
const props = defineProps({ dish: Object })
const emit = defineEmits(['edit', 'delete', 'update'])

function toggleDish(e) {
  emit('update', { ...props.dish, active: e.target.checked })
}

function toggleVariant(i, e) {
  const variants = props.dish.variants.map((v, idx) =>
    idx === i ? { ...v, active: e.target.checked } : { ...v },
  )
  emit('update', { ...props.dish, variants })
}

function addVariantInline() {
  emit('edit', props.dish)
}
</script>

<style scoped>
.dish-card {
  padding: 32px;
  background: white;
  box-shadow: 0px 8px 24px rgba(140, 74, 0, 0.04);
  border-radius: 12px;
  outline: 1px solid rgba(174, 173, 172, 0.1);
  display: flex;
  flex-direction: column;
  gap: 23px;
  margin-bottom: 4px;
}

/* Header */
.dc-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.dc-title {
  font-size: 24px;
  font-family: 'Liberation Sans', 'Arial', sans-serif;
  font-weight: 700;
  color: #2e2f2f;
  line-height: 32px;
}
.dc-actions {
  display: flex;
  align-items: center;
  gap: 8px;
}
.dc-icon-btn {
  padding: 8px;
  border-radius: 9999px;
  border: none;
  background: transparent;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.15s;
}
.dc-icon-btn:hover {
  background: #f2f0f0;
}

/* Toggle */
.dc-toggle {
  position: relative;
  width: 40px;
  height: 20px;
  cursor: pointer;
}
.dc-toggle input {
  opacity: 0;
  width: 0;
  height: 0;
  position: absolute;
}
.dc-toggle-track {
  position: absolute;
  inset: 0;
  background: #e4e2e2;
  border-radius: 10px;
  transition: background 0.2s;
}
.dc-toggle input:checked ~ .dc-toggle-track {
  background: #705900;
}
.dc-toggle-thumb {
  position: absolute;
  width: 15px;
  height: 15px;
  background: white;
  border-radius: 50%;
  top: 2.5px;
  left: 2.5px;
  transition: transform 0.2s;
  border: 0.5px solid white;
}
.dc-toggle input:checked ~ .dc-toggle-track .dc-toggle-thumb {
  transform: translateX(20px);
}

/* Description */
.dc-desc {
  font-size: 14px;
  font-family: 'Liberation Sans', 'Arial', sans-serif;
  font-weight: 400;
  color: #5b5b5b;
  line-height: 22.75px;
}

/* Variants */
.dc-variants {
  display: flex;
  flex-direction: column;
  padding-top: 8.7px;
}
.dc-variant-row {
  height: 74px;
  padding: 16px;
  background: rgba(242, 240, 240, 0.4);
  border-radius: 8px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2px;
  outline: 1px solid rgba(0, 0, 0, 0);
}
.dc-variant-info {
  display: flex;
  flex-direction: column;
  gap: 2px;
}
.dc-variant-name {
  font-size: 16px;
  font-family: 'Liberation Sans', 'Arial', sans-serif;
  font-weight: 700;
  color: #2e2f2f;
  line-height: 24px;
}
.dc-variant-price {
  font-size: 12px;
  font-family: 'Liberation Sans', 'Arial', sans-serif;
  font-weight: 400;
  color: #5b5b5b;
  line-height: 16px;
}

/* Add variant */
.dc-add-variant {
  padding: 16px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  border-radius: 8px;
  outline: 2px solid rgba(174, 173, 172, 0.4);
  background: transparent;
  border: none;
  cursor: pointer;
  font-size: 14px;
  font-family: 'Liberation Sans', 'Arial', sans-serif;
  font-weight: 600;
  color: #5b5b5b;
  line-height: 20px;
  width: 100%;
  transition: outline-color 0.15s;
  margin-top: 4px;
}
.dc-add-variant:hover {
  outline-color: rgba(140, 74, 0, 0.4);
}
</style>
