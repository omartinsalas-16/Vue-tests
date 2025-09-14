<script setup>
import { ref } from 'vue'
import ProductDisplay from './components/ProductDisplay.vue';
const cart = ref([])
const premium = ref(false)
const addToCart = (itemID)=>{

  cart.value.push(itemID)
} 

const removeFromCart = (itemID)=>{

  let index = cart.value.findIndex(item=>item===itemID)
  console.log(index)
  if (index!==-1) cart.value.splice(index, 1)
} 

</script>  
   
<template>
  <div class="nav-bar"></div>
  <div class="cart">Cart({{ cart }})</div>
  <product-display :usuario-premium="premium" @updateCart="addToCart" @removeItem="removeFromCart"></product-display>
</template>