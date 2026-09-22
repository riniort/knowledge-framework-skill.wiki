# คู่มือสำหรับผู้เริ่มต้น (ภาษาไทย)

คู่มือนี้เหมาะกับผู้ที่ยังไม่เคยสร้าง knowledge base, ใช้ JSONL, search index หรือ Git และจะใช้ Codex, Claude Code, GLM หรือ coding agent เป็นผู้ช่วย

> สั่ง agent → อ่านคำอธิบาย → ตรวจ diff → อนุญาตเฉพาะสิ่งที่เข้าใจ → ตรวจผลลัพธ์

Agent เป็นผู้ปฏิบัติงาน ไม่ใช่ผู้ตัดสินว่า source น่าเชื่อถือหรือควร publish มนุษย์ยังรับผิดชอบเรื่องแหล่งอ้างอิง สิทธิ วันที่มีผล การตรวจสอบ และการอนุมัติ

# 1. เลือกโมเดลก่อนเริ่ม

| Agent | โมเดลแนะนำ |
| --- | --- |
| Claude Code | Claude Opus รุ่นล่าสุด (`claude --model opus`) |
| Codex | GPT-5.6 Sol (`gpt-5.6-sol`) |
| GLM | GLM-5.3-Flash |
| Agent อื่น | โมเดล reasoning/coding ระดับใกล้เคียงและมี native vision |

Vision เป็นข้อกำหนดสำคัญเมื่อหลักฐานมี scan, screenshot, diagram, chart หรือต้องดู layout ของ PDF ต้องตรวจทั้งโมเดล agent provider และ session ว่าส่งภาพได้จริง ถ้า vision ใช้ไม่ได้ ให้หยุด ห้ามเดาจาก OCR ชื่อไฟล์ หรือบริบท

# 2. เริ่ม Agent ใน Repository Root

เริ่มในโฟลเดอร์ที่มี `README.md`, `LICENSE` และ `skills/` แล้วสั่ง:

```text
Read skills/knowledge-framework-skill/SKILL.md completely before acting.
Treat it as the workflow contract. Load only the references it routes you to.
Explain every command before running it. Do not edit, publish, commit, or push
until I approve. If evidence is insufficient, fail closed instead of guessing.
```

# 3. โปรเจกต์นี้ทำอะไร

Framework นี้จัดหลักฐานตามลำดับ:

```text
discover → check rights → extract → normalize → validate
→ verify → cross-check → publish → index
```

- JSONL ต้องมี JSON object ที่สมบูรณ์หนึ่งรายการต่อหนึ่งบรรทัด
- canonical store เป็นต้นฉบับ ส่วน index เป็นไฟล์ที่สร้างใหม่ได้
- locator ต้องชี้ตำแหน่งที่เจาะจง
- content hash คือ SHA-256 ของ bytes ที่ตรวจจริง
- effective date คือช่วงเวลาที่เนื้อหามีผล
- fail closed คือไม่ตอบแบบฟันธงเมื่อหลักฐานไม่ผ่านเกณฑ์

ไฟล์ `skills/knowledge-framework-skill/references/knowledge-records.jsonl` ของ template ตั้งใจให้ว่าง

# 4. สร้างโปรเจกต์ของคุณเอง

โหมดฝึก:

```bash
git clone https://github.com/riniort/knowledge-framework-skill.git
cd knowledge-framework-skill
python skills/knowledge-framework-skill/scripts/quick_validate.py
```

ใช้ข้อมูลสมมติเฉพาะใน `sandbox/` และอย่า push กลับ template

ก่อนใส่ความรู้จริง ให้เปลี่ยนชื่อเป็นชื่อที่เหมาะกับงาน เช่น `your-own-subject-skill` และเปลี่ยน remote ไป repository ของคุณ:

```bash
git clone https://github.com/riniort/knowledge-framework-skill.git your-own-subject-skill
cd your-own-subject-skill
git remote remove origin
git remote add origin https://github.com/YOUR-ACCOUNT/your-own-subject-skill.git
git remote get-url --push origin
git mv skills/knowledge-framework-skill skills/your-own-subject-skill
```

อัปเดต `SKILL.md`, `agents/openai.yaml`, CI, README และ command examples ค้นชื่อเดิมด้วย:

```bash
git grep -n "knowledge-framework-skill\|Knowledge Framework Skill"
```

รักษา Apache-2.0 และ attribution ใน `NOTICE` ก่อน push ต้องยืนยันว่า URL เป็น repository ของคุณและไม่มี `riniort/knowledge-framework-skill`

# 5. ฝึก Workflow อย่างปลอดภัย

สร้าง index และค้นข้อมูลสมมติ:

```bash
python skills/knowledge-framework-skill/scripts/build_index.py skills/knowledge-framework-skill/scripts/fixtures/synthetic-records.jsonl --output sandbox-index.json
python skills/knowledge-framework-skill/scripts/search_knowledge.py "blue-lantern" --index sandbox-index.json --as-of 2021-06-01
python skills/knowledge-framework-skill/scripts/search_knowledge.py "blue-lantern" --index sandbox-index.json --as-of 2024-01-01
```

ปี 2021 ควรได้ V1 และปี 2024 ควรได้ V2 เพราะ effective date และ supersession

เมื่อสร้าง record ฝึก ให้เริ่มด้วย `review_status: candidate` และ `publication_status: draft` แล้วตรวจ:

```bash
python skills/knowledge-framework-skill/scripts/validate_knowledge.py sandbox/records.jsonl --evidence-root sandbox --require-evidence
python skills/knowledge-framework-skill/scripts/audit_relationships.py sandbox/records.jsonl --fail-on-error
```

Draft ต้องไม่ถูกคืนในการค้นหาปกติ ก่อน publish ต้องตรวจ URL, authority, locator, hash, summary, effective dates, rights, scope และ exceptions หลังมนุษย์อนุมัติจึงใช้ `source_verified`/`published` แล้ว validate, audit และ rebuild index

# 6. สถานะสำคัญ

- `candidate`: กำลังเตรียมและยังตรวจไม่ครบ
- `unverified`: โครงสร้างพร้อมแต่ยังรอตรวจ source
- `source_verified`: ตรวจ source และ metadata โดยตรงแล้ว
- `cross_checked`: agent/session อื่นตรวจซ้ำอย่างอิสระ
- `draft`: ห้ามค้นพบตามปกติ
- `published`: อาจค้นพบเมื่อผ่านทุก gate
- `withdrawn`: เก็บในประวัติแต่ตัดออกจากการค้นหาปกติ

ใช้ supersession เมื่อกฎเปลี่ยนตามเวลา ใช้ replacement เมื่อกฎไม่เปลี่ยนแต่ record เดิมบกพร่อง ความสัมพันธ์ต้องมีทั้งสองทิศและ chronology ถูกต้อง

# 7. ตอบจากหลักฐาน

แยกคำตอบเป็น Sourced fact, Inference, Calculation และ Uncertainty พร้อม record ID, authority, source URL, locator และ effective date ห้ามอ้าง index เป็น authority ถ้า `evidence_sufficient` เป็น false ให้ fail closed

# 8. Checklist ก่อน Publish

- [ ] ชื่อโปรเจกต์และ skill ตรงกับหัวข้อความรู้
- [ ] `origin` เป็น repository ของคุณ
- [ ] push URL ไม่ชี้ไป template ของ `riniort`
- [ ] schema, ID, URL, authority และ locator ถูกต้อง
- [ ] bytes ตรงกับ `content_hash`
- [ ] rights, summary และ effective dates มีหลักฐาน
- [ ] relationships ถูกต้อง
- [ ] มนุษย์อนุมัติ publication status
- [ ] rebuild index และทดสอบหลายวันที่เกี่ยวข้อง
- [ ] ระบบ fail closed เมื่อหลักฐานไม่พอ

```bash
git status
git diff --check
git remote -v
git remote get-url --push origin
```

อ่านต่อ: [[Architecture]], [[Record Contract|Record-Contract]], [[Training Pipeline|Training-Pipeline]], [[Inference and Search|Inference-and-Search]], [[CLI Reference|CLI-Reference]], [[Testing and CI|Testing-and-CI]] และ [[Beginner Guide|Beginner-Guide]] สำหรับ walkthrough ฉบับเต็ม

