# Changelog

## v1.0.1 — 2026-12-03 · Security & correctness hardening

**SHA-256 `BIP39-Generator.html`:** `c9977b9bd43d968e6672a1eb61bb1a3c6e2cab3bdd1cf90d6b8cd16d0b67b9e5`

### 🇬🇧 English

**Fixed (security)**
- **Raw-mode bias for 6-sided dice and cards.** v1.0.0 turned all rolls into one big number and kept its top bits, so the first bit was mostly `0`. For 12 words, 84% of D6 seeds and 93% of card seeds had a first word from the first half of the wordlist, and about 0.75–0.9 bits were lost. Raw mode now converts each roll with a power-of-two table (D6: 4+2 faces; cards: 32+16+4), so every bit is unbiased and can be checked by hand. *Seeds from v1.0.0 still have ≥ 127 bits (12 words) and do not need urgent action. The same rolls now give different words; use v1.0.0 to rebuild an old seed.*
- **Hash mode produced seeds from too little entropy** (for example, 10 dice rolls). It now withholds the seed until the source entropy reaches the target.
- **Cards drawn without replacement** were counted as if returned each time (23 cards shown as 131 bits, actually ≈122.8). The tool now detects ≥ 20 cards with no repeats, uses the lower estimate, and blocks Raw mode in that case.
- **Race condition:** while typing quickly, an older, slower calculation could overwrite the newest result. Each run now has an ID, and stale results are thrown away.
- **🎲 Random button modulo bias** (`byte % 6`, `byte % 52`) replaced with rejection sampling.

**Added (hardening)**
- Content-Security-Policy with a SHA-256 hash of the script, no network access, no `eval`, and inline `onclick` handlers removed. A changed script will not run.
- `spellcheck`, `autocomplete`, `autocorrect` and `autocapitalize` switched off on the input box, so it is not sent to online spell-check and its contents are not restored from disk.
- 🧹 Clear-clipboard button; 🗑 Clear also wipes a copied seed; copy is disabled when the page is served from a website.
- Linux Primary Selection: the final seed phrase cannot be highlighted with the mouse (other steps can still be selected), and the selection is cleared right after copying (raised by the Gemini audit).
- Red DEMO banner when the page is opened over http(s); yellow warning when the browser reports it is online.
- Self-test extended to 9 official vectors (12/18/24 words), the official wordlist SHA-256, and the Raw-mode tables. **Generation is blocked if any check fails.**
- Warning for card text that could not be parsed; a note when Hash-mode input is padded to a full byte.
- Release is PGP-signed (`SHA256SUMS.asc`); public key added to the repo. MD5 removed.

**Unchanged:** Coin and Hex results in Raw mode, and every Hash-mode result, match v1.0.0 exactly (checked by an automated comparison).

### 🇹🇭 ภาษาไทย

**แก้ไข (ความปลอดภัย)**
- **โหมด Raw ของลูกเต๋า 6 หน้าและไพ่มีความเอนเอียง:** v1.0.0 นำผลทอยทั้งหมดรวมเป็นเลขก้อนเดียวแล้วตัดบิตบนมาใช้ ทำให้บิตแรกเป็น `0` เกือบตลอด สำหรับ 12 คำ Seed จากเต๋า 6 หน้า 84% และจากไพ่ 93% ได้คำแรกอยู่ในครึ่งแรกของ wordlist และเสียเอนโทรปีราว 0.75–0.9 บิต เวอร์ชันนี้แปลงทีละครั้งด้วยตารางกลุ่มยกกำลังสอง (เต๋า: 4+2 หน้า · ไพ่: 32+16+4) ทุกบิตจึงไม่เอนเอียงและตรวจด้วยมือได้ *Seed จาก v1.0.0 ยังมี ≥ 127 บิต (12 คำ) ไม่ต้องย้ายเร่งด่วน แต่ผลทอยชุดเดิมจะได้คำต่างไป หากต้องการสร้าง Seed เดิมให้ใช้ v1.0.0*
- **โหมด Hash สร้าง Seed จากเอนโทรปีที่น้อยเกินไปได้** (เช่น ทอย 10 ครั้ง) ตอนนี้จะไม่แสดง Seed จนกว่าเอนโทรปีต้นทางถึงเกณฑ์
- **จั่วไพ่แบบไม่คืน** ถูกนับเหมือนคืนไพ่ทุกครั้ง (23 ใบแสดง 131 บิต แต่จริง ≈122.8) ตอนนี้ตรวจจับไพ่ ≥ 20 ใบที่ไม่ซ้ำเลย ใช้ค่าประเมินที่ต่ำกว่า และบล็อกโหมด Raw ในกรณีนี้
- **Race condition:** ขณะพิมพ์เร็ว ผลคำนวณรอบเก่าที่ช้ากว่าอาจมาทับผลล่าสุด ตอนนี้ทุกรอบมีหมายเลข และผลที่ล้าสมัยจะถูกทิ้ง
- **ปุ่ม 🎲 สุ่ม มี modulo bias** (`byte % 6`, `byte % 52`) เปลี่ยนเป็น rejection sampling

**เพิ่ม (เสริมความแข็งแรง)**
- Content-Security-Policy ล็อกด้วย SHA-256 ของสคริปต์ ห้ามเชื่อมต่อเครือข่าย ห้าม `eval` และเลิกใช้ `onclick` ในแท็ก สคริปต์ที่ถูกแก้ไขจะไม่ทำงาน
- ปิด `spellcheck`, `autocomplete`, `autocorrect`, `autocapitalize` ของช่องป้อนข้อมูล ข้อความจึงไม่ถูกส่งไปตรวจคำออนไลน์และไม่ถูกกู้คืนจากดิสก์
- ปุ่ม 🧹 ล้างคลิปบอร์ด · ปุ่ม 🗑 ล้างข้อมูลจะล้าง Seed ที่คัดลอกไว้ด้วย · ปิดปุ่มคัดลอกเมื่อเปิดจากเว็บไซต์
- Primary Selection ของ Linux: Seed Phrase สุดท้ายลากคลุมดำไม่ได้ (ส่วนอื่นยังลากคลุมดำได้ตามปกติ) และยกเลิกการเลือกข้อความทันทีหลังคัดลอก (ข้อเสนอจากการตรวจของ Gemini)
- แถบแดง DEMO เมื่อเปิดผ่าน http(s) และแถบเหลืองเมื่อเบราว์เซอร์รายงานว่าออนไลน์
- ขยาย Self-test เป็น Test Vector ทางการ 9 ชุด (12/18/24 คำ) + SHA-256 ของ wordlist ทางการ + ตารางโหมด Raw **ถ้าข้อใดไม่ผ่านจะระงับการสร้าง Seed**
- เตือนเมื่อมีข้อความไพ่ที่อ่านไม่ออก และแจ้งเมื่อโหมด Hash เติมบิตให้ครบไบต์
- Release ลงนามด้วย PGP (`SHA256SUMS.asc`) เพิ่มไฟล์กุญแจสาธารณะในรีโป และยกเลิก MD5

**ไม่เปลี่ยนแปลง:** เหรียญและ HEX ในโหมด Raw รวมถึงโหมด Hash ทุกแบบ ให้ผลตรงกับ v1.0.0 ทุกประการ (ยืนยันด้วยชุดทดสอบเปรียบเทียบอัตโนมัติ)

## v1.0.0 — Initial release
