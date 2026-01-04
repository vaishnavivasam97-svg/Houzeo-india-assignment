<template>
  <div class="card">
    <div class="image">
      <img :src="image" alt="property" loading="lazy" />
      <div class="days">6 days on Houzeo</div>
    </div>

    <div class="content">
      <h4>{{ title }}</h4>
      <h2>{{ price }}</h2>
      <p>{{ info }}</p>
      <p>{{ location }}</p>
    </div>

    <div class="heart">♡</div>
  </div>
</template>

<script>
export default {
  props: {
    image: String,
    title: String,
    price: String,
    info: String,
    location: String
  }
}
</script>

<style scoped>
.card {
  border: 1px solid #eee;
  border-radius: 10px;
  overflow: hidden;
  position: relative;
  background: #fff;
  transition: box-shadow 0.3s;
}

.card:hover {
  box-shadow: 0 6px 16px rgba(0,0,0,0.1);
}

.image img {
  width: 100%;
  height: 200px;
  object-fit: cover;
}

.days {
  position: absolute;
  top: 10px;
  left: 10px;
  background: #fff;
  padding: 4px 8px;
  font-size: 12px;
  border-radius: 6px;
}

.content {
  padding: 12px;
}

.content h4 {
  margin: 0 0 6px;
  font-size: 14px;
}

.content h2 {
  margin: 0 0 6px;
  font-size: 18px;
}

.content p {
  margin: 2px 0;
  font-size: 13px;
  color: #555;
}

.heart {
  position: absolute;
  top: 10px;
  right: 10px;
  font-size: 18px;
}
</style>
