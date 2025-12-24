<template>
  <div class="page">
    <!-- ===== Title ===== -->
    <h1 class="hero-title">โรงเรียนเทศบาลวัดสระทอง</h1>

    <!-- ===== Banner / Slider ===== -->
    <section class="banner">
      <div
        class="banner-slide"
        v-for="(img, index) in images"
        :key="index"
        :class="{ active: index === currentSlide }"
        :style="{ backgroundImage: `url(${img})` }"
      ></div>
    </section>


    <!-- ===== Content ===== -->
    <section class="hero">
      <div class="content">
        <!-- Left -->
        <div class="box left">
          <h2>โรงเรียนเทศบาลวัดสระทอง</h2>
          <p>
            โรงเรียนของเราให้ความสำคัญกับการเรียนรู้ที่ทันสมัย
            ส่งเสริมทั้งความรู้ ทักษะ และคุณธรรม
            เพื่อพัฒนาผู้เรียนให้คิดเป็น ทำเป็น และปรับตัวได้ในโลกยุคดิจิทัล
            ผ่านการเรียนการสอนและกิจกรรมที่สร้างสรรค์
          </p>
        </div>

        <!-- Right -->
        <div class="box right">
          <div class="x-logo">Facebook</div>
          <p>ตามข่าวสารได้ที่ Facebook fanpages หลักของโรงเรียน</p>
          <button class="x-btn"> <a href="https://www.facebook.com/profile.php?id=61555628189455&ref=embed_page#">@Facebook</a></button>
        </div>
      </div>
    </section>

  </div>
</template>

<script>
export default {
  data() {
    return {
      currentSlide: 0,
      images: [
        "/images/slide1.jpg",
        "/images/slide2.jpg",
        "/images/slide3.jpg"
      ]
    }
  },
  mounted() {
    setInterval(() => {
      this.currentSlide =
        (this.currentSlide + 1) % this.images.length
    }, 4000)
  }
}
</script>

<style scoped>
/* ===== พื้นหลังทั้งหน้า (เอาดำออก) ===== */
.page {
  background: #f4f6f8; /* เทาอ่อน สุภาพ */
  min-height: 100vh;
  font-family: "Sarabun", "Prompt", sans-serif;
}

/* ===== Banner ===== */
.banner {
  position: relative;
  height: 700px;
  overflow: hidden;
}

.banner-slide {
  position: absolute;
  inset: 0;
  background-size: cover;
  background-position: center;
  opacity: 0;
  transition: opacity 1s ease;
}

.banner-slide.active {
  opacity: 1;
}

/* ===== Title ===== */
.hero-title {
  text-align: center;
  background: #fafafa; /* น้ำเงินโรงเรียน */
  color: rgb(126, 19, 126);
  font-size: 2.8rem;
  padding: 0.4rem 0rem;
  margin: 0;
  letter-spacing: 2px;
}

/* ===== Content Section ===== */
.hero {
  background: #f9fafb;
  padding: 3rem 1rem;
}

.content {
  display: flex;
  justify-content: center;
  max-width: 1100px;
  margin: 0 auto;
}

/* ===== Boxes ===== */
.box {
  padding: 2.5rem;
  min-height: 260px;
}

/* Left */
.left {
  background: #ffffff;
  color: #111827;
  width: 55%;
  border-radius: 12px 0 0 12px;
}

.left h2 {
  margin-bottom: 1rem;
}

.left p {
  line-height: 1.8;
}

/* Right */
.right {
  background: #822885;
  color: white;
  width: 45%;
  text-align: center;
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 1rem;
  border-radius: 0 12px 12px 0;
}

.x-logo {
  font-size: 3rem;
  font-weight: bold;
}

.x-btn {
  background: #ffffff;
  color: white;
  border: none;
  padding: 0.8rem 1.6rem;
  cursor: pointer;
  border-radius: 6px;
}

.x-btn:hover {
  opacity: 0.85;
}

/* ===== Responsive ===== */
@media (max-width: 768px) {
  .content {
    flex-direction: column;
  }

  .left,
  .right {
    width: 100%;
    border-radius: 12px;
    margin-bottom: 1rem;
  }
}
</style>
