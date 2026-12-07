<script setup>
import { ref } from 'vue'
import socksGreenImage from'./assets/images/socks_green.jpeg'

const product = ref('Socks')
const image = ref(socksGreenImage)
const inStock = ref(true)

const details = ref(['50% cotton', '30% wool', '20% polyester'])

const variants = ref([
  { id: 1, color: 'green', image: socksGreenImage },
{ id: 2, color: 'blue', image: socksBlueImage }
])

const sizes = ref(['S', 'M', 'L', 'XL']) 

const cart = ref(0)

const addToCart = () => cart.value += 1
const removeFromCart = () => cart.value -= 1

const updateImage = (variantImage) => {
  image.value = variantImage
}

</script>

<template>
  <div class="nav-bar"></div>
  <div class="product-display">
    <div class="product-container">
      <div class="product-image">
        <img :src="image">
      </div>
      <div class="product-info">
        <h1>Socks</h1>
          <h1>{{ product }}</h1>
          <p v-if="inStock">In Stock</p>
          <p v-else-if="inventory <= 10 && inventory > 0">Almost sold out!</p>
          <p v-else>Out of Stock</p>
          <ul>
            <li v-for="detail in details">{{ detail }}</li>
          </ul>
          <div v-for="variant in variants" 
          :key="variant.id"
          @mouseover="updateImage(variant.image)"
          >
            {{  variant.color }}</div>
          <div v-for="size in sizes" :key="size">{{ size }}</div>
          <button class="button" @click="addToCart">Add to Cart</button>
          <button class="button" @click="removeFromCart">Remove from Cart</button>
        </div>
    </div>
  </div>
</template>