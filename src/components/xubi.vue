<script lang="ts">
import { defineComponent } from 'vue'

export default defineComponent({
  name: "IhwaniyShopHeader"
})
</script>

<template>
  <header class="header">
    <div class="header__content container">

      <!-- TITLE -->
      <h1 class="header__content-title shadow">🛍 Xudi spokoyna</h1>

      <div class="header__content-info">

        <!-- SINGLE IMAGE -->


        <!-- TEXT -->
        <div class="header__content-right shadow">
          <p class="header__content-info-text">
            Brendimizda ikki xil sifat mavjud: <strong>LUX</strong> va <strong>PREMIUM</strong>
          </p>

          <hr/>

          <p class="header__content-info-text">
            ✨ <strong>LUX SIFAT</strong><br/>
            • Razmerlar: S — XL<br/>
            • Ranglar: Oq, Qora<br/>
            • Material: Premiumga qaraganda sal yupqaroq, yengil va yumshoq<br/>
            • Futbolka: Mexsiz<br/>
            • Yozgi va kundalik kiyim uchun ideal
          </p>

          <p class="header__content-info-text">
            💵 <strong>LUX narxlari:</strong><br/>
            • Futbolka — 149,000 so‘m<br/>
            • Oversize — 189,000 so‘m<br/>
            • Switshot — 249,000 so‘m<br/>
            • Xudi — 269,000 so‘m<br/>
            • Zip Xudi — 369,000 so‘m
          </p>

          <hr/>

          <p class="header__content-info-text">
            👑 <strong>PREMIUM SIFAT</strong><br/>
            • Razmerlar: S — 3XL<br/>
            • Ranglar: Oq, Qora<br/>
            • Material: O‘rtacha qalinlikda, mustahkam<br/>
            • Variantlar: Mexli va Mexsiz mavjud<br/>
            • Sovuq mavsum uchun ham, kundalik uchun ham mos
          </p>

          <p class="header__content-info-text">
            💵 <strong>PREMIUM narxlari:</strong><br/>
            • Futbolka — 199,000 so‘m<br/>
            • Oversize — 219,000 so‘m<br/>
            • Switshot — 299,000 so‘m<br/>
            • Xudi — 339,000 so‘m<br/>
            • Zip Xudi — 439,000 so‘m
          </p>

          <hr/>

          <p class="header__content-info-text">
            Murojat uchun 👨‍💼<br/>
            Admin: @Khusainov_2908
          </p>

          <!-- BUY BUTTON -->
          <a href="https://t.me/ihwaniy_shop" target="_blank" class="order-btn shadow">
            📩 Buyurtma
          </a>

        </div>
        <div class="header__content-left">
          <img src="@/assets/images/xuba.png" alt="product" class="header__content-info-img shadow"/>
        </div>
      </div>

    </div>
  </header>
</template>

<style scoped>
.header{
  background: linear-gradient(135deg, #1e1e1e, #211f1f); /* oq emas */
  padding: 60px 20px;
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

/* SINGLE IMAGE */
.header__content-left{
  display: flex;
  justify-content: center;
}

.header__content-info-img{
  width:100%;
  max-width: 350px;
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
  gap: 20px;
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