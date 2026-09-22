# คู่มือสำหรับผู้เริ่มต้น (ภาษาไทย)

English: [[Beginner Guide|Beginner-Guide]]

คู่มือนี้ถือว่าคุณไม่เคยสร้างฐานความรู้ ไม่เคยใช้ JSONL และไม่เคยทำงานกับดัชนีค้นหามาก่อน อีกทั้งคาดว่าคุณน่าจะใช้ **Codex** หรือ **Claude Code** ช่วยตรวจไฟล์ รันคำสั่ง สร้าง record สำหรับฝึก และวิเคราะห์ข้อผิดพลาด

คุณไม่จำเป็นต้องพิมพ์ทุกคำสั่งหรือแก้ทุกฟิลด์ด้วยตนเอง รูปแบบการเรียนที่แนะนำคือ:

> ขอให้ coding agent ช่วย → อ่านคำอธิบาย → ตรวจการเปลี่ยนแปลงที่เสนอ → อนุญาตเฉพาะงานที่มีขอบเขตชัดเจน → ตรวจผลอีกครั้ง

คุณจะเริ่มจากข้อมูลสมมติที่มากับโปรเจกต์ จากนั้นสร้าง record ฝึกที่สมบูรณ์ ตรวจสอบว่า draft ถูกซ่อนอย่างไร publish หลังผ่านจุดอนุมัติที่ชัดเจน แล้วสร้างดัชนีและค้นด้วยวันที่ที่กำหนด คำสั่ง terminal ยังคงอยู่เพื่อให้คุณตรวจสิ่งที่ agent ทำได้ด้วยตนเอง

---

# วิธีใช้คู่มือนี้กับ Codex หรือ Claude Code

## Coding agent เป็นผู้ปฏิบัติงาน ไม่ใช่ผู้มีอำนาจตัดสิน

Codex หรือ Claude Code อ่าน repository แก้ไฟล์ รันสคริปต์ อธิบาย error และแสดง diff ได้ แต่ทำให้หลักฐานที่อ่อนกลายเป็นหลักฐานน่าเชื่อถือไม่ได้เพียงเพราะเปลี่ยน status

มนุษย์ยังต้องตัดสินว่า source มีอำนาจเพียงพอหรือไม่ คัดลอกหรือสรุปได้หรือไม่ locator และ effective dates ถูกต้องหรือไม่ การตรวจเกิดขึ้นจริงหรือไม่ record publish ได้หรือไม่ และอนุญาต commit/push หรือไม่

อย่าสั่งว่า “ทำอย่างไรก็ได้ให้ validation ผ่าน” ให้ agent หาและแก้สาเหตุจริง

## เลือกโมเดลที่มีความสามารถก่อนเริ่ม

| Agent/แพลตฟอร์ม | โมเดลแนะนำ | วิธีเลือก | เหตุผล |
| --- | --- | --- | --- |
| Claude Code | Claude **Opus** รุ่นล่าสุดที่บัญชีใช้ได้ | `claude --model opus` หรือ model controls | เหมาะกับ reasoning, coding, เปรียบเทียบ source และตรวจภาพที่ซับซ้อน |
| Codex | **GPT-5.6 Sol** (`gpt-5.6-sol`) | model picker, `/model` หรือ `codex --model gpt-5.6-sol` | เหมาะกับงานปลายเปิดที่ต้องวิเคราะห์ ใช้เครื่องมือ และแก้ repository อย่างรอบคอบ |
| GLM coding agent | **GLM-5.3-Flash** | เลือกใน model settings และตรวจ connection mode | รองรับงาน coding/agentic และข้อมูล multimodal เช่น screenshot, chart และเอกสารภาพ |
| Agent อื่น | โมเดล reasoning/coding ระดับใกล้เคียงพร้อม native vision | ตรวจเอกสารและ active configuration | ชื่อ provider สำคัญน้อยกว่าความสามารถจริงครบตามรายการด้านล่าง |

ชื่อและการเปิดให้ใช้งานเปลี่ยนได้ตามเวลา เลือกรุ่นใหม่สุดในตระกูลที่แนะนำ แต่อย่าลดไปใช้โมเดลที่เล็กหรืออ่อนกว่าอย่างเงียบ ๆ เพียงเพราะเร็วหรือถูกกว่า

### Vision เป็นข้อกำหนดสำคัญ

สำหรับ workflow เต็ม ให้ถือว่า vision เป็นข้อกำหนด ไม่ใช่ของเสริม โมเดล text-only ตรวจ scan, screenshot, diagram, chart, ตารางภาพ หรือ layout ไม่ได้ และ OCR อาจทำตำแหน่ง label, footnote และรูปแบบที่เปลี่ยนความหมายสูญหาย

ต้องรองรับทั้งเส้นทาง: ตัวโมเดล coding agent, provider, API protocol และ session ต้องส่งภาพหรือหน้า render ถึงโมเดลได้จริง ตรวจว่ามี reasoning/coding ที่แข็งแรง, native vision, file/terminal tools, context เพียงพอ, JSON/JSONL ที่เชื่อถือได้ และ fail closed เมื่อข้อมูลหาย

ถ้า source มีข้อมูลภาพแต่ agent ตรวจไม่ได้ ให้หยุดส่วนนั้น เปลี่ยนโมเดลหรือให้มนุษย์ตรวจ ห้ามอนุมานจากชื่อไฟล์ OCR อย่างเดียว หรือคำบอกที่ไม่ครบ

```text
ก่อนเริ่ม ให้ระบุ active model จาก configuration และยืนยันว่า session นี้ตรวจ
image input และหน้า PDF ที่ render แล้วได้ อย่าอ้างจากความจำหรือ self-description
เพียงอย่างเดียว ให้ตรวจ model picker, settings หรือเอกสาร provider

ถ้า vision ใช้ไม่ได้ ให้หยุดก่อนประเมิน visual evidence และบอกว่าต้องเปลี่ยน
model/session setting ใด ยืนยันด้วยว่าอ่าน repository ใช้ terminal และรักษา
JSONL ให้ถูกต้องได้
```

โมเดลที่เก่งไม่ได้แทน evidence controls ต้องรัน validators ตรวจ diff, locator และ dates และให้มนุษย์ควบคุม publication สำหรับ `ai_cross_checked` ใช้ session อื่นจริง และควรเป็นคนละ model/provider เพื่อลด error ที่ซ้ำกัน

เอกสารทางการ: [Codex model selection](https://learn.chatgpt.com/docs/models), [Codex image inputs](https://learn.chatgpt.com/docs/image-inputs), [Claude Code model selection](https://docs.anthropic.com/en/docs/claude-code/cli-usage), [Claude vision guidance](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/prompt-templates-and-variables) และ [ZCode model configuration](https://zcode.z.ai/en/docs/configuration)

## เริ่ม agent ใน repository root

Clone ก่อน แล้วเปิด Codex หรือ Claude Code โดยให้ working directory เป็น:

```text
knowledge-framework-skill/
```

Relative paths ในคู่มือนี้เริ่มจาก repository root

## วิธีให้ Codex โหลด workflow

ถ้า skill ติดตั้งและมองเห็น:

```text
Use $knowledge-framework-skill to guide this task.
```

ถ้ายังไม่ discover:

```text
Read skills/knowledge-framework-skill/SKILL.md completely before acting.
Follow its routing instructions and load only the references needed for this task.
```

## วิธีให้ Claude Code โหลด workflow

```text
Read skills/knowledge-framework-skill/SKILL.md completely before acting.
Treat it as the workflow contract for this task.
Load only the reference files it routes you to.
```

อย่าคาดว่า agent อื่นจะ discover layout สำหรับ Codex โดยอัตโนมัติ การระบุไฟล์ตรง ๆ ทำให้ workflow ย้ายข้ามเครื่องมือได้

## Prompt แนะนำสำหรับ session แรก

```text
ฉันเป็นผู้เริ่มต้น ช่วยให้ฉันเรียนรู้ repository นี้โดยทำงานไปพร้อมกัน

ก่อนอื่นอ่าน skills/knowledge-framework-skill/SKILL.md ให้ครบ จากนั้น:
1. อธิบายโครงสร้าง repository ด้วยภาษาง่าย
2. ยังไม่แก้ไฟล์ใด
3. แสดง validation command ที่จะรันและอธิบายเหตุผล
4. รัน read-only checks หลังอธิบายแล้ว
5. สรุปผลโดยไม่ซ่อน error

กฎตลอด session:
- ทำงานเฉพาะใน repository นี้และ sandbox ที่ตั้งชื่อชัดเจน
- รักษา references/knowledge-records.jsonl ให้เป็นไฟล์ว่าง
- ใช้ข้อมูลสมมติเท่านั้น
- ห้ามเปลี่ยน candidate เป็น published จนกว่าฉันอนุมัติหลังตรวจ checklist
- ห้าม commit หรือ push จนกว่าฉันสั่ง
- ก่อนแก้ไฟล์ บอกชื่อไฟล์และเหตุผล
- หลังแก้ แสดง diff ที่เกี่ยวข้องและรัน validation
- ถ้าหลักฐานไม่พอ ให้ fail closed ห้ามเดา
```

## ระดับการทำงานที่แนะนำ

| ระยะ | Agent ทำอะไรได้ | คุณต้องตรวจอะไร |
| --- | --- | --- |
| Orientation | อ่านไฟล์และอธิบาย architecture | พบ canonical store และ scripts ถูกต้องหรือไม่ |
| Validation | รัน read-only validation/tests | อ่าน failure; อย่ายอมรับคำว่า “น่าจะใช้ได้” |
| Sandbox practice | สร้างข้อมูลสมมติใต้ `sandbox/` | filenames, source text, fields และ diff |
| Verification | เทียบ bytes, locator, dates, rights, summary | ตัดสินว่าตรวจครบจริงหรือไม่ |
| Publication | เปลี่ยน review/publication หลังอนุมัติ | ตรวจ audit fields และ rerun gates |
| Version control | แสดง status/diff | commit/push เมื่อคุณสั่งโดยเจตนาเท่านั้น |

## คำแนะนำเรื่อง permission และความปลอดภัย

- การอ่าน repository มีความเสี่ยงต่ำ; การรัน validators/tests เป็นงานปกติ
- จำกัดการเขียนไว้ที่ `sandbox/` จนกว่าจะตั้งใจแก้ framework
- อ่าน command ก่อนอนุมัติ โดยเฉพาะคำสั่งลบไฟล์ เปลี่ยน history ติดตั้ง software หรือส่งข้อมูลออก
- อย่าปิด permission controls เพื่อความเร็ว
- อย่าใส่ secret, private document หรือ credential เป็น record content
- อย่า commit generated indexes, caches, downloaded evidence หรือ practice files

## หน้าที่ของมนุษย์และ agent

| ความรับผิดชอบ | Coding agent | มนุษย์ |
| --- | --- | --- |
| อธิบายไฟล์ | ทำ | ตรวจและถาม |
| รัน deterministic scripts | ทำ | อนุมัติขอบเขตและอ่านผล |
| สร้างข้อมูลฝึก | ทำ | ยืนยันว่าเป็นข้อมูลสมมติและแยกพื้นที่ |
| หา schema/relationship errors | ทำ | ตัดสินวิธีแก้ record |
| ตรวจ authority/applicability | ช่วยรวบรวม | รับผิดชอบการยอมรับ |
| กำหนด `source_verified` | เตรียมหลังอนุมัติ | ยืนยันว่าตรวจจริง |
| Independent AI cross-check | session/agent อื่นทำ | ยืนยันความเป็นอิสระและอ่าน findings |
| Publish/commit/push | ทำเฉพาะเมื่อสั่ง | อนุมัติโดยเจตนา |

## รูปแบบ Prompt สำหรับงานที่เชื่อถือได้

คำขอที่ดีมีสี่ส่วน:

```text
Goal: ต้องการให้สำเร็จอะไร?
Context: ไฟล์ records วันที่ หรือ errors ใดเกี่ยวข้อง?
Constraints: ห้ามเปลี่ยนอะไร และต้องผ่าน evidence gates ใด?
Done when: commands ใดต้องผ่าน และต้องแสดง output อะไร?
```

ตัวอย่าง:

```text
Goal: สร้าง fictional candidate record หนึ่งรายการใน sandbox/ และ validate
Context: ใช้ SKILL.md และ record schema ของโปรเจกต์
Constraints: ห้ามแก้ production store ห้าม publish ใช้เฉพาะ Python standard
library และ local fictional evidence
Done when: schema/evidence-hash validation ผ่าน relationship audit มีศูนย์ error
และแสดงไฟล์กับ commands ที่สร้าง
```

## อย่าขอ hidden automation

ในการ walkthrough แรก หลีกเลี่ยงคำขอกว้าง ๆ เช่น:

```text
ตั้งค่าทุกอย่างและทำให้ใช้งานได้
```

คำขอนี้ซ่อนการตัดสินใจสำคัญ ให้แบ่ง checkpoints: inspect → explain → create draft → validate → review evidence → approve publication → rebuild/search → inspect Git changes ขอ command, diff, evidence และผลตรวจที่ทำซ้ำได้ ไม่ต้องขอ chain-of-thought ให้ขอสรุปพร้อมหลักฐานที่ตรวจได้

## Persistent instructions แบบเลือกใช้

หลังเข้าใจ workflow แล้ว คุณอาจบันทึกกฎสั้น ๆ สำหรับ session ต่อไป:

- Codex โหลด `AGENTS.md` เป็น durable repository guidance
- Claude Code ปัจจุบันอ่าน `AGENTS.md` ได้ ทั้งเดี่ยว ๆ หรือร่วมกับ `CLAUDE.md`
- ใช้ `CLAUDE.md` เฉพาะคำแนะนำที่มีประโยชน์เฉพาะ Claude Code

Repository ที่ใช้สอง agent ควรมี root `AGENTS.md` สั้น ๆ เป็น baseline ร่วมเพื่อลดกฎซ้ำที่อาจไม่ตรงกัน อย่าสร้างไฟล์เพียงเพราะคู่มือกล่าวถึง ให้สร้างเมื่อทีมต้องการ commit และดูแลจริง และชี้กลับ `SKILL.md` แทนการ copy skill ทั้งหมด:

```markdown
## Knowledge framework rules

- Read `skills/knowledge-framework-skill/SKILL.md` before knowledge-base work.
- Keep the reusable production `knowledge-records.jsonl` empty.
- Use fictional data only in repository fixtures and sandboxes.
- Never publish on structural validation alone.
- Run `python skills/knowledge-framework-skill/scripts/quick_validate.py` after framework changes.
- Stop before commit or push unless the user explicitly requests it.
```

เอกสารเครื่องมือทางการ:

- [Codex best practices](https://learn.chatgpt.com/guides/best-practices)
- [Codex skills](https://learn.chatgpt.com/docs/build-skills)
- [Codex project instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- [Claude Code setup](https://docs.anthropic.com/en/docs/claude-code/getting-started)
- [Claude Code CLI and permissions](https://docs.anthropic.com/en/docs/claude-code/cli-usage)
- [Claude Code project configuration](https://code.claude.com/docs/en/claude-directory)

## โปรเจกต์นี้ทำอะไร

Knowledge Framework Skill ช่วย AI ใช้ชุดหลักฐานที่ควบคุมได้ แต่ละ record ระบุ source, authority, locator, ช่วงเวลาที่ใช้ได้, การตรวจ, publication และความสัมพันธ์กับ record ใหม่

Framework ไม่ได้ฝึกน้ำหนักโมเดล คำว่า “training” หมายถึง:

> discover → check rights → extract → normalize → validate → verify → cross-check → publish → index

## สิ่งที่คุณจะเรียนรู้

คุณจะเปิด terminal, รัน validation, แยก canonical records จาก index, อ่าน JSONL, สร้าง candidate พร้อม hash, ตรวจ evidence bytes, เห็นว่า draft ถูกซ่อน, publish ข้อมูลฝึกหลังอนุมัติ, สร้าง/search deterministic index และเข้าใจ dates, citations, supersession, replacement และ fail-closed

---

# ส่วนที่ 1: แนวคิดพื้นฐาน

## Repository

Repository คือโฟลเดอร์ที่ Git ดูแล code, docs, tests และ history ต้นฉบับอยู่ที่ `https://github.com/riniort/knowledge-framework-skill`

## Terminal

Terminal เป็นวิธีรันคำสั่งด้วยข้อความ บน Windows ใช้ PowerShell, Windows Terminal หรือ terminal ใน editor; macOS ใช้ Terminal; Linux ใช้ terminal ที่ถนัด ทุก command ถือว่า current directory คือ repository root ซึ่งมี `README.md`, `LICENSE` และ `skills/`

```bash
pwd
```

PowerShell ใช้ได้อีกแบบ:

```powershell
Get-Location
```

## Python script

ไฟล์ `.py` คือคำสั่งที่ Python รัน โปรเจกต์นี้ใช้ standard library เท่านั้น ไม่ต้อง `pip install`

## JSON

```json
{
  "title": "Example record",
  "authority_rank": 50,
  "tags": ["example", "learning"]
}
```

JSON ใช้ double quotes, comma, square brackets สำหรับ array, braces สำหรับ object, dates เป็น string และ `null` หมายถึงไม่มีค่าโดยเจตนา

## JSONL

แต่ละ physical line ต้องเป็น JSON object ที่สมบูรณ์หนึ่งรายการ ห้ามแบ่งหนึ่ง record หลายบรรทัด และ `.json` ไม่เท่ากับ `.jsonl`

```text
{"id":"record.one", ...}
{"id":"record.two", ...}
```

## Canonical store

แหล่ง record ที่เป็น authoritative คือ `skills/knowledge-framework-skill/references/knowledge-records.jsonl` ซึ่งตั้งใจให้ว่างใน reusable template โปรเจกต์ที่นำไปใช้ต้องมี canonical store ของตนเอง

## Evidence

Evidence คือต้นฉบับ เช่น official page, document, dataset row, standard paragraph หรือ video timestamp ดัชนีที่สร้างแล้วไม่ใช่ evidence

## Provenance

Provenance บอกที่มาและการจัดการ เช่น URL, authority, locator, retrieval date, content hash, rights และ verification method

## Locator

ตำแหน่งที่ทำให้ผู้อื่นหาเนื้อหาได้ตรงจุด เช่น `Section 4.1`, `Paragraph 17`, `Page 38`, `Rows 120-126`, `Timestamp 00:04:12`; “Homepage” หรือ “ทั้งเอกสาร” มักกว้างเกินไป

## Content hash

SHA-256 เป็น fingerprint ของ bytes เปลี่ยนหนึ่ง byte ค่าเปลี่ยน รูปแบบคือ `sha256:...` มันพิสูจน์ว่าเราตรวจ bytes ชุดใด แต่ไม่พิสูจน์ authority หรือการตีความ

```text
sha256:0123456789abcdef...
```

## Effective date

วันที่ที่เนื้อหาของ subject matter มีผล ซึ่งต่างจาก:

- `issued_at`: วันที่ source ถูกออก
- `retrieved_at`: วันที่ได้ source มา
- `verified_at`: วันที่ตรวจ source
- `cross_checked_at`: วันที่ agent อิสระตรวจซ้ำ

## Index

โครงสร้างค้นหาที่สร้างจาก canonical records สร้างใหม่ได้ จึงห้ามแก้ด้วยมือ อ้างเป็น authority หรือถือเป็น canonical data

## Fail closed

เมื่อไม่มี record ที่ published, verified และใช้ได้ตามวันที่ ระบบต้องไม่เดา และคืน `evidence_sufficient: false`

---

# ส่วนที่ 2: ติดตั้งและสำรวจโปรเจกต์

## ขั้นที่ 1: ตรวจ Git และ Python

```bash
git --version
python --version
```

ควรเห็นเลข version แนะนำ Python 3.10 ขึ้นไป และ CI ใช้ 3.12 หาก Windows ไม่พบ `python` ให้ลอง `py --version` และแทนคำสั่งด้านล่างด้วย `py`

```text
ตรวจ Git และ Python version โดยไม่เปลี่ยนระบบ บอกว่า commands ของ repository
รันได้หรือไม่ ถ้า Windows ไม่มี python ให้ตรวจ py ห้ามติดตั้งอะไร
```

## ขั้นที่ 2: เลือกโหมดฝึกหรือโปรเจกต์ของคุณเอง

Repository นี้เป็น reusable template ไม่ใช่ปลายทางสำหรับความรู้เฉพาะเรื่อง

### โหมด A: เรียนโดยยังไม่สร้างโปรเจกต์จริง

```bash
git clone https://github.com/riniort/knowledge-framework-skill.git
cd knowledge-framework-skill
```

เก็บงานฝึกใต้ `sandbox/` และห้าม push practice/subject data กลับ repository นี้

### โหมด B: สร้าง subject-specific skill ของคุณเอง

ตั้งชื่อที่สื่อหัวข้อ ใช้ตัวพิมพ์เล็ก ตัวเลข ขีดกลาง น้อยกว่า 64 ตัว เช่น:

```text
your-own-subject-skill
plant-care-skill
product-support-knowledge-skill
research-methods-skill
```

Clone พร้อมชื่อใหม่:

```bash
git clone https://github.com/riniort/knowledge-framework-skill.git your-own-subject-skill
cd your-own-subject-skill
```

ขณะนี้ `origin` ยังเป็น template ต้องถอดก่อนใส่ข้อมูลจริง:

```bash
git remote -v
git remote remove origin
git remote -v
```

คำสั่งสุดท้ายต้องไม่แสดง remote การลบ remote ไม่ได้ลบไฟล์ local จากนั้นสร้าง empty repository ในบัญชี/องค์กรของคุณ โดยอย่าเพิ่ม README, license หรือ `.gitignore` ซ้ำ แล้วเชื่อม:

```bash
git remote add origin https://github.com/YOUR-ACCOUNT/your-own-subject-skill.git
git remote -v
git remote get-url --push origin
```

ก่อน `git push` ต้องยืนยันว่า URL มี account/organization และชื่อใหม่ของคุณ และไม่มี `riniort/knowledge-framework-skill` ถ้าผิดให้หยุด

### เปลี่ยนชื่อ skill ภายในโปรเจกต์

ชื่อ repository folder กับ internal skill เป็นคนละส่วน ต้องเปลี่ยนทั้งสอง:

```bash
git mv skills/knowledge-framework-skill skills/your-own-subject-skill
```

แก้รายการต่อไปนี้:

- `SKILL.md`: frontmatter `name` และ `description` ให้ตรงหัวข้อ/trigger
- `agents/openai.yaml`: `display_name`, `short_description` และ `$knowledge-framework-skill` ใน `default_prompt`
- `.github/workflows/ci.yml`: paths ไปโฟลเดอร์ใหม่
- `README.md`, `CONTRIBUTING.md` และ command examples
- domain vocabulary และ authority-ranking policy

ตัวอย่าง path หลัง rename คือ `skills/your-own-subject-skill/SKILL.md` และ `skills/your-own-subject-skill/agents/openai.yaml` และ default prompt ควรเรียก `$your-own-subject-skill`

ค้น reference เก่า:

```bash
git grep -n "knowledge-framework-skill\|Knowledge Framework Skill"
```

อ่านทุก match อย่า replace แบบไม่ตรวจ รักษาชื่อเดิมเมื่อเป็น attribution ใน `NOTICE`, license text หรือ adaptation history และรักษา production `knowledge-records.jsonl` ให้เป็นไฟล์ว่างจนกว่านโยบายพร้อม

### ขอให้ Codex หรือ Claude Code rename อย่างปลอดภัย

```text
เปลี่ยน cloned framework นี้เป็น subject-specific project ของฉัน

ชื่อ repository ใหม่: YOUR-OWN-SUBJECT-SKILL
ชื่อ skill ใหม่: YOUR-OWN-SUBJECT-SKILL
Git account/organization: YOUR-ACCOUNT
Repository URL ใหม่: https://github.com/YOUR-ACCOUNT/YOUR-OWN-SUBJECT-SKILL.git
หัวข้อความรู้: DESCRIBE-YOUR-SUBJECT

ข้อกำหนด:
1. แสดง git remote -v ก่อน และหยุดถ้า push URL ไม่ใช่ template ที่คาดไว้
2. ลบ origin เดิม; ห้าม push/สร้าง branch บน riniort/knowledge-framework-skill
3. เพิ่ม repository ของฉันเป็น origin และแสดง fetch/push URLs
4. Rename skill folder และแก้ metadata, openai.yaml, CI, docs และ examples
5. รักษา Apache-2.0 และ attribution ใน NOTICE
6. รักษา production knowledge-records.jsonl ให้เป็นไฟล์ว่าง
7. ยังไม่เพิ่มข้อมูลจริง
8. รัน validation suite ด้วย paths ใหม่
9. แสดง status, diff summary และ generic-name matches ที่เหลือ
10. ห้าม commit/push จนกว่าฉันตรวจ remote URL และ diff แล้วอนุมัติ
```

### ยืนยันตัวตนของ repository

```bash
git status
git remote -v
```

โหมด B ต้องชี้ไป repository ของคุณ โหมด A ให้ถือ upstream เป็น read-only

> ข้อมูลจริงหรือ subject-specific knowledge ต้องอยู่ใน repository ที่ผู้ใช้/องค์กรควบคุมเท่านั้น ไม่ใช่ `riniort/knowledge-framework-skill`

Generic framework improvements อาจเสนอ upstream ได้ แต่ห้ามมี private, proprietary หรือ subject-specific records

### การแทน path ในส่วนที่เหลือ

ตัวอย่างใช้ `skills/knowledge-framework-skill/` ถ้า rename แล้วให้แทนทุก command ด้วย `skills/your-own-subject-skill/`

## ขั้นที่ 3: เข้าใจโฟลเดอร์สำคัญ

```text
<your-project-name>/
├── README.md
├── PROJECT.md
├── .github/workflows/ci.yml
└── skills/<your-skill-name>/
    ├── SKILL.md
    ├── agents/openai.yaml
    ├── references/
    │   ├── knowledge-records.jsonl
    │   ├── knowledge-schema.md
    │   ├── source-policy.md
    │   ├── training-workflow.md
    │   ├── inference-workflow.md
    │   └── answer-policy.md
    └── scripts/
        ├── validate_knowledge.py
        ├── audit_relationships.py
        ├── build_index.py
        ├── search_knowledge.py
        ├── quick_validate.py
        ├── test_framework.py
        └── fixtures/
```

`SKILL.md` บอกวิธีเลือก workflow; `references/` เก็บนโยบายละเอียดที่โหลดเมื่อต้องใช้; `scripts/` ทำ deterministic operations

```text
อ่าน SKILL.md และ repository tree อธิบายหน้าที่ของ SKILL.md, references,
scripts, fixtures, canonical store และ generated indexes แบบผู้เริ่มต้น
ห้ามแก้ไฟล์หรือรัน command ที่สร้าง output
```

---

# ส่วนที่ 3: รัน framework ที่มีอยู่

## ขั้นที่ 4: รันการตรวจทั้งหมด

```bash
python skills/knowledge-framework-skill/scripts/quick_validate.py
```

ผลที่คาด:

```text
PASS  empty production store
PASS  synthetic fixture and evidence hashes
PASS  synthetic relationships
PASS  deterministic index build
PASS  dated search
PASS  regression tests
quick_validate: all checks passed
```

ความหมาย: production store ว่างได้อย่างถูกต้อง; fixtures ตรงกับ evidence bytes; relationships สมมาตร/เรียงเวลา; index ทำซ้ำได้; date filtering ถูกต้อง; regressions ผ่าน ถ้าล้มเหลวให้อ่าน `FAIL` แรก อย่า publish จนเข้าใจ

```text
รัน complete read-only validation suite แสดง command ก่อนรัน แล้วอธิบาย PASS/FAIL
ทุกประเภท แยก failure จาก warning ห้ามแก้ records เพื่อปิดเสียง failure
```

## ขั้นที่ 5: สร้าง index จากข้อมูลสมมติ

```bash
python skills/knowledge-framework-skill/scripts/build_index.py skills/knowledge-framework-skill/scripts/fixtures/synthetic-records.jsonl --output sandbox-index.json
```

Fixture เป็นเรื่องสมมติ “orbital gardening” คำสั่งรายงาน output path, SHA-256 และ record count รันซ้ำโดย input ไม่เปลี่ยน hash ต้องเท่าเดิม

```text
ใช้เฉพาะ synthetic fixture สร้าง index สองครั้งใน sandbox เปรียบเทียบ SHA-256
ระดับ bytes และอธิบาย deterministic ห้ามเขียน index ใน canonical references
และห้าม commit generated output
```

## ขั้นที่ 6: ค้นหาสองวันที่ต่างกัน

```bash
python skills/knowledge-framework-skill/scripts/search_knowledge.py "blue-lantern" --index sandbox-index.json --as-of 2021-06-01
python skills/knowledge-framework-skill/scripts/search_knowledge.py "blue-lantern" --index sandbox-index.json --as-of 2024-01-01
```

ปี 2021 ต้องได้ `synthetic.orbit-rule.v1`; ปี 2024 ต้องได้ `synthetic.orbit-rule.v2` เพราะ V1 มีผล 2020–2021, V2 เริ่ม 2022, V2 supersede V1 และยังเก็บ V1 ไว้สำหรับ historical query

```text
ค้น blue-lantern ณ 2021-06-01 และ 2024-01-01 อธิบายเหตุผลที่ record เปลี่ยน
แสดง effective-date, publication, review gates และ citation fields
ใช้เฉพาะข้อมูลสมมติ ห้ามใช้ external knowledge
```

## ขั้นที่ 7: อ่าน search output

| Field | ความหมาย |
| --- | --- |
| `query` | ข้อความค้นหา |
| `as_of` | วันที่ที่ใช้ filter |
| `count` | จำนวนผล |
| `evidence_sufficient` | มี eligible result หรือไม่ |
| `results` | records ที่จัดอันดับแล้ว |
| `score_components.relevance` | token/phrase match |
| `score_components.authority` | authority rank ของโปรเจกต์ |
| `score_components.review` | คุณภาพ review |
| `citation` | fields สำหรับตามหลักฐาน |
| `excluded` | จำนวนที่ถูกกรองพร้อมเหตุผล |
| `warning` | ข้อความ fail-closed |

Score ใช้จัดอันดับ ไม่ได้พิสูจน์ความถูกต้อง

```text
อธิบาย search JSON ทีละ field ว่าเป็น gate, ranking signal, citation value,
diagnostic count หรือ raw record data และอธิบายว่าคะแนนสูงแทน source verification ไม่ได้
```

---

# ส่วนที่ 4: สร้าง record แรกอย่างปลอดภัย

ส่วนนี้สร้างข้อมูลฝึกสมมติใต้ `sandbox/` ห้ามใส่ใน reusable production store

## ขั้นที่ 8: สร้าง sandbox generator

สร้าง `sandbox/create_practice_record.py`:

```python
from pathlib import Path
import hashlib
import json

root = Path(__file__).resolve().parent
evidence_dir = root / "evidence"
evidence_dir.mkdir(parents=True, exist_ok=True)

evidence = evidence_dir / "stellar-watering.txt"
source_text = "The stellar watering interval begins on 2026-01-01."
evidence.write_text(source_text, encoding="utf-8", newline="\n")

content_hash = "sha256:" + hashlib.sha256(evidence.read_bytes()).hexdigest()

record = {
    "schema_version": 1,
    "id": "practice.stellar-watering.v1",
    "title": "Practice Stellar Watering Rule",
    "domain": "stellar-gardening",
    "source_type": "practice-note",
    "authority": "Example Learning Lab",
    "authority_rank": 10,
    "source_url": "https://example.invalid/stellar-watering",
    "locator": "Sentence 1",
    "issued_at": None,
    "effective_from": "2026-01-01",
    "effective_to": None,
    "retrieved_at": "2026-01-01",
    "content_hash": content_hash,
    "license": "CC0-1.0",
    "summary": "Fictional practice guidance starts a stellar watering interval on 2026-01-01.",
    "tags": ["beginner", "stellar-watering"],
    "review_status": "candidate",
    "publication_status": "draft",
    "evidence_path": "evidence/stellar-watering.txt",
}

output = root / "records.jsonl"
output.write_text(
    json.dumps(record, ensure_ascii=False, sort_keys=True) + "\n",
    encoding="utf-8",
    newline="\n",
)

print(f"Created: {output}")
print(f"Evidence hash: {content_hash}")
```

รัน:

```bash
python sandbox/create_practice_record.py
```

จะได้ generator, `records.jsonl` และ `evidence/stellar-watering.txt` โดย hash มาจาก exact bytes ไม่ต้องพิมพ์เอง

```text
sandbox/
├── create_practice_record.py
├── records.jsonl
└── evidence/
    └── stellar-watering.txt
```

```text
สร้าง fictional practice walkthrough ใต้ sandbox/ ตาม Beginner Guide ทุกประการ
ก่อนเขียนให้แสดงรายชื่อไฟล์ ห้ามแก้ production knowledge-records.jsonl หรือ fixture
หลังเขียนให้แสดง record และอธิบายทุก field ห้าม publish
```

ตรวจ `git status` ว่ามีเฉพาะ sandbox files ที่ตั้งใจ

## ขั้นที่ 9: เข้าใจทุก field

- `schema_version`: version ของ record contract
- `id`: identifier ที่คงที่และ machine-readable
- `title`: ชื่อสำหรับมนุษย์
- `domain`: scope ที่โปรเจกต์กำหนดเอง
- `source_type`: ประเภท source ที่โปรเจกต์กำหนด
- `authority`: ผู้ออก/เจ้าของ source
- `authority_rank`: คะแนนสัมพัทธ์ 0–100 ของ adopting project
- `source_url`: URL ตรง; `.invalid` ใช้เพราะตัวอย่างสมมติ
- `locator`: ตำแหน่งที่สนับสนุน summary
- `issued_at`: วันที่ source ออก ถ้าทราบ
- `effective_from`/`effective_to`: ช่วงเวลาที่เนื้อหาใช้ได้
- `retrieved_at`: วันที่ได้ source
- `content_hash`: SHA-256 ของ bytes ที่ตรวจ
- `license`: ฐานสิทธิการใช้
- `summary`: ข้อความสรุปที่เขียนอย่างอิสระ
- `tags`: terms สำหรับ discovery ต้องไม่ซ้ำและ sort แบบ case-insensitive
- `review_status`: ความคืบหน้าการตรวจหลักฐาน
- `publication_status`: การค้นหาปกติคืน record ได้หรือไม่
- `evidence_path`: local path สำหรับทำ hash ซ้ำระหว่าง training

## ขั้นที่ 10: Validate candidate และ evidence bytes

```bash
python skills/knowledge-framework-skill/scripts/validate_knowledge.py sandbox/records.jsonl --evidence-root sandbox --require-evidence
```

คาดว่าได้ `valid: 1 record(s), sha256:...` โดย `content_hash` ระบุ source bytes ส่วน hash ที่ validator พิมพ์ระบุ bytes ของไฟล์ JSONL ทั้งไฟล์ จึงไม่ควรเท่ากัน

```text
Validate sandbox/records.jsonl ทั้ง schema และ evidence bytes อธิบาย SHA-256 สองค่า
ถ้าล้มเหลว ให้วิเคราะห์ root cause และเสนอการแก้เล็กที่สุด ห้ามผ่อน validator
หรือสร้างหลักฐานปลอม
```

## ขั้นที่ 11: สังเกต controlled failure

เพิ่มหนึ่งอักขระใน `sandbox/evidence/stellar-watering.txt` โดยไม่ regenerate record แล้ว validate อีกครั้ง ต้องล้มเหลวประมาณ `content_hash does not match evidence bytes` จากนั้น restore ด้วย:

```bash
python sandbox/create_practice_record.py
```

แล้ว validate ให้ผ่าน

```text
สาธิต hash mismatch อย่างปลอดภัยใน sandbox: รักษาสถานะเดิม เปลี่ยนเฉพาะ
fictional evidence bytes รัน validation อธิบาย expected rejection แล้ว restore
ด้วย generator ห้ามแตะ fixtures หรือ production records
```

## ขั้นที่ 12: Audit relationships

```bash
python skills/knowledge-framework-skill/scripts/audit_relationships.py sandbox/records.jsonl --fail-on-error
```

แม้มีหนึ่ง record ก็ควรได้ `error_count: 0`, `errors: []`, `record_count: 1`

```json
{
  "error_count": 0,
  "errors": [],
  "record_count": 1
}
```

## ขั้นที่ 13: ดู publication gate fail closed

```bash
python skills/knowledge-framework-skill/scripts/build_index.py sandbox/records.jsonl --output sandbox/index.json
python skills/knowledge-framework-skill/scripts/search_knowledge.py "stellar watering" --index sandbox/index.json --as-of 2026-06-01
```

Record อยู่ใน index แต่ search ปกติต้องไม่คืน เพราะยังเป็น:

```json
"review_status": "candidate",
"publication_status": "draft"
```

มองหา:

```json
"evidence_sufficient": false
```

Structural validation ไม่ได้ทำให้ evidence น่าเชื่อถือหรือ publishable อัตโนมัติ

```text
สร้าง sandbox index จาก candidate draft และค้น ณ 2026-06-01 ห้ามเปลี่ยน status
แสดงว่าทำไม indexed แต่ ineligible และระบุ exclusion counters ที่ทำให้ fail closed
```

---

# ส่วนที่ 5: ตรวจและ publish practice record

## ขั้นที่ 14: เข้าใจ source verification

ข้อมูลจริงต้องตรวจว่า URL ถูก, authority เป็นเจ้าของ/ผู้ออกจริง, locator เจาะจง, hash แทน bytes ที่ตรวจ, summary ไม่เพิ่ม unsupported claims, dates มีหลักฐาน, rights อนุญาต และ scope/exceptions ตรงการใช้ ตัวอย่างนี้สมมติและ local จึงจำลองเพื่อเรียน mechanics เท่านั้น

```text
ตรวจ fictional practice record ตาม source-verification checklist ทุกข้อ รายงาน PASS,
FAIL หรือ NOT APPLICABLE พร้อม field/evidence ห้ามเปลี่ยน review_status หรือ
publication_status จบด้วยการถามว่าฉันอนุมัติ practice-only promotion หรือไม่
```

สำหรับความรู้จริง อย่าอนุมัติจนกว่าคุณเข้าใจข้อค้างทั้งหมด ความมั่นใจของ agent ไม่ใช่ evidence

## ขั้นที่ 15: Promote fictional record

สร้าง `sandbox/promote_practice_record.py`:

```python
from pathlib import Path
import json

path = Path(__file__).resolve().parent / "records.jsonl"
lines = [line for line in path.read_text(encoding="utf-8").splitlines() if line.strip()]

if len(lines) != 1:
    raise SystemExit("Expected exactly one practice record")

record = json.loads(lines[0])
record["review_status"] = "source_verified"
record["publication_status"] = "published"
record["verified_at"] = "2026-01-01"
record["verification_method"] = (
    "Practice-only check of the local synthetic bytes, locator, dates, rights label, and summary."
)

path.write_text(
    json.dumps(record, ensure_ascii=False, sort_keys=True) + "\n",
    encoding="utf-8",
    newline="\n",
)

print(f"Promoted fictional practice record: {record['id']}")
```

```bash
python sandbox/promote_practice_record.py
python skills/knowledge-framework-skill/scripts/validate_knowledge.py sandbox/records.jsonl --evidence-root sandbox --require-evidence
python skills/knowledge-framework-skill/scripts/audit_relationships.py sandbox/records.jsonl --fail-on-error
```

```text
ฉันอนุมัติ promotion ของ fictional practice record นี้เท่านั้น ใช้ source_verified
และ published ตามเอกสาร ห้ามเปลี่ยน summary, dates, authority, locator, license,
URL หรือ content hash แสดง diff แล้ว rerun evidence validation และ audit
หยุดถ้าอย่างใดอย่างหนึ่งล้มเหลว
```

## ขั้นที่ 16: Rebuild และ search

```bash
python skills/knowledge-framework-skill/scripts/build_index.py sandbox/records.jsonl --output sandbox/index.json
python skills/knowledge-framework-skill/scripts/search_knowledge.py "stellar watering" --index sandbox/index.json --as-of 2026-06-01
python skills/knowledge-framework-skill/scripts/search_knowledge.py "stellar watering" --index sandbox/index.json --as-of 2025-06-01
```

ปี 2026 ต้องได้:

```json
"eligible": true
```

ปี 2025 ต้องไม่มี eligible record เพราะ rule เริ่ม 2026 แสดงว่า publication approval กับ date applicability เป็นคนละ gate

```text
Rebuild sandbox index แล้วค้น ณ 2026-06-01 และ 2025-06-01 อธิบายเหตุผล
แสดง exact date comparison และยืนยันว่า generated index ไม่ถูก stage
```

## ขั้นที่ 17: ตรวจ citations

แต่ละ result มี `citation` object เช่น:

```json
{
  "record_id": "practice.stellar-watering.v1",
  "title": "Practice Stellar Watering Rule",
  "authority": "Example Learning Lab",
  "source_url": "https://example.invalid/stellar-watering",
  "locator": "Sentence 1",
  "effective_from": "2026-01-01",
  "effective_to": null,
  "content_hash": "sha256:..."
}
```

คำตอบต้องอ้าง original source และ locator; record/index ช่วยค้นและ trace evidence แต่ไม่แทน source

---

# ส่วนที่ 6: Review statuses แบบละเอียด

## `candidate`

Record เข้าสู่ workflow แล้วแต่ยังตรวจ evidence ไม่ครบ ใช้ระหว่าง normalize/validate metadata และคง publication เป็น `draft`

## `unverified`

โครงสร้างพร้อม แต่ทราบว่ายังรอ source verification จึงยังค้นปกติไม่ได้

## `source_verified`

ตรวจ source, locator, effective dates, hash, rights และ summary โดยตรงแล้ว ต้องมี `verified_at` และ `verification_method`

## `cross_checked`

AI agent อื่นตรวจ evidence ซ้ำอย่างอิสระและเทียบกับ record ต้องมี `cross_check_agent`, `cross_checked_at`, `cross_check_method`, `cross_check_findings` ผู้เขียนไม่ควร cross-check งานตนเอง และนี่ไม่ใช่ professional/legal approval, scientific peer review หรือ assurance

---

# ส่วนที่ 7: Publication statuses แบบละเอียด

## `draft`

ห้ามคืนในการค้นหาปกติ เหมาะระหว่าง authoring, validation และ review

## `published`

อาจคืนได้เมื่อผ่าน review, effective date, scope และ relevance gates และต้องมี review เป็น `source_verified` หรือ `cross_checked`

## `withdrawn`

ยังเก็บใน canonical history แต่ตัดออกจาก normal search อย่าสับสนกับ supersession เพราะ superseded historical record อาจยัง published สำหรับช่วงเวลาก่อนหน้า

---

# ส่วนที่ 8: Supersession และ replacement

## Supersession

ใช้เมื่อเนื้อหาพื้นฐานเปลี่ยนตามเวลา:

```text
กฎเดิม                        กฎใหม่
2020-01-01 ── 2021-12-31      2022-01-01 ── ไม่สิ้นสุด
       ▲                              ▲
       └──── superseded by ───────────┘
```

Record ใหม่มี:

```json
"supersedes": ["older.record.id"]
```

Record เก่ามี:

```json
"superseded_by": ["newer.record.id"]
```

ต้องครบสองทิศ และ `effective_to` เก่าต้องก่อน `effective_from` ใหม่

## Replacement

ใช้เมื่อกฎจริงไม่เปลี่ยน แต่ record เดิมผิดหรือคุณภาพต่ำ เช่น summary ผิด, duplicate, secondary source ถูกแทนด้วย primary, extraction เสีย หรือ provenance ไม่ครบ ใหม่ใช้ `replaces_records`; เก่าใช้ `replaced_by` ห้ามนำเสนอ replacement เหมือนกฎเปลี่ยน

## Audit ความสัมพันธ์ทั้งสองชนิด

```bash
python skills/knowledge-framework-skill/scripts/audit_relationships.py DATA.jsonl --fail-on-error
```

ตรวจ dangling targets, one-sided relationships, impossible supersession chronology และ replacement retrieval chronology ที่ย้อนกลับ

---

# ส่วนที่ 9: วิธีตอบจาก retrieved evidence

คำตอบที่เชื่อถือได้แยกสี่ชั้น

## 1. Sourced fact

กล่าวเฉพาะสิ่งที่ record และต้นฉบับสนับสนุน พร้อม title, authority, URL, locator และ effective date

## 2. Inference

อธิบายขั้น reasoning ที่เชื่อม facts ไปสู่ conclusion ห้ามทำให้ดูเหมือน quotation หรือ source fact

## 3. Calculation

แสดง formula, inputs, units, rounding และ assumptions แยก calculation จาก source interpretation

## 4. Uncertainty

ระบุสิ่งที่หายหรือค้าง เช่น effective date ไม่ทราบ, locator ไม่ครบ, sources ขัดแย้ง, เข้าถึงต้นฉบับไม่ได้, facts ที่อาจเปลี่ยน conclusion หรือ judgment นอกขอบเขต เมื่อ evidence ไม่พอ ให้บอกสิ่งที่จะปลดล็อกคำตอบแทนการเดา

```text
ตอบโดยใช้เฉพาะ eligible records จาก framework search แยกเป็น Sourced facts,
Inference, Calculation และ Uncertainty ใส่ record ID, title, authority,
source URL, exact locator และ effective date ห้ามอ้าง generated index เป็น authority
ถ้า evidence_sufficient เป็น false หรือ evidence ขัดแย้ง ให้ fail closed และระบุ
หลักฐานที่ยังต้องการ
```

---

# ส่วนที่ 10: ข้อผิดพลาดทั่วไปและวิธีแก้

| Error/อาการ | สาเหตุที่น่าจะเป็น | วิธีทำ |
| --- | --- | --- |
| `python` is not recognized | ไม่มี Python หรือไม่อยู่ใน PATH | ติดตั้งหรือใช้ `py` บน Windows |
| `cannot read UTF-8 JSONL` | path ผิด อ่านไม่ได้ หรือ encoding ผิด | ตรวจ path และบันทึก UTF-8 |
| `invalid JSON` | quote/comma/brace ผิด หรือแบ่ง JSONL หลายบรรทัด | ตรวจ syntax และหนึ่ง object ต่อบรรทัด |
| `missing fields` | ขาด required keys | เทียบ [[Record Contract|Record-Contract]] |
| `id must be a stable lowercase identifier` | มี uppercase/space/อักขระไม่รองรับ | ใช้ lowercase, numbers, `.`, `_`, `-` |
| `tags must be unique and sorted` | tag ซ้ำหรือไม่เรียง | ลบซ้ำและ sort case-insensitive |
| `source_url must be an absolute HTTP(S) URL` | relative/malformed URL | ใช้ direct `https://...` URL |
| `content_hash does not match evidence bytes` | evidence เปลี่ยนหรือ hash ผิดไฟล์ | ตรวจ source ใหม่และคำนวณ hash ใหม่ |
| `published records must be source_verified or cross_checked` | promote ก่อน verify | ทำ verification และ required fields ก่อน |
| `dangling` | relation ชี้ record ที่ไม่มี | เพิ่ม target หรือลบ link ผิด |
| `asymmetric` | บันทึก relation เพียงด้านเดียว | เพิ่ม reverse link |
| `invalid chronology` | dates ขัดกับ relation | ตรวจ dates และความหมาย |
| Search ได้ศูนย์ผล | publication/review/date/scope/relevance gate ล้มเหลว | ดู `excluded` และ warning |
| ได้ historical rule ผิด | effective interval ผิด/หาย | ตรวจ dates และ supersession |
| อ่าน default index ไม่ได้ | ยังไม่ได้สร้าง `knowledge-index.json` | รัน build และระบุ `--index` |
| Push จะไป `riniort/...` | ยังไม่เปลี่ยน remote | หยุด ลบ/แก้ `origin` และตรวจ push URL |
| CI หา skill หลัง rename ไม่พบ | workflow ยังใช้ path เก่า | แก้ CI/docs ไป folder ใหม่ |
| Codex ไม่เห็น skill ใหม่ | metadata/discovery path ยังเก่า | ตรวจ folder, `SKILL.md`, prompt และ active skill location |

```text
วิเคราะห์ error นี้โดยยังไม่แก้ไฟล์ อ่าน validator/audit code และ record contract
อธิบาย root cause เสนอ smallest safe fix และ invariant ที่ shortcut จะละเมิด
รออนุมัติก่อนแก้ canonical records
```

---

# ส่วนที่ 11: Workflow ปลอดภัยสำหรับ adopting project จริง

อย่าเปลี่ยน reusable upstream เป็น domain database ก่อนเพิ่มความรู้จริง โปรเจกต์ต้องมีชื่อของตัวเอง repository ของตัวเอง และ `origin` ที่ผู้ใช้/องค์กรควบคุม

```bash
git remote -v
git remote get-url --push origin
```

ผลต้องเป็น repository ของคุณและไม่ใช่ `riniort/knowledge-framework-skill`

จากนั้น:

1. Rename project/skill ให้ตรงหัวข้อความรู้
2. ชี้ `origin` ไป repository ที่คุณควบคุม
3. แก้ metadata, CI paths, docs และ examples
4. รักษา license และ attribution
5. กำหนด domain names, source types และ authority-ranking policy
6. เก็บ domain records เฉพาะ canonical JSONL ของโปรเจกต์นั้น
7. เก็บ working evidence ที่ download ไว้นอก reusable framework
8. Validate ทุก candidate
9. ทำ source verification จริงก่อน publish
10. ใช้ AI agent อื่นสำหรับ independent cross-check
11. Audit relationships
12. Rebuild index จาก canonical records
13. ทดสอบ dated searches และ fail-closed
14. รักษาสิทธิและ attribution ของ source

## Checklist ขั้นต่ำก่อน publish

- [ ] Record schema ถูกต้อง
- [ ] Project/internal skill names ตรงหัวข้อ
- [ ] `origin` เป็นของผู้ใช้/องค์กร
- [ ] Push URL ไม่ใช่ `riniort/knowledge-framework-skill`
- [ ] ID คงที่และไม่ซ้ำ
- [ ] Source URL ตรงและถูก
- [ ] Authority ถูกต้อง
- [ ] Locator เจาะจง
- [ ] Inspected bytes ตรง `content_hash`
- [ ] License/rights basis ชัดเจน
- [ ] Summary ตรง source
- [ ] Effective interval มีหลักฐาน
- [ ] Verification fields บอกงานที่ทำจริง
- [ ] Relationships สมมาตรและ chronology ถูก
- [ ] Publication status เป็นการตัดสินใจโดยเจตนา
- [ ] Rebuild index จาก canonical records แล้ว
- [ ] Search tests ครอบคลุมวันที่สำคัญ
- [ ] Answer fail closed เมื่อ evidence หาย

```text
ก่อนอื่นยืนยันว่าโปรเจกต์ใช้ subject-specific name และ origin ชี้ repository ของฉัน
ไม่ใช่ riniort/knowledge-framework-skill จากนั้นเตรียม training plan แต่ยังไม่ ingest
ระบุ candidate sources, rights questions, authority policy, domain/source_type,
effective-date risks, verification, independent cross-check, tests และ publication gates
แยกสิ่งที่ต้องให้มนุษย์อนุมัติจาก deterministic work
```

---

# ส่วนที่ 12: Cleanup และขั้นต่อไป

Walkthrough สร้าง `sandbox/` และ `sandbox-index.json` ซึ่งเป็น learning artifacts ไม่ใช่ framework source ตรวจ `git status` ก่อน commit และอย่า commit sandbox เว้นแต่ตั้งใจสร้าง synthetic tests ใหม่

Prompt ตรวจ reusable template:

```text
ทำ pre-commit review รัน validation suite, compile checks, git diff --check,
secret scan, generated-artifact scan และยืนยันว่า reusable production store ว่าง
แสดง git status, changed files, git remote -v และ push URL
Fail ถ้า push URL ชี้ riniort/knowledge-framework-skill หรือ repo ที่ฉันไม่ควบคุม
ห้าม commit/push; หยุดให้ฉันตรวจ
```

Prompt สำหรับ subject-specific repository:

```text
ทำ pre-commit review ของ subject-specific skill รัน validation, compile checks,
git diff --check, secret scan, artifact scan, relationship audit และ dated searches
ยืนยันว่า canonical records ทุกตัวตั้งใจและ validated โดยไม่บังคับให้ domain store ว่าง
แสดง status, changed files, remotes และ push URL Fail ถ้า URL ไม่ใช่ repo ที่ฉันควบคุม
ห้าม commit/push; หยุดให้ฉันตรวจ
```

อ่านต่อ:

- [[Architecture]] — components และ trust boundaries
- [[Record Contract|Record-Contract]] — formal schema
- [[Training Pipeline|Training-Pipeline]] — production ingestion
- [[Inference and Search|Inference-and-Search]] — ranking/eligibility
- [[CLI Reference|CLI-Reference]] — command options
- [[Testing and CI|Testing-and-CI]] — regression coverage
- [[Contributing]] — ก่อนแก้ framework

ฉบับภาษาอังกฤษต้นแบบ: [[Beginner Guide|Beginner-Guide]]
