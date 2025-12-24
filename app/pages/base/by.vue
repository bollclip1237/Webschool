<template>
  <div class="by-page">
    <h1 class="page-title">ประวัติโรงเรียน</h1>

    <div class="creator-grid">
      <div v-for="person in creators" :key="person.name" class="creator-card">
        <h2 class="creator-name">{{ person.name }}</h2>

        <div class="timeline-box">
          <div v-for="(item, index) in timelineItems" :key="index" class="timeline-item">
            <span class="year">{{ item.year }}</span>
            <p class="event">{{ item.event }}</p>
          </div>
        </div>

        <p class="creator-date">จัดทำเมื่อ: 18/11/2568</p>
      </div>
    </div>
  </div>
</template>

<script setup>
const creators = [
  { name: 'ความเป็นมา' }
]

const timelineItems = [
  { year: 'พ.ศ.2480', event: 'โอนมาสังกัดโรงเรียนเทศบาล เปิดสอน ป.1 – ป.4' },
  { year: 'พ.ศ.2492', event: 'โอนกลับมาสังกัดโรงเรียนประชาบาล บุคลากรได้รับการยกฐานะเป็นข้าราชการ' },
  { year: 'พ.ศ.2500', event: 'ได้รับงบประมาณ 150,000 บาท สร้างอาคารเรียนถาวร “โรงเรียนวัดสระทอง”' },
  { year: 'พ.ศ.2506', event: 'โอนมาสังกัดโรงเรียนเทศบาล ขยายชั้นเรียนถึงประถมปลาย' },
  { year: 'พ.ศ.2515', event: 'ได้รับงบประมาณต่อเติมอาคารเรียน ครบชั้น ป.1 – ป.7' },
  { year: 'พ.ศ.2521', event: 'สร้างอาคารเรียนแบบ 216 ล รองรับหลักสูตรใหม่ เปิดสอน ป.1 – ป.6' },
  { year: 'พ.ศ.2523', event: 'สร้างอาคารคอนกรีตเสริมเหล็ก 206 ก. 16 ห้องเรียน 2 ชั้น' },
  { year: 'พ.ศ.2535', event: 'สร้างอาคารเรียน คศล. 2 ชั้น งบประมาณ 7,500,000 บาท' },
  { year: 'พ.ศ.2537', event: 'เปิดสอนชั้นมัธยมศึกษาตอนต้นเป็นปีแรก รับนักเรียน ม.3 จำนวน 44 คน' },
  { year: 'พ.ศ.2539', event: 'สร้างโรงอาหารและอาคารอเนกประสงค์ งบประมาณรวมกว่า 4,500,000 บาท' },
  { year: 'พ.ศ.2541', event: 'สร้างอาคารเรียน 3 ชั้น (อาคาร 3) งบประมาณ 12,310,000 บาท' },
  { year: 'พ.ศ.2542', event: 'ต่อเติมอาคาร 3 ชั้นล่างเพื่อใช้ประโยชน์ในการเรียนการสอน' },
  { year: 'พ.ศ.2543', event: 'สร้างโรงอาหารขนาดเล็ก งบประมาณ 459,700 บาท' },
  { year: 'พ.ศ.2544', event: 'ปรับปรุงอาคารมัธยม 37 และอาคาร 1 รวมงบประมาณกว่า 1,000,000 บาท' },
  { year: 'พ.ศ.2546', event: 'ทาสีอาคารมัธยม 37 และสร้างห้องน้ำ คศล. 1 ชั้น' },
  { year: 'พ.ศ.2547', event: 'ทำร่องระบายน้ำและปรับปรุงฟุตบาทรอบอาคารมัธยม 37' },
  { year: 'พ.ศ.2548', event: 'สร้างอาคารเรียนหลังที่ 4 กศล 4 ชั้น 12 ห้องเรียน งบประมาณ 8,000,000 บาท' },
  { year: 'พ.ศ.2550', event: 'เปิดสอนถึงระดับมัธยมศึกษาปีที่ 5 มี 44 ห้องเรียน' },
  { year: 'พ.ศ.2551', event: 'เปิดสอนถึงระดับมัธยมศึกษาปีที่ 6 มี 46 ห้องเรียน' },
  { year: 'พ.ศ.2552', event: 'เปิดสอนถึงระดับมัธยมศึกษาปีที่ 6 มี 47 ห้องเรียน' },
  { year: 'พ.ศ.2553', event: 'เปิดสอนถึงระดับมัธยมศึกษาปีที่ 6 มี 48 ห้องเรียน' },
  { year: 'พ.ศ.2554', event: 'ปรับปรุงโรงอาหารและต่อเติมอาคารเรียน 4 จำนวน 3 ห้องเรียน' },
  { year: 'พ.ศ.2555', event: 'เปิดสอนระดับ ป.1 – ม.6 มี 45 ห้องเรียน' },
  { year: 'พ.ศ.2556', event: 'สร้างห้องเบเกอรี่และปรับปรุงรั้ว ประตูรั้ว และไฟหน้าโรงเรียน' },
  { year: 'พ.ศ.2557', event: 'ปรับปรุงป้ายชื่อโรงเรียนและต่อเติมห้องนาฏศิลป์' },
  { year: 'พ.ศ.2558', event: 'ปรับปรุงห้องส้วมและต่อเติมห้องปฏิบัติการการงานอาชีพ' },
  { year: 'พ.ศ.2559', event: 'ปรับปรุงสนามโรงยิมและจัดซื้อรถกระบะ TOYOTA VIGO' },
  { year: 'พ.ศ.2560', event: 'สร้างหลังคาโดมเชื่อมอาคาร 3 และอาคาร 4' },
  { year: 'พ.ศ.2561', event: 'ปรับปรุงสนามบาสเกตบอลและสนามฟุตบอล' },
  { year: 'พ.ศ.2562', event: 'ผอ.ประวิทย์ เกษียณ และนางพิกุล พรมเกตุ ย้ายมาดำรงตำแหน่ง' },
  { year: 'พ.ศ.2563', event: 'ปรับปรุงลานอเนกประสงค์และสร้างเวทีกลางเยาวชนคนเก่ง' },
  { year: 'พ.ศ.2564', event: 'ผอ.พิกุล เกษียณ และนายโกสิทธิ์ บุญส่ง ย้ายมาดำรงตำแหน่ง' },
  { year: 'พ.ศ.2565', event: 'ปรับปรุงซ่อมแซมอาคารสถานที่และระบบไฟฟ้า' },
]
</script>

<style scoped>
.by-page {
  padding: 2rem;
  background-color: #ffffff;
  color: #111;
}

.page-title {
  font-size: 1.8rem;
  color: #80179b;
  margin-bottom: 2rem;
  text-align: center;
}

.creator-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 2rem;
}

.creator-card {
  background-color: #380d32;
  padding: 1.5rem;
  border-radius: 1rem;
  text-align: center;
  box-shadow: 0 0 10px rgba(0,0,0,0.5);
  color: #fff;
}

.creator-name {
  font-size: 1.2rem;
  font-weight: bold;
  margin-bottom: 1rem;
  color: #d430b9;
}

.timeline-box {
  border: 2px solid #ffffff;
  border-radius: 0.8rem;
  padding: 1rem;
  background-color: #47053e;
  text-align: left;
  max-height: 500px;
  overflow-y: auto; /* เลื่อนดูได้ถ้าข้อมูลยาว */
}

.timeline-item {
  margin-bottom: 1rem;
  padding-bottom: 0.5rem;
  border-bottom: 1px dashed #555;
}

.year {
  font-weight: bold;
  color: #ab2bc5;
  display: block;
}

.event {
  color: #ddd;
  margin: 0.2rem 0 0 0;
}

.creator-date {
  font-size: 0.8rem;
  color: #aaa;
  margin-top: 1rem;
}
</style>
