<template>
  <Header />
  <FilterBar />

  <div class="layout">
    <MapSection />
    <PropertyList />
  </div>
</template>

<script>
import Header from './components/Header.vue'
import FilterBar from './components/FilterBar.vue'
import MapSection from './components/MapSection.vue'
import PropertyList from './components/PropertyList.vue'

export default {
  components: {
    Header,
    FilterBar,
    MapSection,
    PropertyList
  }
}
</script>
