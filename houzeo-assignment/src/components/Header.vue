<template>
  <header class="header">
    <div class="mobile-only menu">☰</div>

    <div class="logo">Houzeo</div>

    <nav class="nav desktop-only">
      <a href="#">Product</a>
      <a href="#">How Houzeo Works</a>
      <a href="#">Reviews</a>
      <a href="#">Buy</a>
      <a href="#">Sell</a>
      <a href="#">Pricing</a>
    </nav>

    <div class="right">
      <span class="desktop-only">Sign In</span>
      <button class="desktop-only cta">Start Free Listing</button>
      <span class="mobile-only">👤</span>
    </div>
  </header>
</template>

<style scoped>
.header {
  height: 64px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 16px;
  border-bottom: 1px solid #eee;
}

.logo {
  font-size: 22px;
  font-weight: 700;
  color: #0066ff;
}

.nav a {
  margin: 0 10px;
  text-decoration: none;
  color: #333;
  font-size: 14px;
}

.cta {
  background: #0066ff;
  color: #fff;
  border: none;
  padding: 8px 12px;
  border-radius: 6px;
  margin-left: 10px;
}

.desktop-only { display: flex; }
.mobile-only { display: none; }

@media (max-width: 768px) {
  .desktop-only { display: none; }
  .mobile-only { display: block; }
  .logo {
    position: absolute;
    left: 50%;
    transform: translateX(-50%);
  }
}
</style>
