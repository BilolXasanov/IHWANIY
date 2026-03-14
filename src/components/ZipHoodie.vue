<script lang="ts">
import { defineComponent } from "vue";

export default defineComponent({
  name: "ZipHoodie"
});
</script>

<template>
  <section class="zip">
    <div class="zip__content container">

      <h1 class="zip__content-title">Zip Hoodie</h1>

      <div class="zip__content-box">

        <!-- IMAGES -->
        <div class="zip__content-images">
          <img src="@/assets/images/37.jpg" alt="Zip Hoodie" class="zip__content-img">
        </div>

        <!-- INFO -->
        <div class="zip__content-info">

          <p class="zip__content-text">
            🇺🇿 <b>Sohibqiron Amir Temur jang bayrog’i</b>
          </p>

          <p class="zip__content-text">
            🎨 <b>Rang:</b><br>
            Qora ✅
          </p>

          <p class="zip__content-text">
            📏 <b>Razmer:</b><br>
            S, M, L, XL, 2XL
          </p>

          <p class="zip__content-text">
            💸 <b>Narx:</b><br>
            369.000 ✅
          </p>

          <p class="zip__content-text">
            Murojat uchun:<br>
            <b>@Khusainov_2908 👨‍💻</b>
          </p>

          <a href="https://t.me/ihwaniy_shop" target="_blank" class="zip__btn">
            Buyurtma berish
          </a>

        </div>

      </div>

    </div>
  </section>
</template>

<style scoped>
.zip{
  background: linear-gradient(135deg,#1e1e1e,#2a2a2a);
  padding:60px 20px;
  color:white;
}

.zip__content{
  max-width:1200px;
  margin:auto;
}

.zip__content-title{
  text-align:center;
  font-size:42px;
  margin-bottom:40px;
}

.zip__content-box{
  display:flex;
  gap:40px;
  flex-wrap:wrap;
  align-items:flex-start;
}

.zip__content-images{
  display:flex;
  gap:20px;
}

.zip__content-img{
  width:260px;
  border-radius:18px;
  object-fit:cover;
  box-shadow:0 10px 30px rgba(0,0,0,0.4);
  transition:0.3s;
 @media screen(600px) {
   .zip__content-img {
     display: none;
   }
 }
}

.zip__content-img:hover{
  transform:scale(1.05);
}

.zip__content-info{
  max-width:420px;
  background:rgba(255,255,255,0.05);
  padding:25px;
  border-radius:18px;
}

.zip__content-text{
  margin-bottom:15px;
  line-height:1.6;
}

.zip__btn{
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

.zip__btn:hover{
  background:#ff2e2e;
  transform:scale(1.05);
}

@media(max-width:900px){
  .zip__content-box{
    flex-direction:column;
    text-align:center;
  }

  .zip__content-images{
    justify-content:center;
  }
}
</style>