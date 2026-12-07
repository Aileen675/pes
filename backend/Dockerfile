FROM node:20-alpine
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm ci || npm install
COPY . .
# EXPOSE เป็นเพียงข้อความบอกพอร์ตเริ่มต้น ไม่ได้เปิดพอร์ตจริง พอร์ตที่ใช้จริง
# กำหนดโดย ports: ใน docker-compose.yml และตัวแปร PORT (พอร์ตที่ server.js
# เปิดรับ) ซึ่งทั้งสองค่ามาจาก BACKEND_PORT ในไฟล์ .env ที่ root ของโปรเจกต์
EXPOSE 7000
CMD ["npm","start"]
