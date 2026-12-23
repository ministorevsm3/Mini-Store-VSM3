# Mini Store · ระบบเบิก-คืนอุปกรณ์ 5ส (VSM3 · VSM4)

- หน้าเบิกของ: `index.html` · หน้าแอดมิน: `admin.html`
- หลังบ้าน: Cloudflare Worker `ministore-vsm3-api` (https://ministore-vsm3-api.ministorevsm3.workers.dev/) + ฐานข้อมูล D1 + Workers KV (เก็บรูป)
- ชื่อฐานข้อมูล D1 / KV ใน Cloudflare ยังลงท้าย `-test` จากช่วงพัฒนา แต่**เป็นข้อมูลของระบบจริง** ห้ามลบ
- `test-cf/` และ `test/` เป็นหน้าเด้งไปลิงก์หลัก (ฉลาก QR รุ่นแรกชี้มาที่ `test-cf/`)
- **ห้ามลบโฟลเดอร์ `test/images/`** — รูปพาร์ตส่วนใหญ่ (จาก Excel) อยู่ในนั้น รูปที่ถ่ายใหม่อยู่ใน Workers KV
