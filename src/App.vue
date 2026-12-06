<script setup></script>
import { ref } from 'vue'

const product = ref('Socks')
</script>

<template>
  <div class="product-display">
    <div class="product-container">
      <div class="product-info">
        <h1>Socks</h1>
          <p>{{ product }}</p>
      </div>
    </div>
  </div>
</template>