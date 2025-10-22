# Restaurant Review Website

## จัดทำโดย
- นางสาว วริศรา สรรพกรพิเศษ
- รหัสนักศึกษา 67543210073-2

## รายละเอียดโปรเจค
เว็บไซต์รีวิวร้านอาหารที่พัฒนาเพื่อให้ผู้ใช้สามารถ ค้นหา ดูรายละเอียด และเขียนรีวิวร้านอาหาร ได้อย่างสะดวก รวดเร็ว และใช้งานง่าย พร้อมระบบ กรองข้อมูลตามหมวดหมู่ ช่วงราคา และเรตติ้ง เพื่อช่วยให้ค้นหาร้านที่ตรงความต้องการได้อย่างมีประสิทธิภาพ

## Features
### Required Features 
-แสดงรายชื่อร้านอาหารทั้งหมดในระบบ
-สามารถค้นหาร้านอาหารด้วยชื่อร้าน
-รองรับการกรองร้านตาม หมวดหมู่ / เรตติ้ง / ช่วงราคา
-แสดงรายละเอียดของร้านอาหารแต่ละแห่งอย่างครบถ้วน
-เพิ่มรีวิวร้านอาหารใหม่ โดยมีระบบตรวจสอบความถูกต้องของข้อมูลก่อนบันทึก
-คำนวณและอัปเดต ค่าเฉลี่ยเรตติ้งอัตโนมัติ หลังมีการรีวิวใหม่
  
## API Endpoints
| Method   | Endpoint               | คำอธิบาย                               |
| -------- | ---------------------- | -------------------------------------- |
| **GET**  | `/api/restaurants`     | ดึงข้อมูลรายการร้านอาหารทั้งหมด        |
| **GET**  | `/api/restaurants/:id` | ดึงข้อมูลรายละเอียดของร้านตามรหัส (ID) |
| **POST** | `/api/reviews`         | เพิ่มรีวิวใหม่ให้กับร้านอาหาร          |
| **GET**  | `/api/stats`           | ดึงข้อมูลสถิติรวมของร้านอาหาร          |

## วิธีรัน

### Backend
```
cd backend
npm install
cp .env.example .env
npm run dev
```

### Frontend
```
cd frontend
npm install
npm run dev
```

## Screenshots
### หน้าแรก

<img width="1891" height="903" alt="Screenshot 2025-10-22 152140" src="https://github.com/user-attachments/assets/85bcf2de-437c-40f9-a4e1-a90735b58b49" />

### รายละเอียดร้าน

<img width="1900" height="913" alt="Screenshot 2025-10-22 152246" src="https://github.com/user-attachments/assets/bac029a8-1a7e-4dd0-9222-b57af082c804" />

### ฟอร์มรีวิว

<img width="977" height="908" alt="Screenshot 2025-10-22 152317" src="https://github.com/user-attachments/assets/68e0dce5-1e89-4522-857c-dc944a1d7926" />
<img width="970" height="906" alt="Screenshot 2025-10-22 152340" src="https://github.com/user-attachments/assets/d16f52ae-6975-439a-b754-0c3d85c9227d" />
<img width="1902" height="916" alt="Screenshot 2025-10-22 152429" src="https://github.com/user-attachments/assets/3c2108b3-28f8-4d44-94cc-76d11fa3a893" />
