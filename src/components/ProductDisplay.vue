<script setup>
import { ref, computed } from 'vue'
import ReviewForm from '@/components/ReviewForm.vue'
import ReviewList from '@/components/ReviewList.vue'
import socksGreenImage from '@/assets/images/socks_green.jpeg'
import socksBlueImage from '@/assets/images/socks_blue.jpeg'
import outOfStockImage from '@/assets/images/out_of_stock.jpeg'

const props = defineProps({
  premium: {
    type: Boolean,
    required: true
  },
  details: {
    type: Array,
    required: true
  }
})

const emit = defineEmits(['add-to-cart', 'remove-from-cart'])

const product = ref('Socks')
const brand = ref('Vue Mastery')

const selectedVariant = ref(0)

const ProductDetails = ref(['50% cotton', '30% wool', '20% polyester'])

const variants = ref([
  { id: 2234, color: 'green', image: socksGreenImage, quantity: 50 },
  { id: 2235, color: 'blue', image: socksBlueImage, quantity: 0 },
  { id: 2001, color: 'outOfStock', image: outOfStockImage }
])

const sizes = ref(['S', 'M', 'L', 'XL']) 

const onSale = ref(true)

const reviews = ref([])

const addToCart = () => {
    emit('add-to-cart', variants.value[selectedVariant.value].id )
}

const productRemoval = () => {
  emit('remove-from-cart', variants.value[selectedVariant.value].id)
}

const saleMessage = computed(() => {
  return onSale.value ? brand.value + ' ' + product.value + ' is on sale' : ''
})
const title = computed(() => {
  return brand.value + ' ' + product.value
})
const image = computed(() => {
  return variants.value[selectedVariant.value].image
})

const inStock = computed(() => {
  return variants.value[selectedVariant.value].quantity > 0
})

const shipping = computed(() => {
  if (props.premium) {
    return 'Free'}
else {
  return 2.99
}
})

const addReview = (review) => {
  reviews.value.push(review)
}
</script>

<template>
      <div class="product-display">
    <div class="product-container">
      <div class="product-image">
        <img :src="image">
      </div>
      <div class="product-info">
        <h1>Socks</h1>
          <h1>{{ title }}</h1>
          <p v-if="inStock">In Stock</p>
          <p v-else-if="inventory <= 10 && inventory > 0">Almost sold out!</p>
          <p v-else>Out of Stock</p>
          <p>Shipping: {{ shipping }}</p>
          <ul>
            <li v-for="detail in details">{{ detail }}</li>
          </ul>
          <div v-for="(variant, index) in variants" 
          :key="variant.id"
          @mouseover="selectedVariant = index"
          class="color-circle active"
          :style="{ backgroundColor: variant.color }"
         </div>
          </div>
          <button
          class="button"
          :class="{ disabledButton: !inStock }"
          :disabled="!inStock"
          @click="addToCart"
          > 
          Add to Cart
        </button>
        <button
          class="button"
          :class="{ disabledButton: !inStock }"
          :disabled="!inStock"
          @click="productRemoval"
        > 
          Remove from Cart
        </button>
        </div>
        <div <img :src="image" 
        :class="{ 'out-of-stock-img': !inStock }">
        </div> 
        <ReviewList v-if="reviews.length > 0" :reviews="reviews"></ReviewList>
        <ReviewForm @review-submitted="addReview"></ReviewForm>
</template>