<script setup>
import { reactive } from 'vue'

const emit = defineEmits(['review-submitted'])

    const review = reactive({
        name: '',
        content: '',
        rating: null,
        recommend: null
    })

    const onSubmit = () => {
        if(review.name === '' || review.content === '' || review.rating === null) {
            alert('Review is incomplete. Please fill out every field.')
            return
        }
        const productReview = {
            name: review.name,
            content: review.content,
            rating: review.rating, 
            recommend: review.recommend
        }
        emit('review-submitted', productReview)
        review.name = ''
        review.content = ''
        review.rating = null
        review.recommend = null
    }
</script>

<template>
    <form class="review-form" @submit.prevent="onSubmit">
        <h3>Leave a Review</h3>
        <label for="name">Name:</label>
        <input id="name" v-model="review.name">

        <label for="review">Review:</label>
        <textarea id="review" v-model="review.content"></textarea>

        <label for="rating">Rating:</label>
        <select id="rating" v-model.number="review.rating">
            <option>5</option>
            <option>4</option>
            <option>3</option>
            <option>2</option>
            <option>1</option>
        </select>
        <label for="recommend">Would you recommend this product?</label>
        <select id="recommend" v-model="review.recommend">
            <option :value="true">Yes</option>
            <option :value="false">No</option>
        </select>

        <button type="submit">Submit</button>
    </form>
</template>