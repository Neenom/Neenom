# Chapter 14 – Deploy VacQ บน AWS Elastic Beanstalk (คู่มือทีละขั้น)

> ภาพ capture ทุกภาพต้อง **เห็น URL ของ browser** และ **เห็นวันที่/เวลา** (นาฬิกาที่ taskbar/menu bar ของเครื่อง)
> และ domain ในภาพข้อ 2 กับข้อ 3 ต้องเป็น domain เดียวกัน

## 0. เตรียมโค้ด (ทำบนเครื่องตัวเอง)

```bash
git clone <repo นี้> VacQ
cd VacQ
git checkout ccr-07de078d-4mupyv
npm install
cp config/config.env.example config/config.env
```

แก้ `config/config.env` ให้ชี้ไปที่ **MongoDB Atlas** ของตัวเอง (ห้ามใช้ `127.0.0.1` เพราะบน AWS ไม่มี MongoDB):

```
NODE_ENV=production
PORT=5050
MONGO_URI=mongodb+srv://<user>:<password>@<cluster>.mongodb.net/vacq?retryWrites=true&w=majority
JWT_SECRET=<ตั้งเอง>
JWT_EXPIRE=30d
JWT_COOKIE_EXPIRE=30
```

- `PORT=5050` ปล่อยไว้ได้ บน Elastic Beanstalk ระบบจะส่ง `PORT=8080` มาเองและมีผลเหนือกว่าค่าในไฟล์ (โค้ดใช้ `process.env.PORT`)
- ทดสอบบนเครื่องก่อน: `npm start` แล้วเปิด `http://localhost:5050/api/v1/hospitals` ต้องได้ `"success": true`
- MongoDB Atlas → **Network Access** → Add IP Address → `0.0.0.0/0` (slide 47 ถ้าไม่ทำจะได้ `{"success":false}`)

## 1. สร้างไฟล์ zip (slide 31–33)

`config/config.env` อยู่ใน `.gitignore` (ไม่ขึ้น GitHub) แต่ **ต้องอยู่ใน zip** การ zip เองแบบด้านล่างจะรวมไฟล์นี้เข้าไปแล้ว

macOS / Linux (รันใน folder VacQ):

```bash
npm run zip        # = zip -r ../app.zip . -x "node_modules/*" ".git/*" "report/*"
```

Windows: เข้า folder VacQ → เลือกทุกไฟล์ **ยกเว้น** `node_modules`, `.git`, `report` → คลิกขวา → Send to → Compressed (zipped) folder

ตรวจ: เปิด zip แล้ว `server.js` และ `package.json` ต้องอยู่ **ชั้นแรก** (slide 33)

## 2. เข้า AWS Console → ภาพข้อ 1 (3 คะแนน)

1. เปิด AWS Academy (Canvas) → Modules → Launch AWS Academy Learner Lab
2. กด **Start Lab** รอวงกลมเป็น **สีเขียว**
3. คลิกคำว่า **AWS** (จุดเขียว) → เปิด AWS Console Home
4. 📸 **Capture #1**: หน้า Console Home ให้เห็น URL bar + นาฬิกาเครื่อง (เหมือน slide 23/28)

## 3. สร้าง Environment (slide 34–42)

1. ค้นหา **Elastic Beanstalk** → เมนู ☰ → Environments → **Create environment**
2. Web server environment, Application name เช่น `VacQ`
3. Domain: ตั้งชื่อที่ไม่ซ้ำ เช่น `vacq-6730371621` → **Check availability**
4. Platform: **Node.js 22** (หรือ 24) running on 64bit Amazon Linux 2023
5. Application code: **Upload your code**, Version label `1.0.0`, Choose file → `app.zip`
6. Presets: **Single instance (free tier eligible)** → Next
7. Service access: Service role `LabRole`, EC2 instance profile `LabInstanceProfile`, key pair `vockey` → **Skip to review** → **Create**

## 4. Environment launched → ภาพข้อ 2 (3 คะแนน)

รอประมาณ 3–10 นาที จนขึ้น "Environment successfully launched" และ **Health = Ok**

📸 **Capture #2**: หน้า Environment overview ให้เห็น Health = Ok, Domain, URL bar และนาฬิกา (เหมือน slide 45)

## 5. เรียก Get All Hospitals → ภาพข้อ 3 (4 คะแนน)

คลิก Domain แล้วต่อท้ายด้วย `/api/v1/hospitals` เช่น

```
http://vacq-6730371621.us-east-1.elasticbeanstalk.com/api/v1/hospitals
```

(ต้องเป็น `http://` ถ้า Chrome เตือนว่าไม่ปลอดภัยให้กดเข้าต่อ)

📸 **Capture #3**: หน้า JSON `{"success":true,"count":...}` ให้เห็น URL เต็ม (domain เดียวกับภาพข้อ 2) และนาฬิกา (เหมือน slide 46)

## ถ้า Health = Degraded / 502 (slide 48–51)

| อาการใน log (`web.stdout.log`) | แก้ |
|---|---|
| `Cannot find module 'xxx'` | `npm install xxx` แล้ว zip ใหม่ (package ต้องอยู่ใน `dependencies`) |
| `MongooseServerSelectionError` / `{"success":false}` | Atlas Network Access ใส่ `0.0.0.0/0` และเช็ค `MONGO_URI` ใน `config/config.env` |
| `Procfile` / ไม่เจอ `server.js` | zip ซ้อน folder ต้อง zip จาก **ข้างใน** folder VacQ |
| `ValidationError ... X-Forwarded-For` | แก้แล้วในโค้ดนี้ (`app.set('trust proxy', 1)`) |

แก้เสร็จแล้วให้กด **Upload and deploy** โดยใช้ version label ใหม่ (เช่น `1.0.1`)

> ทำเสร็จแล้วกด **End Lab** เพื่อไม่ให้เสีย credit
