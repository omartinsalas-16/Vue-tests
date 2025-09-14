<script setup>
    import { ref, computed } from 'vue'
    import socksGreenImage from '@/assets/images/socks_green.jpeg'
    import socksBlueImage from '@/assets/images/socks_blue.jpeg'
    

    const props = defineProps({
        detalles: {
            type: Array,
            required: true
        }
    })
    
</script>

<template>
    <div class="product-info">
        <ul>
          <li v-for="detail in detalles"> {{ detail }}</li>
        </ul>
    </div>
    
</template>
