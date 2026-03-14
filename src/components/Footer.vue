<script lang="ts">
import { defineComponent } from "vue";

export default defineComponent({
  name: "Footer"
});
</script>

<template>
  <footer class="footer">

    <div class="footer__container container">

      <!-- DELIVERY RU -->
      <div class="footer__box">
        <h3 class="footer__title">🇷🇺 Доставка</h3>

        <p class="footer__text">
          📍 По Ташкенту — через Yandex, доставка за 1/3 дня, быстро и удобно.
        </p>

        <p class="footer__text">
          📦 По областям — через BTS/EMU, срок доставки 3/5 дней, стоимость от 25 000 до 50 000 сум.
        </p>

        <p class="footer__text">
          🌍 В страны СНГ — через CDEK, доставка за 10/16 дней, стоимость от 200 000 до 600 000 сум.
        </p>
      </div>


      <!-- DELIVERY UZ -->
      <div class="footer__box">
        <h3 class="footer__title">🇺🇿 Yetkazib berish</h3>

        <p class="footer__text">
          📍 Toshkent bo‘yicha — Yandex orqali, 1/3 kun ichida tez va qulay yetkaziladi.
        </p>

        <p class="footer__text">
          📦 Viloyatlarga — BTS/EMU orqali, 3/5 kun ichida, narxi 25 000 dan 50 000 so‘m gacha.
        </p>

        <p class="footer__text">
          🌍 SNG davlatlariga — CDEK orqali, 10/16 kun ichida yetkaziladi, narxi 200 000 dan 600 000 so‘m gacha.
        </p>
      </div>


      <!-- PRICES -->
      <div class="footer__box">
        <h3 class="footer__title">💎 Har bir mahsulot 2 xil sifatda</h3>

        <div class="footer__price">

          <div class="footer__price-box">
            <h4 class="footer__subtitle">✨ LUX</h4>

            <p>Futbolkalar — 149.000</p>
            <p>Oversize — 189.000</p>
            <p>Switshot — 249.000</p>
            <p>Xudi — 269.000</p>
          </div>

          <div class="footer__price-box">
            <h4 class="footer__subtitle">👑 PREMIUM</h4>

            <p>Futbolkalar — 199.000</p>
            <p>Oversize — 219.000</p>
            <p>Switshot — 299.000</p>
            <p>Xudi — 339.000</p>
          </div>

        </div>

        <p class="footer__phone">📞 +998 99 919 29 08</p>

      </div>

    </div>


    <!-- BOTTOM -->
    <div class="footer__bottom">
      <p>© Created by <b>Xasanov Zizi</b> for <b>Ihwaniy</b> ✨</p>
    </div>

  </footer>
</template>

<style scoped>

.footer{
  background:#0f0f0f;
  color:white;
  padding-top:60px;
}

.footer__container{
  max-width:1200px;
  margin:auto;
  display:flex;
  gap:40px;
  flex-wrap:wrap;
  justify-content:space-between;
}

.footer__box{
  flex:1;
  min-width:260px;
  background:#151515;
  padding:25px;
  border-radius:16px;
  box-shadow:0 10px 30px rgba(0,0,0,0.5);
}

.footer__title{
  font-size:20px;
  margin-bottom:15px;
}

.footer__text{
  font-size:14px;
  margin-bottom:10px;
  line-height:1.6;
}

.footer__price{
  display:flex;
  gap:20px;
}

.footer__subtitle{
  margin-bottom:10px;
}

.footer__phone{
  margin-top:15px;
  font-weight:bold;
}

.footer__bottom{
  margin-top:40px;
  text-align:center;
  padding:20px;
  border-top:1px solid #222;
  font-size:14px;
}

@media(max-width:900px){

  .footer__container{
    flex-direction:column;
  }

  .footer__price{
    flex-direction:column;
  }

}

</style>