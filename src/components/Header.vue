<script lang="ts">
import {defineComponent} from "vue";

export default defineComponent({
  name: "HeaderWithSideInfo"
});
</script>

<template>
  <header class="header">
    <nav class="header__nav">
      <ul class="header__nav-list">
        <li><a href="#" class="header__nav-list-link"> <i class="bi bi-house"></i> Bosh sahifa </a></li>
        <li><a href="#" class="header__nav-list-link"> <i class="bi bi-bag"></i> Mahsulotlar </a></li>
      </ul>
      <h1 class="header__nav-title">ihwaniy <span class="header__nav-title-span">Shops</span></h1>
      <ul class="header__nav-list-second">
        <li><a href="#" class="header__nav-list-link"> <i class="bi bi-chat-dots"></i> Reaksiyalar </a></li>
        <li><a href="#" class="header__nav-list-link"> <i class="bi bi-info-circle"></i> Ma'lumot </a></li>
      </ul>
    </nav>
    <!-- HERO CONTENT -->
    <div class="header__content container">

      <h1 class="header__content-title shadow">🛍 Bosh sahifa</h1>

      <div class="header__content-info">

        <!-- LEFT IMAGE -->
        <div class="header__content-left">
          <img src="@/assets/images/back.jpg"
               alt="product"
               class="header__content-info-img shadow"/>
        </div>

        <!-- RIGHT INFO BOX -->
        <div class="header__content-right shadow info-box">
          <h2 class="header__content-info-title">
            💰 Narxi: <b>269 000 so'm</b>
          </h2>

          <p class="header__content-info-text">
            📏 Razmerlar: S, M, L, XL, 2XL, 3XL<br/>
            🎨 Ranglar: ⚪ Oq, ⚫ Qora
          </p>

          <a href="https://t.me/ihwaniy_shop" target="_blank" class="order-btn">
            📩 Buyurtma
          </a>
        </div>

      </div>

    </div>

  </header>
</template>

<style scoped>
.header {
  min-height: 100vh;
  color: white;
  background: url("@/assets/images/da849eb8-5888-4905-8bcf-dda57ba06414.png") no-repeat center/cover;
}

.header__nav {
  background: #000;
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  padding: 25px 40px;
  animation: dropDown .5s ease forwards;
}

.header__nav-list, .header__nav-list-second {
  display: flex;
  gap: 30px;
  list-style: none;
}

.header__nav-list-link {
  text-decoration: none;
  color: white;
  font-family: 'oswald-bold';
  display: flex;
  align-items: center;
  gap: 6px;
}

.header__nav-title {
  font-size: 42px;
  font-weight: 800;
  color: #e8e8e8;
  margin: 0;
  display: flex;
  flex-direction: column;
  line-height: 1;
  animation: slideDown 0.8s ease-out;
  position: relative;
}

.header__nav-title-span {
  font-size: 18px;
  font-weight: 400;
  color: #6b6666;
  letter-spacing: 2px;
  margin-top: -5px;
  animation: slideDown 0.8s ease-out 0.2s both;
  text-align: center;
}

/* HERO CONTENT */
.header__content {
  margin-top: 50px;
  display: flex;
  flex-direction: column;
  gap: 30px;
  align-items: center;
}

.header__content-title {
  font-family: 'oswald-bold';
  font-size: 36px;
  text-align: center;
  text-shadow: 2px 2px 12px rgba(0, 0, 0, 0.5);
}

/* INFO SECTION */
.header__content-info {
  display: flex;
  flex-direction: row;
  gap: 40px;
  max-width: 1000px;
  width: 100%;
  flex-wrap: wrap;
  justify-content: center;
  align-items: flex-start;
}

/* LEFT IMAGE */
.header__content-left {
  flex: 1;
  display: flex;
  justify-content: center;
}

.header__content-info-img {
  width: 100%;
  max-width: 350px;
  border-radius: 20px;
  object-fit: cover;
  opacity: .95;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.header__content-info-img.shadow {
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.3);
}

.header__content-info-img:hover {
  transform: scale(1.05);
  box-shadow: 0 12px 35px rgba(0, 0, 0, 0.4);
}

/* RIGHT INFO BOX */
.header__content-right {
  flex: 1;
  background: rgba(0, 0, 0, 0.7);
  padding: 25px;
  border-radius: 20px;
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.header__content-right.shadow {
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.25);
}

.header__content-info-title {
  font-size: 28px;
  margin-bottom: 10px;
}

.header__content-info-text {
  font-size: 16px;
  line-height: 1.8;
  color: white;
}

/* ORDER BUTTON */
.order-btn {
  display: inline-block;
  background: #ff6b6b;
  color: white;
  text-decoration: none;
  padding: 10px 20px;
  border-radius: 10px;
  font-weight: bold;
  text-align: center;
  transition: all 0.3s ease;
}

.order-btn:hover {
  background: #ff4757;
  transform: scale(1.05);
}

/* RESPONSIVE */
@media (max-width: 992px) {
  .header__content-info {
    flex-direction: column;
    align-items: center;
  }

  .header__content-info-img {
    max-width: 100%;
  }

  .header__content-right {
    width: 90%;
  }
}

@media (max-width: 480px) {
  .header__content-title {
    font-size: 28px;
  }

  .order-btn {
    padding: 8px 15px;
  }
}
</style>