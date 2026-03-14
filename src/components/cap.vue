<script lang="ts">
import { defineComponent } from 'vue'

export default defineComponent({
  name: "CapHeader"
})
</script>

<template>
  <header class="header">
    <div class="header__content container">

      <!-- TITLE -->
      <h1 class="header__content-title shadow">🛍 Arab Kepka</h1>

      <div class="header__content-info">

        <!-- SINGLE IMAGE -->
        <div class="header__content-left">
          <img src="@/assets/images/46.jpg" alt="kepka" class="header__content-info-img shadow"/>
        </div>

        <!-- RIGHT TEXT -->
        <div class="header__content-right shadow">
          <h2 class="header__content-info-title">
            IHWANIY.uz Premium Kepka
          </h2>

          <p class="header__content-info-text">
            Rang:
            Qora ✅
            Kulrang ⚪️

            Narx:
            119.000 ❌
            79.000 ✅

            Murojat uchun:
            @Khusainov_2908 👨‍💼

            ⸻

            ℹ️ Eslatma:❗️
            Buyurtmalar o‘rtacha 1–3 kun ichida tayyorlab beriladi.
          </p>

          <!-- BUY BUTTON -->
          <a href="https://t.me/ihwaniy_shop" target="_blank" class="order-btn shadow">
            📩 Buyurtma
          </a>
        </div>

      </div>

    </div>
  </header>
</template>

<style scoped>
.header{
  background: linear-gradient(135deg, #1e1e1e, #312c2c); /* oq emas */
  padding: 60px 0;
}

/* CONTAINER */
.header__content{
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 40px;
}

/* TITLE */
.header__content-title{
  display: flex;
  justify-content: center;
  font-family: 'oswald-bold';
  font-size: 48px;
  color: #fff;
  text-shadow: 2px 2px 12px rgba(0,0,0,0.5);
}

/* INFO SECTION */
.header__content-info{
  display: flex;
  align-items:flex-start;
  gap:40px;
  width:100%;
  flex-wrap: wrap;
  justify-content: center;
}

/* SINGLE IMAGE */
.header__content-left{
  display: flex;
  justify-content: center;
}

.header__content-info-img{
  width:100%;
  max-width: 300px;
  border-radius: 20px;
  object-fit: cover;
  opacity:0.95;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.header__content-info-img.shadow{
  box-shadow: 0 8px 20px rgba(0,0,0,0.25);
}

.header__content-info-img:hover{
  transform: scale(1.05);
  box-shadow: 0 12px 30px rgba(0,0,0,0.35);
}

/* RIGHT TEXT */
.header__content-right{
  flex: 1;
  background: rgba(255,255,255,0.05);
  padding: 25px;
  border-radius: 20px;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.header__content-right.shadow{
  box-shadow: 0 8px 25px rgba(0,0,0,0.25);
}

.header__content-info-title{
  font-size: 28px;
  font-family: 'oswald-bold';
  margin-bottom: 20px;
  color: #fff;
  text-shadow: 1px 1px 6px rgba(0,0,0,0.6);
}

.header__content-info-text{
  font-size: 16px;
  line-height:1.8;
  font-family: 'oswald-bold';
  white-space: pre-line;
  color:#fff;
  text-shadow: 1px 1px 4px rgba(0,0,0,0.4);
}

/* BUY BUTTON */
.order-btn{
  display:inline-block;
  background:#ff6b6b;
  color:white;
  text-decoration:none;
  padding:12px 25px;
  border-radius:12px;
  font-weight:bold;
  text-align:center;
  transition: all 0.3s ease;
  width: fit-content;
}

.order-btn:hover{
  background:#ff4757;
  transform: scale(1.05);
  box-shadow: 0 8px 20px rgba(0,0,0,0.3);
}

/* RESPONSIVE */
@media (max-width: 992px){
  .header__content-info{
    flex-direction: column;
    align-items: center;
  }

  .header__content-info-img{
    max-width: 100%;
  }

  .header__content-right{
    width: 100%;
  }

  .header__content-title{
    font-size: 36px;
    padding:30px 0;
  }
}

@media(max-width:480px){
  .order-btn{
    padding:10px 18px;
  }
}
</style>