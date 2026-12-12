# Slippy V.1

ระบบต้นแบบสำหรับรับรูปสลิปโอนเงินจาก LINE OA ใช้ n8n ประสานการตรวจสอบ webhook, OCR/LLM และ Google Sheets เพื่อช่วยจำแนกและจัดเก็บข้อมูลจากสลิป

> **ขอบเขตสำคัญ:** Slippy อ่านและจำแนกข้อมูลจากภาพเท่านั้น ไม่ได้ตรวจสอบกับธนาคารหรือยืนยันว่าเงินเข้าบัญชีจริง ผลจาก OCR/LLM จึงไม่ใช่หลักฐานยืนยันการชำระเงิน

## 1. Project Overview

Slippy V.1 เป็น workflow automation ที่ออกแบบให้ผู้ใช้ส่งภาพผ่าน LINE OA แล้วระบบรับภาพ ตรวจลายเซ็นของ LINE ส่งภาพไปอ่านด้วย Typhoon OCR และใช้ LLM จัดข้อมูลให้อยู่ในรูป JSON ก่อนบันทึกลง Google Sheets พร้อมแจ้งสถานะกลับผ่าน LINE

โครงการนี้แสดงการเชื่อมต่อบริการหลายส่วนด้วย n8n และการจัดการข้อมูลจากข้อความและภาพแบบเป็นลำดับ Workflow ที่เผยแพร่ใน repository ตั้งเป็น **inactive** และยังไม่ได้ยืนยันการทำงานครบวงจรใน runtime

## 2. Problem Statement

การตรวจสลิปและคัดลอกข้อมูลลงตารางด้วยมือมีขั้นตอนซ้ำ เช่น เปิดภาพ อ่านจำนวนเงิน/เวลา/ชื่อผู้โอน แล้วบันทึกข้อมูลและตอบกลับผู้ส่ง อีกทั้งภาพที่ไม่ชัดหรือไม่ใช่สลิปอาจทำให้การบันทึกผิดพลาด

Slippy จึงนำงานรับภาพ อ่านและจัดรูปข้อมูล ตรวจ event ซ้ำ และบันทึกผลมารวมเป็น workflow เดียว โดยให้โมเดลคืน `null` เมื่อข้อมูลอ่านไม่ได้และให้ผลการจำแนกที่ไม่ใช่สลิปแยกออกจากเส้นทางบันทึก อย่างไรก็ตาม workflow ปัจจุบันยังไม่มีคิวตรวจมือสำหรับข้อมูลไม่ชัด

## 3. Key Features

- รับ LINE webhook แบบ POST พร้อม raw request body
- ตรวจ `X-Line-Signature` ด้วย HMAC-SHA256 และเปรียบเทียบค่าแบบ constant-time ก่อนยอมรับ event
- คัด event รูปภาพ ดาวน์โหลดเนื้อหาภาพจาก LINE และกำหนดชื่อไฟล์ตาม MIME type JPEG/PNG ที่พบ
- ส่งภาพให้ Typhoon OCR แล้วส่งข้อความ OCR ให้ LLM จำแนกและจัดข้อมูลการโอนเป็น JSON
- ขอให้ LLM คืน `null` สำหรับข้อมูลที่ขาดหรือไม่ชัด และไม่สร้างข้อมูลขึ้นเอง
- รองรับการประมวลผลชุดภาพด้วย `image_set_id`, `image_index` และ `image_total`
- ตรวจ `message_id` กับแท็บ `Transactions` ก่อนบันทึกรายการ
- บันทึกรายการลง `Transactions` ผ่าน Google Sheets REST API และบันทึกผล `SAVED`/`INVALID` ลง `ProcessingLog`
- ใช้ JavaScript `Map` และ `Set` รวมสถานะภาพในชุดและคำนวณจำนวนที่บันทึก/ไม่ผ่าน
- ส่งข้อความรับภาพ แจ้งกรณีไม่ใช่สลิป และสรุปผลการบันทึกผ่าน LINE ตามเส้นทางใน workflow

## 4. Tech Stack

| เทคโนโลยี | หน้าที่ |
|---|---|
| LINE Messaging API | รับ event, ดาวน์โหลดภาพ และส่งข้อความตอบกลับหรือ push message |
| n8n | ประสานลำดับงาน webhook, HTTP requests, เงื่อนไข, loop, Code nodes และการเชื่อมต่อ Google Sheets |
| Docker Compose | รัน n8n เป็น service พร้อม persistent volume สำหรับข้อมูล n8n |
| Node.js / JavaScript | ตรวจ HMAC, แปลง event, parse JSON และติดตามกลุ่มภาพด้วย `Map`/`Set` |
| Typhoon OCR API | แปลงภาพเป็นข้อความ OCR |
| Typhoon Chat Completions API | จำแนกข้อความ OCR และดึงฟิลด์การโอนตาม prompt |
| Google Sheets API v4 | เพิ่มแถวใน `Transactions` ผ่าน REST API |
| Google Sheets OAuth 2.0 | ยืนยันตัวตนของการเชื่อมต่อ Google Sheets ที่ต้องกำหนดใน n8n |

## 5. System Architecture

```mermaid
flowchart LR
    U[ผู้ใช้ LINE OA] -->|ส่งภาพ| L[LINE Messaging API]
    L -->|Webhook: raw body + signature| N[n8n บน Docker]
    N -->|ตรวจ HMAC-SHA256| V{ลายเซ็นถูกต้อง?}
    V -->|ไม่ถูกต้อง| R[ปฏิเสธ request]
    V -->|ถูกต้อง| E[แยก event และกลุ่มภาพ]
    E -->|ดาวน์โหลดภาพ| L
    E --> O[Typhoon OCR]
    O --> T[Typhoon LLM: Structured JSON]
    T --> D{เป็นสลิป?}
    D -->|ใช่| G[ตรวจ message_id และบันทึก]
    G --> S[(Google Sheets: Transactions)]
    G --> P[(Google Sheets: ProcessingLog)]
    D -->|ไม่ใช่| P
    G -->|สรุปสถานะชุดภาพ| N
    N -->|ข้อความแจ้งผล| L
    L --> U
```

## 6. Workflow

1. LINE ส่ง event แบบ POST มายัง webhook `/line-events` โดย workflow เปิด `rawBody` ไว้
2. Code node คำนวณ HMAC-SHA256 จาก raw body ด้วย `LINE_CHANNEL_SECRET` และเทียบกับ `X-Line-Signature` หากไม่ตรงจะตอบปฏิเสธ หากตรงจะตอบรับ webhook แล้วจึงประมวลผล event ต่อ
3. Workflow แยกข้อมูล event เช่น `messageId`, `replyToken`, `userId` และข้อมูลชุดภาพ หากไม่มี event รูปภาพจะส่งข้อความต้อนรับ
4. เมื่อมีภาพ ระบบส่งข้อความรับทราบจำนวนภาพ แล้ววนประมวลผลแต่ละภาพ โดยตรวจ `message_id` ใน `Transactions` ก่อนดาวน์โหลดเพื่อข้ามรายการที่พบแล้ว
5. ระบบดาวน์โหลดภาพจาก LINE ส่ง binary ให้ Typhoon OCR จากนั้นส่งข้อความ OCR ไปยัง Typhoon Chat Completions พร้อม prompt สำหรับจำแนกสลิปและดึงฟิลด์
6. Code node ใช้ `JSON.parse` แปลงคำตอบ และเติมเวลา, message ID และ metadata ของชุดภาพ คำตอบที่ `is_slip` เป็นจริงจะถูกเพิ่มเป็นแถวใน `Transactions` ผ่าน Google Sheets REST API; กรณีไม่ใช่สลิปจะถูกบันทึกเป็น `INVALID` ใน `ProcessingLog` และส่งข้อความขอภาพใหม่
7. กรณีบันทึกสำเร็จจะเพิ่ม log เป็น `SAVED` เมื่อประมวลผลชุดภาพแล้ว workflow อ่าน log ของ `image_set_id` และใช้ `Map`/`Set` รวมจำนวนภาพที่ประมวลผลและบันทึก ก่อนส่งข้อความสรุป

การคืนค่าเป็น JSON ใน workflow ปัจจุบันใช้ prompt ระบุฟิลด์และ `JSON.parse`; ยังไม่มี JSON Schema validator หรือกฎตรวจ confidence ที่แยกเป็นขั้นตอน

## 7. Project Structure

```text
.
├── docker-compose.yml       # n8n service, environment และ persistent volume
├── .env.example             # ตัวอย่างตัวแปรสำหรับตั้งค่า (ใช้ placeholder)
├── .gitignore               # กฎยกเว้น environment, n8n data, logs และไฟล์อื่น
└── Flow/
    └── slippy-v1.json       # Workflow สำหรับเผยแพร่ (inactive)
```

ไฟล์ `.env` ที่สร้างในเครื่องใช้เก็บค่าจริงและต้องไม่เผยแพร่ขึ้น repository

## 8. Installation & Setup

### สิ่งที่ต้องเตรียม

- Docker และ Docker Compose
- LINE OA ที่ตั้งค่า Messaging API และ webhook ได้
- API key สำหรับ Typhoon OCR/LLM
- Google Spreadsheet ที่มีแท็บและหัวคอลัมน์ตามหัวข้อ [Google Sheets Configuration](#10-google-sheets-configuration)
- Google Sheets OAuth 2.0 credential ที่สร้างและกำหนดให้ node ใน n8n

### ขั้นตอน

1. Clone repository แล้วสร้างไฟล์ตั้งค่าจากตัวอย่าง:

   ```bash
   cp .env.example .env
   ```

2. แทน placeholder ใน `.env` ด้วยค่าของ environment ของคุณ สร้าง `N8N_ENCRYPTION_KEY` แบบสุ่มและเก็บไฟล์นี้ไว้ในเครื่อง
3. เริ่ม n8n:

   ```bash
   docker compose up -d
   ```

4. เปิด `http://localhost:5678` สร้างบัญชี owner แล้ว import `Flow/slippy-v1.json`
5. กำหนด Google Sheets OAuth 2.0 credential ให้กับ Google Sheets nodes และ HTTP Request node ที่เรียก Google Sheets API จากนั้นตรวจ Spreadsheet ID และชื่อแท็บ
6. ตรวจค่า environment, การเชื่อมต่อ และข้อมูลทดสอบก่อนเปิดใช้งาน workflow; workflow ที่อยู่ใน repository เป็น inactive
7. สำหรับรับ webhook จาก LINE ผ่านอินเทอร์เน็ต ให้กำหนด HTTPS reverse proxy ไปยัง n8n และตั้ง `WEBHOOK_URL`, `N8N_HOST` และ `N8N_PROTOCOL` ให้ตรงกับ URL ภายนอก อย่าเปิด n8n UI สู่สาธารณะโดยตรง

ขั้นตอนนี้เป็นแนวทางตั้งต้น ไม่ใช่ผลยืนยันว่าระบบผ่าน runtime test หรือพร้อม production

## 9. Environment Variables

ค่าด้านล่างอ้างอิงจาก `.env.example` และ `docker-compose.yml` ห้ามใส่ค่าจริงลง README หรือ commit ไฟล์ `.env`

| ตัวแปร | หน้าที่ |
|---|---|
| `N8N_VERSION` | ระบุเวอร์ชัน image ของ n8n |
| `N8N_ENCRYPTION_KEY` | ใช้เข้ารหัสข้อมูล credential ที่ n8n จัดเก็บ |
| `N8N_HOST` | hostname ที่ n8n ใช้ประกาศตัวเอง |
| `N8N_PORT` | พอร์ต n8n; Compose เปิดที่ `127.0.0.1` ตามค่าที่กำหนด |
| `N8N_PROTOCOL` | protocol ที่ n8n ใช้ เช่น `http` ภายในเครื่อง หรือ `https` เมื่ออยู่หลัง proxy |
| `WEBHOOK_URL` | base URL ที่ n8n ใช้สร้าง webhook URL |
| `GENERIC_TIMEZONE` | timezone สำหรับ workflow ของ n8n |
| `TZ` | timezone ของ container |
| `N8N_CONCURRENCY_PRODUCTION_LIMIT` | จำกัดจำนวน production executions ที่ทำงานพร้อมกัน |
| `LINE_CHANNEL_SECRET` | ใช้ตรวจ LINE webhook signature |
| `LINE_CHANNEL_ACCESS_TOKEN` | ใช้เรียก LINE API เพื่อดาวน์โหลดภาพและส่งข้อความ |
| `TYPHOON_API_KEY` | ใช้ยืนยันตัวตนกับ Typhoon OCR และ Chat Completions API |
| `GOOGLE_SHEETS_SPREADSHEET_ID` | ระบุ spreadsheet เป้าหมายที่ workflow อ้างผ่าน `$env` |

Compose กำหนด `N8N_BLOCK_ENV_ACCESS_IN_NODE=false` และ `NODE_FUNCTION_ALLOW_BUILTIN=crypto` ไว้เพื่อให้ Code nodes อ่าน environment variables และใช้ Node.js `crypto`; ควรจำกัดผู้ที่แก้ไข workflow และเข้าถึง n8n

## 10. Google Sheets Configuration

สร้างแท็บชื่อ `Transactions` และ `ProcessingLog` ให้ตรงตัวพิมพ์และชื่อที่ workflow อ้าง โดยตั้งหัวคอลัมน์ตามลำดับนี้

### `Transactions`

| ลำดับ | คอลัมน์ |
|---:|---|
| 1 | `received_at` |
| 2 | `line_user_id` |
| 3 | `message_id` |
| 4 | `amount` |
| 5 | `currency` |
| 6 | `transfer_datetime` |
| 7 | `sender` |
| 8 | `receiver` |
| 9 | `bank` |
| 10 | `reference_id` |
| 11 | `confidence` |
| 12 | `status` |
| 13 | `review_note` |
| 14 | `image_ref` |
| 15 | `is_slip` |
| 16 | `image_set_id` |
| 17 | `image_index` |
| 18 | `image_total` |

Workflow ใช้ `message_id` เป็น lookup key ก่อน append เพื่อช่วยข้าม event ที่เคยบันทึกแล้ว การ append รายการใช้ Google Sheets REST API v4 และเลือก OAuth credential type `googleSheetsOAuth2Api`; credential instance ไม่ได้ฝังในไฟล์ที่เผยแพร่ จึงต้องกำหนดใหม่ใน n8n

### `ProcessingLog`

| ลำดับ | คอลัมน์ |
|---:|---|
| 1 | `logged_at` |
| 2 | `message_id` |
| 3 | `stage` |
| 4 | `result` |
| 5 | `details` |
| 6 | `line_user_id` |
| 7 | `image_set_id` |
| 8 | `image_index` |
| 9 | `image_total` |

Workflow ปัจจุบันใช้ log นี้สรุปสถานะชุดภาพ และบันทึกผล `SAVED` หรือ `INVALID` ยังไม่มี node สำหรับแท็บ `ReviewQueue` ในไฟล์นี้

## 11. Security & Data Privacy

- ตรวจ signature จาก raw request body ด้วย HMAC-SHA256 ก่อนประมวลผล event และใช้ `timingSafeEqual` เปรียบเทียบลายเซ็น
- เก็บ API keys, LINE tokens, channel secret และ Spreadsheet ID ใน environment; ตั้ง Google OAuth credential แยกใน n8n และอย่าเผยแพร่ `.env`
- ใช้ `N8N_ENCRYPTION_KEY` และ persistent Docker volume สำหรับข้อมูล n8n; `.gitignore` มีกฎ ignore `.env`, n8n data, logs และไฟล์ต้นฉบับที่ระบุไว้
- Compose bind พอร์ต n8n ไว้ที่ loopback (`127.0.0.1`) โดยค่าเริ่มต้น; ใช้ HTTPS reverse proxy สำหรับ webhook ภายนอก และไม่เปิด n8n UI ต่อสาธารณะโดยตรง
- Google Sheets เก็บ `line_user_id`, `message_id` และข้อมูลที่อ่านได้จากสลิป จึงควรจำกัดสิทธิ์เข้าถึง spreadsheet และกำหนดระยะเวลาเก็บ/ลบข้อมูลก่อนใช้งานจริง
- ไม่ควรใช้ผล OCR/LLM เพื่อยืนยันการชำระเงินโดยไม่มีการตรวจสอบจากระบบหรือหลักฐานอื่น

การตั้งค่าควบคุมอายุเก็บภาพ/ข้อมูล, การลบข้อมูลอัตโนมัติ และนโยบาย retention ยังไม่ปรากฏใน workflow ปัจจุบัน

## 12. Technical Challenges & Solutions

| ความท้าทาย | แนวทางที่ใช้ | เหตุผลและขอบเขต |
|---|---|---|
| ตรวจว่า webhook มาจาก LINE | ใช้ raw body คำนวณ HMAC-SHA256 แล้วเทียบ `X-Line-Signature` แบบ constant-time | ป้องกันการยอมรับ payload ที่ไม่ได้ลงลายเซ็นด้วย channel secret; ต้องรักษา raw body ให้ตรงกับ bytes ที่ LINE ส่ง |
| อ่านข้อมูลจากภาพที่รูปแบบหลากหลาย | แยก OCR ออกจากการจำแนก/ดึงข้อมูล โดยส่งข้อความ OCR ต่อให้ LLM คืน JSON | ทำให้ขั้นตอนอ่านตัวอักษรและขั้นตอนตีความแยกกัน และสั่งให้คืน `null` เมื่อข้อมูลไม่ชัด; ยังต้องทดสอบกับภาพจริงหลากหลายแบบ |
| ป้องกัน event ซ้ำ | lookup `message_id` ใน `Transactions` ก่อนดาวน์โหลดและบันทึก | ใช้รหัสข้อความจาก LINE เป็นตัวอ้างอิงเดิม; การ lookup แล้ว append ยังไม่ใช่ atomic transaction หากมี execution พร้อมกัน |
| ติดตามภาพที่ส่งมาเป็นชุด | ใช้ `image_set_id` จัดกลุ่ม และ `Map`/`Set` เก็บ index ที่ประมวลผล/บันทึกแล้ว | ช่วยนับสถานะไม่ซ้ำและสร้างข้อความสรุปของกลุ่ม; ผลลัพธ์ขึ้นกับ event metadata และ log ที่มีอยู่ |
| ลดการผูก workflow กับ spreadsheet เฉพาะ | อ่าน Spreadsheet ID จาก `$env.GOOGLE_SHEETS_SPREADSHEET_ID` และอ้างชื่อแท็บ | ทำให้แยกค่าตั้งค่าระหว่าง environment ได้; ต้องกำหนด OAuth credential ใน n8n เอง |
| เชื่อม service ที่ใช้การยืนยันตัวตนต่างกัน | ใช้ environment สำหรับ LINE/Typhoon และ OAuth 2.0 credential สำหรับ Google Sheets | แยก secret ออกจาก workflow export และให้ n8n จัดการ OAuth; repository ไม่มี credential สำหรับทดสอบ |

## 13. Current Limitations

- Workflow เป็น inactive และยังไม่มีหลักฐานการทดสอบ runtime แบบ end-to-end
- การ parse ใช้ `JSON.parse` แต่ยังไม่มี schema validation หรือการจัดการ response รูปแบบผิดที่ครอบคลุม
- prompt ขอ `is_slip`, จำนวนเงิน, สกุลเงิน, วันเวลา, ผู้ส่ง/ผู้รับ, ธนาคาร และ reference ID แต่ workflow ยังไม่มี confidence threshold หรือเส้นทาง manual review; คอลัมน์ `confidence`, `status`, `review_note` และ `image_ref` ถูกส่งเป็นค่าว่างเมื่อไม่มีข้อมูล
- ไม่มีแท็บหรือ node สำหรับ `ReviewQueue` ใน workflow ที่เผยแพร่
- duplicate check เป็น lookup ก่อน append ไม่ได้ป้องกัน race condition ระหว่าง executions ที่เกิดพร้อมกัน
- การอ่านชุดภาพจาก `ProcessingLog` และการสรุปสถานะยังต้องทดสอบกับกรณี event ซ้ำ ภาพไม่ครบ และผลลัพธ์หลายแบบ
- แม้ workflow เรียก LINE reply/push และ Google Sheets API แต่ยังต้องตั้ง credential และทดสอบกับบัญชีจริงใน environment ที่ควบคุมได้
- ระบบอ่านและจำแนกภาพ ไม่ได้ตรวจยอดเงินจริงจากธนาคารหรือยืนยันเงินเข้าบัญชี
- ยังไม่มีมาตรการ retention/deletion สำหรับภาพและข้อมูลส่วนบุคคลใน workflow

## 14. Future Improvements

- เพิ่ม JSON Schema validation, timeout/retry และเส้นทางจัดการ API/parse errors
- เพิ่ม confidence/required-field rules และคิว `ReviewQueue` สำหรับข้อมูลไม่ครบหรืออ่านไม่ชัด
- ทำ duplicate protection ให้ atomic หรือใช้ datastore ที่รองรับ unique key และ concurrency
- เพิ่ม tests สำหรับ signature ถูก/ผิด, JSON ผิดรูปแบบ, duplicate events, หลายภาพ และการเรียก API ล้มเหลว
- เพิ่มการเก็บ/ลบภาพตาม retention policy และลดข้อมูลส่วนบุคคลใน logs
- เพิ่ม monitoring, alerting, backup และเอกสารการ deploy ผ่าน HTTPS reverse proxy
- ประเมินการตรวจสอบผลการโอนจากแหล่งข้อมูลที่เชื่อถือได้ หากมีความจำเป็นและได้รับอนุญาต โดยไม่ถือผล OCR เป็นหลักฐาน

## 15. Demo & Screenshots

พื้นที่สำหรับเพิ่มสื่อสาธิตภายหลัง โดยใช้ข้อมูลจำลองหรือปกปิดข้อมูลส่วนบุคคลก่อนเผยแพร่

### Workflow ใน n8n

<!-- เพิ่มภาพ workflow เช่น: ![Slippy V.1 workflow](docs/images/workflow-overview.png) -->

### ตัวอย่างการส่งภาพและผลตอบกลับ

<!-- เพิ่มภาพหน้าจอที่ลบ LINE user ID, QR code, reference ID และข้อมูลธุรกรรมจริงแล้ว -->

### วิดีโอสาธิต

<!-- เพิ่มลิงก์วิดีโอสาธิต เมื่อมีการบันทึกและตรวจสอบข้อมูลในวิดีโอแล้ว -->
