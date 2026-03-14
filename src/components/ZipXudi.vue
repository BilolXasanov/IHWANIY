<script lang="ts">
import { defineComponent } from "vue";

export default defineComponent({
  name: "ZipXudi"
});
</script>

<template>
  <section class="zipxudi">
    <div class="zipxudi__content container">

      <h1 class="zipxudi__content-title">Zip Xudi</h1>

      <div class="zipxudi__content-box">

        <!-- IMAGES -->
        <div class="zipxudi__content-images">
          <img src="@/assets/images/21.jpg" alt="Zip Xudi" class="zipxudi__content-img">
        </div>

        <!-- INFO -->
        <div class="zipxudi__content-info">

          <p class="zipxudi__content-text">
            📏 <b>Razmer:</b><br>
            S — 4 ta<br>
            M — 12 ta<br>
            L — 13 ta<br>
            XL — 7 ta<br>
            2XL — 6 ta
          </p>

          <p class="zipxudi__content-text">
            🎨 <b>Rang:</b><br>
            Qora ✅
          </p>

          <p class="zipxudi__content-text">
            💸 <b>Narx:</b><br>
            369.000 ✅
          </p>

          <p class="zipxudi__content-text">
            Murojat uchun adminga aloqaga chiqishingiz mumkun 😊<br>
            <b>@Khusainov_2908 👨‍💻</b>
          </p>

          <a href="https://t.me/ihwaniy_shop" target="_blank" class="zipxudi__btn">
            Buyurtma berish
          </a>

        </div>

      </div>

    </div>
  </section>
</template>

<style scoped>
.zipxudi{
  background: linear-gradient(135deg,#1f1f1f,#2c2c2c);
  padding:60px 20px;
  color:white;
}

.zipxudi__content{
  max-width:1200px;
  margin:auto;
}

.zipxudi__content-title{
  text-align:center;
  font-size:42px;
  margin-bottom:40px;
}

.zipxudi__content-box{
  display:flex;
  gap:40px;
  flex-wrap:wrap;
  align-items:flex-start;
}

.zipxudi__content-images{
  display:flex;
  gap:20px;
}

.zipxudi__content-img{
  width:260px;
  border-radius:18px;
  object-fit:cover;
  box-shadow:0 10px 30px rgba(0,0,0,0.4);
  transition:0.3s;
}

.zipxudi__content-img:hover{
  transform:scale(1.05);
}

.zipxudi__content-info{
  max-width:420px;
  background:rgba(255,255,255,0.05);
  padding:25px;
  border-radius:18px;
}

.zipxudi__content-text{
  margin-bottom:15px;
  line-height:1.6;
}

.zipxudi__btn{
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

.zipxudi__btn:hover{
  background:#ff2e2e;
  transform:scale(1.05);
}

@media(max-width:900px){
  .zipxudi__content-box{
    flex-direction:column;
    text-align:center;
  }

  .zipxudi__content-images{
    justify-content:center;
  }
}
</style>