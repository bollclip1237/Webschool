<template>
  <div class="page">
    <!-- ===== Title ===== -->
    <h1 class="hero-title">Watsratong municipal school</h1>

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

  <!-- ===== Footer ===== -->
<footer class="school-footer">
  <div class="footer-columns">
    <!-- Column 1 -->

    <div class="footer-col school-info">
  <img src="/Images/school.png" class="School-Logo" />
  <div class="school-name">
    <h3>โรงเรียนเทศบาลวัดสระทอง</h3>
    <p>สถานศึกษาภายใต้การดูแลของเทศบาลเมืองร้อยเอ็ด</p>
  </div>
</div>

    <!-- Column 2 -->
    <div class="footer-col">
      <h3>สื่อการเรียนรู้</h3>
      <ul class="footer-list">
        <li><a href="https://www.ipst.ac.th/" target="_blank">สสวท.</a></li>
        <li><a href="https://www.trueplookpanya.com/">ทรูปลูกปัญญา</a></li>
      </ul>
    </div>

    <!-- Column 3 -->
    <div class="footer-col">
      <h3>ลิ้งค์ภายในที่เกี่ยวข้อง</h3>
      <ul class="footer-list">
        <li><a href="https://roietmunicipal.go.th/roiet/">เทศบาลเมืองร้อยเอ็ด</a></li>
        <li><a href="https://www.dopa.go.th/main/web_index">กรมการปกครอง กระทรวงมหาดไทย</a></li>
        <li><a href="https://www.moe.go.th/">กระทรวงศึกษาธิการ</a></li>
        <li><a href="https://www.niets.or.th/th/">สทศ.</a></li>
        <li><a href="https://www.onesqa.or.th/th/index.php">สมศ.</a></li>
        <li><a href="https://www.ksp.or.th/">คุรุสภา</a></li>
      </ul>
    </div>
  </div>

  <div class="footer-bottom">
    © 2025 โรงเรียนเทศบาลวัดสระทอง
  </div>
</footer>

</template>

<script>
export default {
  data() {
    return {
      currentSlide: 0,
      images: [
        "/Images/slide1.jpg",
        "/Images/slide2.jpg",
        "/Images/slide3.jpg"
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

/* ===== Footer ===== */

.School-Logo {
  display: block;
  margin: 0 auto 1rem;
  height: 80px;
  width: auto;
}

.footer-col:first-child {
  text-align: center;
}


.school-footer {
  background: #1f2937;
  color: #f3f4f6;
  padding: 3rem 1rem 1rem;
  font-size: 0.95rem;
}

.school-info {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.School-Logo {
  height: 90px;
  width: auto;
  margin-bottom: 1rem;
}

.school-name h3 {
  font-size: 1.4rem;
  margin-bottom: 0.5rem;
  color: #facc15;
}

.school-name p {
  font-size: 0.95rem;
  color: #f3f4f6;
}


.footer-columns {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  max-width: 1100px;
  margin: 0 auto;
  gap: 2rem;
}

.footer-col {
  flex: 1;
  min-width: 250px;
}

.footer-col h3 {
  font-size: 1.2rem;
  margin-bottom: 1rem;
  color: #facc15;
}

.footer-col p {
  margin-bottom: 0.5rem;
  line-height: 1.6;
}

.footer-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.footer-list li {
  margin-bottom: 0.5rem;
}

.footer-list a,
.footer-link {
  color: #93c5fd;
  text-decoration: none;
}

.footer-list a:hover,
.footer-link:hover {
  text-decoration: underline;
}

.footer-bottom {
  text-align: center;
  margin-top: 2rem;
  font-size: 0.85rem;
  color: #9ca3af;
}

</style>
