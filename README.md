# Britax Voice – ไฟล์ปล่อยแอป

ไฟล์ติดตั้งของแอป CarSeat Voice (สั่งคาร์ซีต Britax รุ่นจีนด้วยเสียงไทย บนกล่อง Android ในรถ)
โปรเจกต์ส่วนตัว ไม่เกี่ยวข้องกับ Britax

- `apk/` คือไฟล์อัปเดต (ไม่มีโมเดลฟังไทยในตัว ต้องลงตัวเต็ม `-full.apk` จากเจ้าของก่อนครั้งแรก)
- ครั้งต่อไป: ในแอป ไปที่ ตั้งค่า > อัปเดต
- `latest.json` คือไฟล์ที่แอปใช้เช็กเวอร์ชันล่าสุด

ใช้ตอนจอดรถเท่านั้น และห้ามหมุนเบาะไปด้านข้างขณะรถวิ่ง

## Third-party

- [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) (Apache-2.0) และโมเดลภาษาไทย zipformer จากโครงการเดียวกัน
- [ONNX Runtime](https://github.com/microsoft/onnxruntime) (MIT)
