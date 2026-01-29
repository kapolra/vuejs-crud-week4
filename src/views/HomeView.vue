<template>
  <div class="home-container">
    <div class="profile-card">
      <div class="image-wrapper">
        <img alt="Vue logo" src="../assets/66714275.jpg" class="profile-img">
      </div>
      <h1 class="profile-name">66714275 Manuswin Dabutsa</h1>
      <p class="subtitle">Software Developer Student</p>
    </div>
  </div>
</template>

<style scoped>
/* จัดหน้าให้อยู่กึ่งกลางหน้าจอ */
.home-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 80vh;
  font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
}

/* สร้างการ์ดครอบข้อมูล */
.profile-card {
  text-align: center;
  background: #ffffff;
  padding: 40px;
  border-radius: 20px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s ease;
  max-width: 400px;
}

.profile-card:hover {
  transform: translateY(-5px);
}

/* ปรับแต่งรูปภาพให้เป็นวงกลมและใส่เงา */
.image-wrapper {
  margin-bottom: 20px;
}

.profile-img {
  width: 150px;
  height: 150px;
  object-fit: cover;
  border-radius: 50%;
  border: 4px solid #f0f4f8;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
}

/* ปรับแต่งหัวข้อ */
.profile-name {
  font-size: 1.5rem;
  color: #2c3e50;
  margin: 10px 0 5px 0;
  font-weight: 700;
}

.subtitle {
  color: #7f8c8d;
  font-size: 1rem;
  margin-top: 0;
}

/* แก้ไข Tag <hi> ที่พิมพ์ผิดในโค้ดเดิมเป็น <h1> ในเทมเพลตแล้ว */
</style>