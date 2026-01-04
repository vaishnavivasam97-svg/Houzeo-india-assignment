<template>
  <div class="list">
    <PropertyCard
      v-for="(item, index) in properties"
      :key="index"
      :image="item.image"
      :title="item.title"
      :price="item.price"
      :info="item.info"
      :location="item.location"
    />
  </div>
</template>

<script>
import PropertyCard from './PropertyCard.vue'

import img1 from '../assets/1.png'
import img2 from '../assets/2.png'
import img3 from '../assets/3.png'
import img4 from '../assets/4.png'

export default {
  components: { PropertyCard },
  data() {
    return {
      properties: [
        {
          image: img1,
          title: 'House For Sale',
          price: '$3,349,000',
          info: '4 Beds · 3 Baths · 998 sqft',
          location: 'Austin, TX'
        },
        {
          image: img2,
          title: 'Condo For Sale',
          price: '$2,150,000',
          info: '3 Beds · 2 Baths · 850 sqft',
          location: 'Austin, TX'
        },
        {
          image: img3,
          title: 'Villa For Sale',
          price: '$4,250,000',
          info: '5 Beds · 4 Baths · 1200 sqft',
          location: 'Austin, TX'
        },
        {
          image: img4,
          title: 'Villa For Sale',
          price: '$4,250,000',
          info: '5 Beds · 4 Baths · 1200 sqft',
          location: 'Austin, TX'
        }
      ]
    }
  }
}
</script>

<style scoped>
.list {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 20px;
}

/* MOBILE */
@media (max-width: 768px) {
  .list {
    grid-template-columns: 1fr;
  }
}
</style>
