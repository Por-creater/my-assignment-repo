# บทที่ 4: การออกแบบซอฟต์แวร์เครือข่าย (Network Software Design)

**ชื่อ-นามสกุล:** นัฐวุฒิ สุนทโรวิทย์
**รหัสนักศึกษา:** 6714951007
**สาขา:** วิศวกรรมคอมพิวเตอร์ คณะวิศวกรรมศาสตร์และเทคโนโลยีอุตสาหกรรม

โครงงานนี้ประกอบด้วยแบบฝึกหัด 2 ข้อ ที่สาธิตการออกแบบซอฟต์แวร์เครือข่ายด้วย Docker ได้แก่
ระบบ Load Balancer และระบบตรวจสอบสถานะเซิร์ฟเวอร์ในเครือข่าย

---

## แบบฝึกหัดที่ 1: ระบบเครือข่ายที่ใช้ Load Balancer

โฟลเดอร์: [`exercise1-load-balance/`](./exercise1-load-balance)

### โครงสร้างระบบ
- **Load Balancer (HAProxy):** กระจายคำขอ (requests) ไปยัง Backend Servers ด้วยอัลกอริทึม Round Robin
- **Backend Server 1 (Flask):** ตอบกลับด้วยข้อความ `I'm Docker Server 1`
- **Backend Server 2 (Flask):** ตอบกลับด้วยข้อความ `I'm Docker Server 2`

### วิธีรัน
```bash
cd exercise1-load-balance
docker compose up --build -d
```
เปิดเบราว์เซอร์ไปที่ `http://localhost:8080` หรือทดสอบด้วย:
```bash
curl -UseBasicParsing http://localhost:8080
```

### ผลลัพธ์
ยิง request ซ้ำหลายครั้งไปที่ `http://localhost:8080` จะเห็นคำตอบสลับกันระหว่าง Server 1 และ
Server 2 ซึ่งยืนยันว่า HAProxy กระจายโหลดแบบ Round Robin ได้ถูกต้อง

![Load Balancer Result](./docs/screenshots/load-balance-result.png)

---

## แบบฝึกหัดที่ 2: ระบบตรวจสอบสถานะเซิร์ฟเวอร์ในเครือข่าย (Server Monitoring System)

โฟลเดอร์: [`exercise2-monitor/`](./exercise2-monitor)

### โครงสร้างระบบ
- **Frontend (Flask + HTML):** แสดงตารางสถานะเซิร์ฟเวอร์ (Online/Offline) ที่ `http://localhost:8080`
- **Backend (Flask):** ตรวจสอบสถานะของเซิร์ฟเวอร์เป้าหมายตามรายการใน `config/servers.json`
  โดยพยายามเชื่อมต่อ (socket connect) ไปยังแต่ละ host/port

### วิธีรัน
```bash
cd exercise2-monitor
docker compose up --build -d
```
เปิดเบราว์เซอร์ไปที่ `http://localhost:8080`

### การจำลองเซิร์ฟเวอร์ล่ม
แก้ไฟล์ `config/servers.json` เปลี่ยน host หรือ port ของเซิร์ฟเวอร์ใดๆ ให้เป็นค่าที่เชื่อมต่อไม่ได้
แล้วรัน:
```bash
docker compose restart backend
```
จากนั้น refresh หน้าเว็บ เพื่อดูสถานะที่เปลี่ยนไป

### ผลลัพธ์
| ก่อนจำลองเซิร์ฟเวอร์ล่ม | หลังจำลองเซิร์ฟเวอร์ล่ม |
|---|---|
| ![Before](./docs/screenshots/monitor-before.png) | ![After](./docs/screenshots/monitor-after.png) |

---

## การหยุดระบบ
เมื่อทดสอบเสร็จแล้ว สามารถหยุดและลบคอนเทนเนอร์ของแต่ละแบบฝึกหัดได้ด้วย:
```bash
docker compose down
```
