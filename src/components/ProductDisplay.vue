<script setup>
import { ref, computed } from 'vue'
import socksGreenImage from '@/assets/images/socks_green.jpeg'
import socksBlueImage from '@/assets/images/socks_blue.jpeg'
import ProductDetails from '@/components/ProductDetails.vue';

const product = ref('Socks')
const brand = ref('Osky Brand')

const props= defineProps({
    usuarioPremium: {
        type: Boolean,
        required: true
    }
})

const image = computed(()=>{
  return variants.value[index.value].image
})

const shipping = computed(()=>{
    if (props.usuarioPremium) {
        return 'Free'
    }
    else{
        return 2.99
    } 

})



const inStock = computed(()=>{
  return variants.value[index.value].quantity > 0 ? true : false
})

const title = computed(()=>{
  return brand.value + ' ' + product.value
})

const index =ref(0)
const details = ref(['50% cotton', '30% wool', '20% polyester'])

const availability = computed(() => {

  return variants.value[index.value].quantity > 0 ? "In stock" : "Out of stock"

})

const onSale = ref (false)

const inSale = computed(()=>{
  return onSale.value ? "is on sale" : "not on sale"
})

const emit = defineEmits(['updateCart', ['removeItem']])

const addToCart = () => {
    emit('updateCart', variants.value[index.value].id )
}

const removeFromCart = () => {
    emit('removeItem', variants.value[index.value].id )
}


const variants = ref([
  { id: 2234, color: 'green', image: socksGreenImage, quantity: 20 },
  { id: 2235, color: 'blue', image: socksBlueImage, quantity: 5},
])



const updateVariant = (x) =>{
  index.value = x
  //console.log (index.value)
} 

</script>  
   
<template>
  <div class="product-display">
    <div class="product-container">
      <div class="product-image">    
        <img :class="[!inStock ? 'out-of-stock-img': '']" v-bind:src="image">
      </div>
      <div class="product-info"> 
        <h1>{{ title }}</h1>
        <p> {{ availability }}</p>
        <p> Shipping: {{ shipping }}</p>
        <product-details :detalles="details" ></product-details>

        <div 
          v-for="(variant, x) in variants" 
          :key="variant.id"
          @mouseover="updateVariant(x)"
          class="color-circle"
          :style="{ backgroundColor: variant.color }"
        >
        </div>
        <p> {{ brand + ' ' + variants[index].color + ' ' + inSale }} </p>
        <button
          class="button" 
          :class="{ disabledButton: !inStock }"
          :disabled="!inStock"
          @click="addToCart"
        >
          Add to cart
        </button>

        <button
          class="button" 
          :class="{ disabledButton: !inStock }"
          :disabled="!inStock"
          @click="removeFromCart"
        >
          Remove from Cart
        </button>
      </div>
    </div>
  </div>
</template>