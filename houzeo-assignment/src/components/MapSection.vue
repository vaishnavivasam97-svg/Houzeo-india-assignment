<template>
  <div class="map">
    <iframe
      src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d110404.38423151603!2d-97.8934739!3d30.3077609!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x8644b59ac9a0e44d%3A0x5b9db7b29c2b7a0a!2sAustin%2C%20TX!5e0!3m2!1sen!2sus!4v1704350000000"
      loading="lazy"
      referrerpolicy="no-referrer-when-downgrade"
      allowfullscreen=""
    ></iframe>
  </div>
</template>

<style scoped>
.map {
  width: 50%;
  height: calc(100vh - 160px);
}

iframe {
  width: 100%;
  height: 100%;
  border: none;
  border-radius: 8px;
}
</style>
