FROM node:20-alpine
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm ci || npm install
COPY . .
# ตั้งใจไม่กำหนด NUXT_PUBLIC_API_BASE ในไฟล์นี้ แอปนี้ทำงานฝั่งเบราว์เซอร์ล้วน
# (ssr: false) การเรียก API ทุกครั้งจึงออกจากเบราว์เซอร์ของผู้ใช้ เมื่อเว้นว่างไว้
# หน้าเว็บจะหาที่อยู่ของ backend เองจาก host/IP/โดเมนที่ใช้เปิดเว็บ
# (ดู composables/useApiBase.js)
# ห้ามตั้งค่าตายตัวเป็นชื่อ service ภายในของ Docker ("backend") หรือ "localhost"
# เพราะเบราว์เซอร์ของผู้ใช้เข้าถึงชื่อเหล่านี้ไม่ได้ในทุกสภาพแวดล้อม
# กำหนดผ่าน environment ใน docker-compose (อ่านจาก .env ที่ root) เฉพาะเมื่อ
# backend ไม่ได้อยู่ที่ <host เดียวกับหน้าเว็บ>:$BACKEND_PORT
# EXPOSE เป็นเพียงข้อความบอกพอร์ตเริ่มต้น พอร์ตที่ใช้จริงกำหนดโดย ports: ใน
# docker-compose.yml และตัวแปร NITRO_PORT ซึ่งมาจาก FRONTEND_PORT ในไฟล์ .env
EXPOSE 3000
CMD ["npm","run","dev"]
