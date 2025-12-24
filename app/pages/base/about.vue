<script setup>
const staff = [
  {
    name: 'นายเชาวฤทธิ์ ลำพาย',
    position: 'ผู้อำนวยการ',
    photo: '/Images/slide2.jpg'
  },
  {
    name: 'นางสาวรัชญา คนธขจร',
    position: 'รองผู้อำนวยการ',
    photo: '/Images/s1.jpg'
  },
  {
    name: 'นายสุระชัย วิเศษโวหาร',
    position: 'หัวหน้าแผนก',
    photo: '/Images/s2.jpg'
  },
  {
    name: 'นายนพพล อินศร',
    position: 'ครูประจำ',
    photo: '/Images/s3.jpg'
  },

  // เพิ่มบุคลากรตามต้องการ
]
</script>

<template>
  <div class="about-page">
    <h1 class="page-title">ข้อมูลบุคลากร</h1>
    <div class="staff-grid">
      <div v-for="person in staff" :key="person.name" class="staff-card">
        <img :src="person.photo" alt="staff photo" class="staff-img" height="300"  />
      </div>
    </div>
  </div>
</template>

<style scoped>
.about-page {
  padding: 2rem;
  background-color: #fcfcfc;
  color: white;
}

.page-title {
  font-size: 1.8rem;
  color: #8a1e94;
  margin-bottom: 2rem;
  text-align: center;
}

.staff-grid {
  display: flex;
  flex-direction: column;
  gap: 2.5rem;
  max-width: 900px;
  margin: 0 auto;
}


.staff-card {
  background-color: #5c2359;
  padding: 1rem;
  border-radius: 1rem;
  text-align: center;
  box-shadow: 0 8px 20px rgba(0,0,0,0.25);
}

.staff-img {
  width: 100%;
  height: auto;        /* สำคัญ */
  object-fit: contain; /* ไม่ตัดรูป */
  border-radius: 0.75rem;
  margin-bottom: 1rem;
  background: #fff;
}


.staff-name {
  font-size: 1.2rem;
  font-weight: bold;
  margin-bottom: 0.5rem;
}

.staff-position {
  font-size: 0.95rem;
  color: #ccc;
}
</style>
