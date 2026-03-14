<script lang="ts">
import { defineComponent } from "vue";

export default defineComponent({
  name: "ClothesHeader"
});
</script>

<template>
  <section class="clothes">
    <div class="clothes__content container">

      <h1 class="clothes__content-title">IHWANIY.uz Kiyimlar</h1>

      <div class="clothes__content-box">

        <!-- IMAGES -->
        <div class="clothes__content-images">
          <img src="@/assets/images/16.jpg" alt="kiyim" class="clothes__content-img">
          <img src="@/assets/images/17.jpg" alt="kiyim" class="clothes__content-img">
        </div>

        <!-- INFO -->
        <div class="clothes__content-info">

          <p class="clothes__content-text">
            📏 <b>Razmer:</b><br>
            S, M, L, XL, 2XL, 3XL
          </p>

          <p class="clothes__content-text">
            🎨 <b>Ranglar:</b><br>
            Oq ⚪️<br>
            Qora ⚫️
          </p>

          <p class="clothes__content-text">
            💸 <b>Narxlar:</b><br><br>

            👕 Futbolka<br>
            189.000 ❌<br>
            149.000 ✅<br><br>

            👕 Oversize<br>
            219.000 ❌<br>
            169.000 ✅<br><br>

            🧥 Switshot<br>
            269.000 ❌<br>
            239.000 ✅<br><br>

            🧥 Xudi<br>
            320.000 ❌<br>
            259.000 ✅
          </p>

          <p class="clothes__content-text">
            Zakaz berish uchun adminga murojaat qiling 😉<br>
            <b>@Khusainov_2908 🧑🏻‍💻</b>
          </p>

          <a href="https://t.me/ihwaniy_shop" target="_blank" class="clothes__btn">
            Buyurtma berish
          </a>

        </div>

      </div>

    </div>
  </section>
</template>

<style scoped>
.clothes{
  background: linear-gradient(135deg,#1f1f1f,#2c2c2c);
  padding:60px 20px;
  color:white;
}

.clothes__content{
  max-width:1200px;
  margin:auto;
}

.clothes__content-title{
  text-align:center;
  font-size:clamp(28px,4vw,42px);
  margin-bottom:40px;
}

.clothes__content-box{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:40px;
  align-items:start;
}

.clothes__content-images{
  display:flex;
  gap:20px;
  flex-wrap:wrap;
}

.clothes__content-img{
  width:100%;
  max-width:260px;
  border-radius:18px;
  object-fit:cover;
  box-shadow:0 10px 30px rgba(0,0,0,0.4);
  transition:0.3s;
}

.clothes__content-img:hover{
  transform:scale(1.05);
}

.clothes__content-info{
  width:100%;
  max-width:420px;
  background:rgba(255,255,255,0.05);
  padding:25px;
  border-radius:18px;
}

.clothes__content-text{
  margin-bottom:15px;
  line-height:1.6;
  font-size:15px;
}

.clothes__btn{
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

.clothes__btn:hover{
  background:#ff2e2e;
  transform:scale(1.05);
}

/* TABLET */

@media(max-width:900px){

  .clothes__content-box{
    grid-template-columns:1fr;
    text-align:center;
  }

  .clothes__content-images{
    justify-content:center;
  }

}

/* PHONE */

@media(max-width:500px){

  .clothes__content-img{
    max-width:100%;
  }

  .clothes__btn{
    width:100%;
  }

}
</style>