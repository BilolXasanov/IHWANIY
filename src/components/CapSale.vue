<script lang="ts">
import { defineComponent } from 'vue'

export default defineComponent({
  name: "CapSale"
})
</script>

<template>
  <section class="cap">
    <div class="cap__content container">

      <h1 class="cap__content-title">Kepkalar uchun chegirma</h1>

      <div class="cap__content-box">

        <!-- IMAGES -->
        <div class="cap__content-images">
          <img src="@/assets/images/13.jpg" alt="kepka" class="cap__content-img">
          <img src="@/assets/images/14.jpg" alt="kepka" class="cap__content-img">
        </div>

        <!-- TEXT -->
        <div class="cap__content-info">
          <p class="cap__content-text">
            Bugundan boshlab kepkalarni narxi tushdi 😉
          </p>

          <p class="cap__content-text">
            <b>Ranglar:</b><br>
            Oq ⚪️ <br>
            Qora ⚫️
          </p>

          <p class="cap__content-text">
            <b>Narxlar:</b> 💸 <br>
            210.000 ❌ <br>
            119.000 ❌ <br>
            79.000 ✅
          </p>

          <p class="cap__content-text">
            Zakaz berish uchun adminga murojat qiling 😉<br>
            <b>@Khusainov_2908</b>
          </p>

          <a href="https://t.me/ihwaniy_shop" target="_blank" class="cap__btn">
            Buyurtma berish
          </a>

        </div>

      </div>

    </div>
  </section>
</template>

<style scoped>

.cap{
  background: linear-gradient(135deg,#1f1f1f,#2e2e2e);
  padding:60px 20px;
  color:white;
}

.cap__content{
  max-width:1200px;
  margin:auto;
}

.cap__content-title{
  text-align:center;
  font-size:clamp(28px,4vw,42px);
  margin-bottom:40px;
}

.cap__content-box{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:40px;
  align-items:center;
}

.cap__content-images{
  display:flex;
  gap:20px;
  flex-wrap:wrap;
}

.cap__content-img{
  width:100%;
  max-width:260px;
  border-radius:18px;
  object-fit:cover;
  box-shadow:0 10px 30px rgba(0,0,0,0.4);
  transition:0.3s;
}

.cap__content-img:hover{
  transform:scale(1.05);
}

.cap__content-info{
  width:100%;
  max-width:420px;
  background:rgba(255,255,255,0.05);
  padding:25px;
  border-radius:18px;
}

.cap__content-text{
  margin-bottom:15px;
  line-height:1.6;
  font-size:15px;
}

.cap__btn{
  display:inline-block;
  margin-top:10px;
  padding:12px 25px;
  background:#ff4d4d;
  border-radius:10px;
  text-decoration:none;
  color:white;
  font-weight:bold;
  transition:0.3s;
}

.cap__btn:hover{
  background:#ff2e2e;
  transform:scale(1.05);
}

/* TABLET */

@media(max-width:900px){

  .cap__content-box{
    grid-template-columns:1fr;
    text-align:center;
  }

  .cap__content-images{
    justify-content:center;
  }

}

/* PHONE */

@media(max-width:500px){

  .cap__content-img{
    max-width:100%;
  }

  .cap__btn{
    width:100%;
  }

}
</style>