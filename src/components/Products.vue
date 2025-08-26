<template>
  <div class="products-container">
    <h2>Products</h2>
    <ul class="product-list">
      <li
        v-for="(p, i) in products"
        :key="i"
        :class="p.price >= 1000 ? 'expensive' : 'affordable'"
        class="product-item"
      >
        <span class="product-name">{{ p.name }}</span>
        <span v-if="showPrices" class="product-price">{{ toUsd(p.price) }}</span>
      </li>
    </ul>
    <p class="total-price">Total Price: {{ toUsd(total) }}</p>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { toUsd as _toUsd } from '../helpers.js'

const toUsd = _toUsd

const products = ref([
  { name: 'USB-C Hub', price: 850 },
  { name: 'Keyboard', price: 1850 },
])

const showPrices = ref(true)

const total = computed(() =>
  products.value.reduce((sum, product) => sum + product.price, 0)
)
</script>

<style scoped>
.products-container {
  max-width: 400px;
  margin: 20px auto;
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
  background: #f9f9f9;
  border: 1px solid #ddd;
  border-radius: 6px;
  padding: 20px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

h2 {
  text-align: center;
  color: #333;
  margin-bottom: 20px;
  font-weight: 600;
}

.product-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.product-item {
  display: flex;
  justify-content: space-between;
  padding: 10px 12px;
  border-bottom: 1px solid #e0e0e0;
  align-items: center;
  font-size: 16px;
}

.product-item:last-child {
  border-bottom: none;
}

.product-name {
  flex: 1;
}

.product-price {
  min-width: 80px;
  text-align: right;
  font-weight: 500;
}

/* Color coding */
.expensive {
  color: #c53030; /* dark red */
  font-weight: 700;
}

.affordable {
  color: #2f855a; /* dark green */
}

/* Total price styling */
.total-price {
  margin-top: 20px;
  padding-top: 15px;
  border-top: 2px solid #ccc;
  font-weight: 700;
  font-size: 18px;
  text-align: right;
  color: #222;
}
</style>
