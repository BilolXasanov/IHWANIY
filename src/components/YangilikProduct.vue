<script lang="ts">
import { defineComponent } from "vue";

export default defineComponent({
  name: "YangilikProduct"
});
</script>

<template>
  <section class="yangilik">
    <div class="yangilik__content container">

      <h1 class="yangilik__content-title">Yangilik 😍</h1>

      <div class="yangilik__content-box">

        <!-- MEDIA -->
        <div class="yangilik__content-media">

          <video
              class="yangilik__content-video"
              controls
              autoplay
              muted
              loop
          >
            <source src="@/assets/images/IMG_1846.MP4" type="video/mp4">
          </video>

          <img src="@/assets/images/29.jpg" class="yangilik__content-img" alt="product">

        </div>

        <!-- INFO -->
        <div class="yangilik__content-info">

          <p class="yangilik__content-text">
            💸 <b>Narxi:</b><br>
            350.000 ❌<br>
            269.000 ✅
          </p>

          <p class="yangilik__content-text">
            📏 <b>Razmerlar:</b><br>
            M, L, XL, 2XL
          </p>

          <p class="yangilik__content-text">
            🎨 <b>Ranglar:</b><br>
            Oq ⚪️<br>
            Qora ⚫️<br>
            Buyurtmaga qarab boshqa ranglarga ham qilib beramiz ✅
          </p>

          <p class="yangilik__content-text">
            Buyurtma berish uchun:<br>
            <b>@Khusainov_2908</b> ga murojaat qiling ✅
          </p>

          <a
              href="https://t.me/khusainov_2908"
              target="_blank"
              class="yangilik__btn"
          >
            Buyurtma berish
          </a>

        </div>

      </div>

    </div>
  </section>
</template>

<style scoped>
.yangilik{
  background: linear-gradient(135deg,#1c1c1c,#2b2b2b);
  padding:60px 20px;
  color:white;
}

.yangilik__content{
  max-width:1200px;
  margin:auto;
}

.yangilik__content-title{
  text-align:center;
  font-size:40px;
  margin-bottom:40px;
}

.yangilik__content-box{
  display:flex;
  gap:40px;
  flex-wrap:wrap;
  align-items:flex-start;
}

.yangilik__content-media{
  display:flex;
  flex-direction:column;
  gap:20px;
}

.yangilik__content-video{
  width:320px;
  border-radius:16px;
  box-shadow:0 10px 30px rgba(0,0,0,0.5);
}

.yangilik__content-img{
  width:320px;
  border-radius:16px;
  object-fit:cover;
  box-shadow:0 10px 30px rgba(0,0,0,0.5);
  transition:0.3s;
}

.yangilik__content-img:hover{
  transform:scale(1.05);
}

.yangilik__content-info{
  max-width:420px;
  background:rgba(255,255,255,0.05);
  padding:25px;
  border-radius:16px;
}

.yangilik__content-text{
  margin-bottom:16px;
  line-height:1.6;
}

.yangilik__btn{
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

.yangilik__btn:hover{
  background:#ff2e2e;
  transform:scale(1.05);
}

@media(max-width:900px){
  .yangilik__content-box{
    flex-direction:column;
    text-align:center;
  }

  .yangilik__content-media{
    align-items:center;
  }
}
</style>