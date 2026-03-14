<script lang="ts">
import { defineComponent } from 'vue'

export default defineComponent({
  name: "ParaHoodieHeader2"
})
</script>

<template>
  <header class="header">
    <div class="header__content container">

      <!-- TITLE -->
      <h1 class="header__content-title shadow">IHWANIY.uz — Para Hoodie</h1>

      <div class="header__content-info">

        <!-- LEFT IMAGES -->


        <!-- RIGHT TEXT -->
        <div class="header__content-right shadow">
          <p class="header__content-info-text">
            📏 <strong>Razmer:</strong><br/>
            S, M, L, XL, 2XL, 3XL
          </p>

          <p class="header__content-info-text">
            🎨 <strong>Ranglar:</strong><br/>
            Oq ⚪️<br/>
            Qora ⚫️
          </p>

          <p class="header__content-info-text">
            💸 <strong>Narxlar:</strong><br/>
            Futbolka — 189.000 ❌ / 149.000 ✅<br/>
            Oversize — 219.000 ❌ / 169.000 ✅<br/>
            Switshot — 269.000 ❌ / 239.000 ✅<br/>
            Xudi — 320.000 ❌ / 259.000 ✅
          </p>

          <hr/>

          <p class="header__content-info-text">
            Zakaz berish uchun adminga murojaat qiling 😉<br/>
            @Khusainov_2908 👨‍💼
          </p>

          <!-- BUY BUTTON -->
          <a href="https://t.me/ihwaniy_shop" target="_blank" class="order-btn shadow">
            📩 Buyurtma
          </a>

        </div>
        <div class="header__content-left">
          <img src="@/assets/images/2.jpg" alt="Para Hoodie 1" class="header__content-info-img shadow"/>
          <img src="@/assets/images/1.jpg" alt="Para Hoodie 2" class="header__content-info-img shadow"/>
        </div>
      </div>

    </div>
  </header>
</template>

<style scoped>
.header{
  background: linear-gradient(135deg, #1e1e1e, #2a2525);
  padding: 60px 20px;
  color:white;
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
  text-align: center;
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

/* LEFT IMAGES */
.header__content-left{
  display: flex;
  flex-direction: row;
  gap:20px;
  flex-wrap: wrap;
}

.header__content-info-img{
  width:100%;
  max-width: 290px;
  border-radius: 20px;
  object-fit: cover;
  opacity:0.95;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.header__content-info-img.shadow{
  box-shadow: 0 8px 25px rgba(0,0,0,0.3);
}

.header__content-info-img:hover{
  transform: scale(1.05);
  box-shadow: 0 12px 35px rgba(0,0,0,0.4);
}

/* RIGHT TEXT */
.header__content-right{
  flex: 1;
  background: rgba(255,255,255,0.05);
  padding: 25px;
  border-radius: 20px;
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.header__content-right.shadow{
  box-shadow: 0 8px 25px rgba(0,0,0,0.25);
}

.header__content-info-text{
  font-size: 16px;
  line-height:1.8;
  font-family: 'oswald-bold';
  white-space: pre-line;
  color:#fff;
  text-shadow: 1px 1px 4px rgba(0,0,0,0.4);
}

/* HR */
hr{
  border: 1px solid rgba(255,255,255,0.2);
  margin: 15px 0;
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
  align-self: flex-start;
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
    padding:20px 0;
  }
}

@media(max-width:480px){
  .order-btn{
    padding:10px 18px;
  }
}
</style>