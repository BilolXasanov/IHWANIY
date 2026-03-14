<script lang="ts">
import { defineComponent } from "vue";

export default defineComponent({
  name: "XudiProduct"
});
</script>

<template>
  <section class="xudi">
    <div class="xudi__content container">

      <h1 class="xudi__content-title">Xudi</h1>

      <div class="xudi__content-box">

        <!-- IMAGES -->
        <div class="xudi__content-images">
          <img src="@/assets/images/24.jpg" alt="Xudi" class="xudi__content-img">
          <img src="@/assets/images/25.jpg" alt="Xudi" class="xudi__content-img">
        </div>

        <!-- INFO -->
        <div class="xudi__content-info">

          <p class="xudi__content-text">
            📏 <b>Razmer:</b><br>
            M, L, XL, 2XL, 3XL
          </p>

          <p class="xudi__content-text">
            🎨 <b>Ranglar:</b><br>
            Oq ⚪️ <br>
            Qora ⚫️
          </p>

          <p class="xudi__content-text">
            💸 <b>Narxlar:</b><br>
            340.000 ❌ <br>
            269.000 ✅
          </p>

          <p class="xudi__content-text">
            Zakaz berish uchun adminga murojat qiling 😉<br>
            <b>@Khusainov_2908 🌟</b>
          </p>

          <a href="https://t.me/khusainov_2908" target="_blank" class="xudi__btn">
            Buyurtma berish
          </a>

        </div>

      </div>

    </div>
  </section>
</template>

<style scoped>
.xudi{
  background: linear-gradient(135deg,#1e1e1e,#2a2a2a);
  padding:60px 20px;
  color:white;
}

.xudi__content{
  max-width:1200px;
  margin:auto;
}

.xudi__content-title{
  text-align:center;
  font-size:40px;
  margin-bottom:40px;
}

.xudi__content-box{
  display:flex;
  gap:40px;
  flex-wrap:wrap;
  align-items:flex-start;
}

.xudi__content-images{
  display:flex;
  gap:20px;
}

.xudi__content-img{
  width:260px;
  border-radius:16px;
  object-fit:cover;
  box-shadow:0 10px 30px rgba(0,0,0,0.4);
  transition:0.3s;
}

.xudi__content-img:hover{
  transform:scale(1.05);
}

.xudi__content-info{
  max-width:420px;
  background:rgba(255,255,255,0.05);
  padding:25px;
  border-radius:16px;
}

.xudi__content-text{
  margin-bottom:15px;
  line-height:1.6;
}

.xudi__btn{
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

.xudi__btn:hover{
  background:#ff2e2e;
  transform:scale(1.05);
}

@media(max-width:900px){
  .xudi__content-box{
    flex-direction:column;
    text-align:center;
  }

  .xudi__content-images{
    justify-content:center;
  }
}
</style>