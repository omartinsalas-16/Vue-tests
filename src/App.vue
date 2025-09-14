<script setup>
import { ref } from 'vue'
import ProductDisplay from './components/ProductDisplay.vue';
import ReviewForm from './components/ReviewForm.vue';
import ReviewList from '@/components/ReviewList.vue';

const cart = ref([])
const premium = ref(false)
const addToCart = (itemID)=>{

  cart.value.push(itemID)
} 

const reviewArray = ref([])

const removeFromCart = (itemID)=>{

  let index = cart.value.findIndex(item=>item===itemID)
  console.log(index)
  if (index!==-1) cart.value.splice(index, 1)
} 

const addReview = (review) => {
  reviewArray.value.push(review)
}

</script>  
   
<template>
  <div class="nav-bar"></div>
  <div class="cart">Cart({{ cart }})</div>
  <product-display :usuario-premium="premium" @updateCart="addToCart" @removeItem="removeFromCart"></product-display>
  <review-list :reviewsSon="reviewArray"></review-list>
  <review-form @review-submitted="addReview"> </review-form>
</template>