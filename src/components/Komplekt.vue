<script lang="ts">
import { defineComponent } from "vue";

export default defineComponent({
  name: "Komplekt"
});
</script>

<template>
  <section class="komplekt">
    <div class="komplekt__content container">

      <h1 class="komplekt__content-title">Komplekt</h1>

      <div class="komplekt__content-box">

        <!-- IMAGES -->
        <div class="komplekt__content-images">
          <img src="@/assets/images/komplect.jpg" alt="Xudi" class="komplekt__content-img">
          <img src="@/assets/images/34.jpg" alt="Kepka" class="komplekt__content-img">
          <img src="@/assets/images/27.jpg" alt="Chexol" class="komplekt__content-img">
        </div>

        <!-- INFO -->
        <div class="komplekt__content-info">

          <p class="komplekt__content-text">
            📏 <b>Razmer:</b><br>
            S, M, L, XL, 2XL, 3XL
          </p>

          <p class="komplekt__content-text">
            🎨 <b>Ranglar:</b><br>
            Oq ⚪️ <br>
            Qora ⚫️
          </p>

          <p class="komplekt__content-text">
            💸 <b>Narxlar:</b><br>

            <a href="https://t.me/ihwaniy_shop/73" target="_blank">Xudi</a> — 269.000 ✅<br>
            Kepka — 89.000 ✅<br>
            <a href="https://t.me/ihwaniy_shop/68" target="_blank">Chexol</a> — 85.000 ✅
          </p>

          <p class="komplekt__content-text">
            <b>Jami:</b><br>
            443.000 ❌<br>
            399.000 ✅
          </p>

          <p class="komplekt__content-text">
            Zakaz berish uchun adminga murojat qiling 😉<br>
            <b>@Khusainov_2908 👨‍💼</b>
          </p>

          <a href="https://t.me/ihwaniy_shop" target="_blank" class="komplekt__btn">
            Buyurtma berish
          </a>

        </div>

      </div>

    </div>
  </section>
</template>

<style scoped>
.komplekt{
  background: linear-gradient(135deg,#1f1f1f,#2b2b2b);
  padding:60px 20px;
  color:white;
}

.komplekt__content{
  max-width:1200px;
  margin:auto;
}

.komplekt__content-title{
  text-align:center;
  font-size:42px;
  margin-bottom:40px;
}

.komplekt__content-box{
  display:flex;
  gap:40px;
  flex-wrap:wrap;
  align-items:flex-start;
}

.komplekt__content-images{
  display:flex;
  gap:20px;
}

.komplekt__content-img{
  width:220px;
  border-radius:18px;
  object-fit:cover;
  box-shadow:0 10px 30px rgba(0,0,0,0.4);
  transition:0.3s;
}

.komplekt__content-img:hover{
  transform:scale(1.05);
}

.komplekt__content-info{
  max-width:420px;
  background:rgba(255,255,255,0.05);
  padding:25px;
  border-radius:18px;
}

.komplekt__content-text{
  margin-bottom:15px;
  line-height:1.6;
}

.komplekt__btn{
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

.komplekt__btn:hover{
  background:#ff2e2e;
  transform:scale(1.05);
}

@media(max-width:900px){
  .komplekt__content-box{
    flex-direction:column;
    text-align:center;
  }

  .komplekt__content-images{
    justify-content:center;
    flex-wrap:wrap;
  }
}
</style>