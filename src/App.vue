<template>
  <h1>ITEMS: </h1>
  <Products />
  <CartSummary :itemCount="2" />
</template>

<script setup>
import Products from './components/Products.vue'
import CartSummary from './components/CartSummary.vue'
</script>
