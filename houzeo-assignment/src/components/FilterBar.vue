<template>
  <div class="filter-bar">
    <div class="box"><input placeholder="Austin, TX" /></div>
    <div class="box"><select><option>For Sale</option></select></div>
    <div class="box"><select><option>Price</option></select></div>
    <div class="box"><select><option>Beds & Baths</option></select></div>
    <div class="box"><select><option>Property Type</option></select></div>
    <button class="filter">⚙ Filters</button>
    <button class="save">Save Search</button>
  </div>
</template>

<style scoped>
.filter-bar {
  display: flex;
  gap: 10px;
  padding: 12px 16px;
  border-bottom: 1px solid #eee;
  overflow-x: auto;
}

.box {
  border: 1px solid #ccc;
  border-radius: 20px;
  padding: 6px 12px;
  transition: border-color 0.3s;
}

.box:hover {
  border-color: #0066ff;
}

input, select {
  border: none;
  outline: none;
  background: transparent;
}

.filter {
  border: 1px solid #ccc;
  border-radius: 20px;
  padding: 6px 14px;
}

.save {
  background: #0066ff;
  color: #fff;
  border: none;
  border-radius: 20px;
  padding: 6px 14px;
}
</style>
