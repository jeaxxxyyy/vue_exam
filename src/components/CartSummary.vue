<template>
  <p>Cart is empty</p>
  <p>Items in cart: {{ itemCount }}</p>
</template>

<script setup>
defineProps({ itemCount: Number })
</script>
