# 🎲 Offline BIP39 Seedphrase Generator

![Version: v1.0.1](https://img.shields.io/badge/Version-v1.0.1-brightgreen)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Security: Air-Gapped Only](https://img.shields.io/badge/Security-Air--Gapped_Only-red)
![Offline: 100%](https://img.shields.io/badge/Offline-100%25_No_CDN-blue)
![CSP: Locked](https://img.shields.io/badge/CSP-script--hash_%2B_no_network-purple)
![Signed: PGP](https://img.shields.io/badge/Release-PGP_Signed-orange)

[🇬🇧 English](#-english) | [🇹🇭 ภาษาไทย](#-ภาษาไทย)

> 🌐 **Live Demo (Educational Purpose Only):**
> [https://chontit.github.io/bip39-generator/](https://chontit.github.io/bip39-generator/)
> ⚠️ *Never generate your real seed phrase on a networked environment. When opened from a website the tool shows a red **DEMO** banner and disables the copy button.*

---

## 🇬🇧 English

A fully offline, single-file HTML BIP39 Seed Generator designed for maximum security and trust-minimization. Ideal for running on air-gapped systems like **Tails OS**.

**"Don't trust, verify."** — This tool uses the native Web Crypto API (`crypto.subtle.digest`) for SHA-256 hashing without relying on any external libraries, internet connections, or third-party fonts. You can audit the entire source code in one standard HTML file.

Co-developed with Claude AI · Audited by Gemini AI · Built by [@chontit](https://github.com/chontit)

---

### ✨ Core Features & Entropy Sources

The system allows you to generate true randomness using physical objects, completely removing the reliance on computer-generated randomness:

| Entropy Source | Base | Input | Raw-mode bits per roll |
|---|---|---|---|
| **Coin Flips** | Base-2 | `0` / `1` | 1 bit (128 flips → 12 words) |
| **Hex Dice (16-sided)** | Base-16 | `0-9`, `a-f` | 4 bits (32 rolls → 12 words) |
| **Normal Dice (6-sided)** | Base-6 | `1-6` | 1→`00` 2→`01` 3→`10` 4→`11` · 5→`0` 6→`1` (≈1.67 bits, ~77 rolls → 12 words) |
| **Playing Cards** | Base-52 | `ah`, `7c`, `ts` … | A–8 → 5 bits · 9–Q → 4 bits · K → 2 bits (≈4.46 bits, ~29 cards → 12 words) |

You can customize your seed length to generate **12, 15, 18, 21, or 24 words**.

> 🃏 **Cards must be drawn _with replacement_:** draw one card → write it down → put it back → reshuffle. Drawing 23 cards from one deck without putting them back gives only ≈122.8 bits, not 131. The tool detects a run of ≥ 20 cards with no repeats, uses the lower estimate, and withholds the seed if it is not enough.

---

### 🔍 Transparent 6-Step Verification Process

This tool doesn't just give you the final words; it shows you exactly how the math works step-by-step so you can verify the cryptography:

1. **Entropy Source:** Displays your raw input data and calculates the total bits of entropy provided.
2. **Processing Mode (Raw vs. Hash):**
    * **Raw Entropy Mode:** Converts each roll to bits using the table above (no hashing). Every group has a power-of-two size, so every bit is **unbiased** and you can check each roll by hand.
    * **Hash Mode (1x, 2x, or 3x SHA-256):** Hashes your input to diffuse the bits. *Coins and Hex dice are hashed as Raw Bytes; Normal Dice and Cards are encoded as UTF-8 before hashing.* For D6 this is simply `SHA-256("<your rolls as text>")`. Hash mode **will not show a seed** until the source entropy reaches the target.
3. **Entropy Extraction:** Slices the required 128-256 bits from the processed data.
4. **Checksum Calculation:** Calculates `SHA-256(entropy)` and extracts the first `ENT/32` bits to create the BIP-39 checksum. The tool highlights the exact hex characters responsible for this.
5. **11-Bit Grouping:** Combines the Entropy and Checksum bits, then cleanly divides them into 11-bit chunks, displaying the decimal index mapping (0-2047) for each.
6. **Mnemonic Generation:** Outputs your final BIP-39 Seed Phrase based on the standard English wordlist embedded within the file.

### ⚙️ Self-Testing Engine

On load, the script tests itself. **If any check fails, the tool refuses to generate a seed.**

* **9 official BIP-39 (Trezor) test vectors** covering 12, 18 and 24 words, e.g. `00…00` → `abandon … about`, `ff…ff` → `zoo … wrong`, `7f…7f` → `legal winner … yellow`, `00…00 (32 bytes)` → `abandon … art`.
* **Wordlist integrity:** the 2,048 embedded words must hash to the official `english.txt` SHA-256 `2f5eed53a4727b4bf8880d8f3f199efc90e58503646d9ff8eff3a2ed3b24dbda`.
* **Raw-mode converter:** D6 and card bit tables are checked against known values.

### 🛡️ Security Hardening (v1.0.1)

* **Content-Security-Policy:** only the one `<script>` whose SHA-256 matches the policy can run, and all network access is blocked (`default-src 'none'`). If even one character of the script is changed, the browser refuses to run it.
* **No seed from weak input:** Hash mode no longer turns a handful of rolls into a seed that only looks random.
* **No leaks from the input box:** spell-check, autocomplete and form restore are switched off, so the browser does not send the text to an online spell-checker or save it to disk.
* **Clipboard:** a **🧹 Clear clipboard** button overwrites the copied seed; **🗑 Clear** also wipes it. Copy is disabled in the online demo.
* **Linux Primary Selection:** the results area cannot be highlighted with the mouse, and the selection is cleared straight after copying, so the seed does not sit in the middle-click buffer (Tails/Linux).
* **Environment warning:** a red banner when the page is served from a website, and a yellow one when the browser reports a network connection.
* **🎲 Random button:** uses rejection sampling, so the computer's random dice and cards have no modulo bias.

---

### 📥 Secure Usage Guide

> ⚠️ **NEVER run this tool on a computer connected to the internet.**

1. **Download:** From the [latest release](https://github.com/chontit/bip39-generator/releases/latest) download `BIP39-Generator.html`, `SHA256SUMS`, `SHA256SUMS.asc` and `chollatis-bitcoiner-pubkey.asc`.
2. **Verify** the PGP signature and SHA-256 (see below).
3. **Go Offline:** Transfer the file to a clean, offline USB drive.
4. **Boot Tails OS:** Boot your offline machine with internet physically disabled.
5. **Generate:** Open `BIP39-Generator.html` in Tor Browser and confirm the green self-test bar. Enter your physical entropy and generate your Seed Phrase.
6. **Secure & Wipe:** Write your words on paper/metal. Do not take photos. Never highlight the seed with the mouse (Linux keeps it in the middle-click buffer). After pasting into Sparrow/Electrum, press **🧹 Clear clipboard**, close the browser and restart or shut down to wipe the RAM.

---

### 🔐 File Verification

**1) PGP signature (recommended).** Releases are signed with:

```
Chollatis Maneewong - Bitcoiner <chon_tit@hotmail.com>
Fingerprint: EEFC F3F0 928D 0199 BA7E  56EC 2DB5 4085 AB23 3A47
```

Check this fingerprint against a second source you trust (for example [learning.chontit.win](https://learning.chontit.win) or the author's social channels), not only this page.

```bash
gpg --import chollatis-bitcoiner-pubkey.asc
gpg --verify SHA256SUMS.asc SHA256SUMS        # must say "Good signature" + the fingerprint above
sha256sum -c SHA256SUMS --ignore-missing      # must say "BIP39-Generator.html: OK"
```

Windows: install Gpg4win, open **Kleopatra** → *Import* the key → *Decrypt/Verify* `SHA256SUMS.asc`.

**2) SHA-256 checksum.**

**Filename:** `BIP39-Generator.html` (v1.0.1)
| Algorithm | Hash |
|---|---|
| **SHA-256** | `1771de73db70e07e2fe1d9f091a31a2afda05a932b7645fa273934fa7ba3e2b2` |

* **Windows (PowerShell):** `Get-FileHash .\BIP39-Generator.html -Algorithm SHA256`
* **macOS / Linux / Tails OS:** `sha256sum BIP39-Generator.html`

> MD5 was removed in v1.0.1: it is broken against deliberate tampering, so it gave false assurance.

---

### 📝 Changelog

See [CHANGELOG.md](CHANGELOG.md). **v1.0.1** fixes first-bit bias in Raw mode for 6-sided dice and cards. Seeds created that way with v1.0.0 still have about 127 bits (12 words) or 255.5 bits (24 words) and do not need moving in a hurry. The same rolls now give **different words**; to rebuild an old seed from saved rolls, use [v1.0.0](https://github.com/chontit/bip39-generator/releases/tag/v1.0.0). Coin, Hex and all Hash-mode results are unchanged.

---

## 🇹🇭 ภาษาไทย

เครื่องมือสร้าง **BIP39 Seedphrase** แบบออฟไลน์ 100% ในรูปแบบ "ไฟล์เดียวจบ" (Single-file HTML) ออกแบบมาเพื่อความปลอดภัยสูงสุดและลดการพึ่งพาบุคคลที่สาม (Trust-minimization) เหมาะอย่างยิ่งสำหรับการใช้งานบนระบบที่ถูกตัดขาดจากอินเทอร์เน็ต (Air-gapped) เช่น **Tails OS**

**"Don't trust, verify."** — เครื่องมือนี้ใช้ฟังก์ชัน Web Crypto API ที่ฝังมากับเบราว์เซอร์ (`crypto.subtle.digest`) สำหรับขั้นตอน SHA-256 Hashing เพียงอย่างเดียว โดยไม่ต้องพึ่งพาไลบรารีภายนอก ไม่มี External Links และไม่โหลดข้อมูลใดๆ จากอินเทอร์เน็ต คุณสามารถตรวจสอบ (Audit) ซอร์สโค้ดและตรรกะทางคณิตศาสตร์ทั้งหมดได้ด้วยตาเปล่า

พัฒนาร่วมกับ Claude AI · ตรวจสอบความปลอดภัยโดย Gemini AI · สร้างโดย [@chontit](https://github.com/chontit)

---

### ✨ แหล่งกำเนิด Entropy และคุณสมบัติเด่น

ระบบอนุญาตให้คุณสร้างความสุ่มที่แท้จริงจากวัตถุทางกายภาพ (Physical Randomness) เพื่อตัดปัญหาการสุ่มที่คาดเดาได้จากคอมพิวเตอร์:

| แหล่ง Entropy | ฐาน (Base) | การป้อน | โหมด Raw ได้กี่บิตต่อครั้ง |
|---|---|---|---|
| **การโยนเหรียญ** | ฐาน 2 | `0` / `1` | 1 บิต (128 ครั้ง → 12 คำ) |
| **ลูกเต๋า 16 หน้า** | ฐาน 16 | `0-9`, `a-f` | 4 บิต (32 ครั้ง → 12 คำ) |
| **ลูกเต๋า 6 หน้า** | ฐาน 6 | `1-6` | 1→`00` 2→`01` 3→`10` 4→`11` · 5→`0` 6→`1` (เฉลี่ย ≈1.67 บิต ราว 77 ครั้ง → 12 คำ) |
| **ไพ่ 1 สำรับ** | ฐาน 52 | `ah`, `7c`, `ts` … | A–8 → 5 บิต · 9–Q → 4 บิต · K → 2 บิต (เฉลี่ย ≈4.46 บิต ราว 29 ใบ → 12 คำ) |

คุณสามารถปรับแต่งความยาวของ Seedphrase ที่ต้องการได้ตั้งแต่ **12, 15, 18, 21, จนถึง 24 คำ**

> 🃏 **ไพ่ต้องจั่วแบบ "คืนไพ่" ทุกครั้ง:** จั่ว 1 ใบ → จด → คืนเข้าสำรับ → สับใหม่ ถ้าจั่ว 23 ใบจากสำรับเดียวโดยไม่คืน เอนโทรปีจริงเหลือ ≈122.8 บิต (ไม่ใช่ 131) ระบบจะตรวจจับเมื่อไพ่ ≥ 20 ใบไม่ซ้ำกันเลย แล้วใช้ค่าประเมินที่ต่ำกว่า และไม่แสดง Seed ถ้าไม่พอ

---

### 🔍 กระบวนการทำงานแบบโปร่งใส 6 ขั้นตอน

เครื่องมือนี้ไม่ได้ทำหน้าที่แค่สุ่มคำให้คุณ แต่จะแสดงการคำนวณทางคณิตศาสตร์อย่างละเอียดในทุกขั้นตอน เพื่อให้คุณสามารถตรวจสอบย้อนกลับได้ (Verify):

1. **ข้อมูลจากการ "สุ่ม" (Entropy Source):** แสดงข้อมูลดิบที่คุณป้อน พร้อมคำนวณปริมาณเอนโทรปีที่ได้ว่าถึงเกณฑ์ความปลอดภัยหรือไม่
2. **โหมดประมวลผล (Processing Mode):**
    * **โหมด Raw Entropy:** แปลงผลการสุ่ม "ทีละครั้ง" เป็นบิตตามตารางด้านบน (ไม่มีการ Hash) ทุกกลุ่มมีขนาดเป็นเลขยกกำลังสอง ทุกบิตจึง **ไม่เอนเอียง (unbiased)** และตรวจด้วยมือได้ทุกครั้ง
    * **โหมด Hash (SHA-256 1-3 รอบ):** นำข้อมูลไปผ่านฟังก์ชันแฮชเพื่อกระจายบิตให้สม่ำเสมอ *(เหรียญ/เต๋า16 นำ Raw Byte ไปแฮชโดยตรง ส่วนเต๋า6/ไพ่ เข้ารหัสเป็น UTF-8 ก่อน)* สำหรับเต๋า 6 หน้าคือ `SHA-256("ผลทอยทั้งหมดเป็นข้อความ")` และ **จะไม่แสดง Seed** จนกว่าเอนโทรปีต้นทางจะถึงเกณฑ์
3. **ดึงข้อมูล Entropy:** ตัดขอบเขตข้อมูลบิตให้พอดีกับจำนวนคำที่ต้องการ (128 - 256 บิต)
4. **คำนวณ Checksum:** ระบบจะนำเอนโทรปีไปเข้าสมการ `SHA-256` และดึงข้อมูลส่วนหัวมา `ENT/32` บิต เพื่อใช้เป็นตัวเช็คความถูกต้อง (Checksum) โดยมีการไฮไลต์ตัวอักษร HEX ที่เป็นต้นทางให้เห็นชัดเจน
5. **รวมบิตและแบ่งชุดละ 11 บิต:** ระบบจะนำเอนโทรปีมาต่อกับ Checksum (เช่น เขียวต่อส้ม) แล้วซอยย่อยออกเป็นก้อนละ 11 บิต เพื่อแปลงเป็นดัชนีตัวเลขฐานสิบ (0-2047)
6. **สร้าง Seed Phrase (BIP-39 Mnemonic):** นำดัชนีไปเทียบกับตารางคำศัพท์ภาษาอังกฤษมาตรฐาน 2048 คำที่ฝังตัวอยู่ในไฟล์ เพื่อออกมาเป็น Seedphrase ลับของคุณ

### ⚙️ ระบบทดสอบตัวเอง (Self-Test Engine)

ทันทีที่เปิดไฟล์ ระบบจะทดสอบตัวเองอัตโนมัติ **ถ้าข้อใดไม่ผ่าน ระบบจะระงับการสร้าง Seed ทั้งหมด**

* **Test Vector ทางการของ BIP-39 (Trezor) 9 ชุด** ครอบคลุม 12, 18 และ 24 คำ เช่น `00…00` → `abandon … about`, `ff…ff` → `zoo … wrong`, `7f…7f` → `legal winner … yellow`, `00…00 (32 ไบต์)` → `abandon … art`
* **ตรวจ Wordlist:** คำทั้ง 2,048 คำต้องได้ SHA-256 ตรงกับไฟล์ `english.txt` ทางการ `2f5eed53a4727b4bf8880d8f3f199efc90e58503646d9ff8eff3a2ed3b24dbda`
* **ตรวจตัวแปลงบิตโหมด Raw:** ตารางของเต๋า 6 หน้าและไพ่ต้องได้ค่าตรงตามที่กำหนด

### 🛡️ การเสริมความปลอดภัย (v1.0.1)

* **Content-Security-Policy:** อนุญาตให้รันเฉพาะ `<script>` ที่มี SHA-256 ตรงกับค่าในนโยบาย และบล็อกการเชื่อมต่อเครือข่ายทั้งหมด (`default-src 'none'`) ถ้ามีการแก้สคริปต์แม้แต่ 1 ตัวอักษร เบราว์เซอร์จะไม่ยอมรัน
* **ไม่สร้าง Seed จาก input ที่อ่อน:** โหมด Hash จะไม่เปลี่ยนการทอยไม่กี่ครั้งให้กลายเป็น Seed ที่แค่ "ดูสุ่ม" อีกต่อไป
* **ช่องป้อนข้อมูลไม่รั่ว:** ปิด spell-check, autocomplete และการกู้คืนฟอร์ม เบราว์เซอร์จึงไม่ส่งข้อความไปตรวจคำออนไลน์หรือบันทึกลงดิสก์
* **คลิปบอร์ด:** ปุ่ม **🧹 ล้างคลิปบอร์ด** เขียนทับ Seed ที่คัดลอกไว้ และปุ่ม **🗑 ล้างข้อมูล** ก็ล้างให้ด้วย ส่วนปุ่มคัดลอกถูกปิดในโหมดสาธิตออนไลน์
* **Primary Selection ของ Linux:** ส่วนแสดงผลลากเมาส์คลุมดำไม่ได้ และระบบยกเลิกการเลือกข้อความทันทีหลังคัดลอก Seed จึงไม่ค้างในบัฟเฟอร์คลิกกลางของ Tails/Linux
* **เตือนสภาพแวดล้อม:** แถบแดงเมื่อเปิดจากเว็บไซต์ และแถบเหลืองเมื่อเบราว์เซอร์รายงานว่ามีการเชื่อมต่อเครือข่าย
* **ปุ่ม 🎲 สุ่ม:** ใช้ rejection sampling ลูกเต๋าและไพ่ที่คอมพิวเตอร์สุ่มจึงไม่มี modulo bias

---

### 📥 วิธีดาวน์โหลดและใช้งาน (ปลอดภัยสูงสุด)

> ⚠️ **กฎเหล็ก: ห้ามป้อนและสร้าง Seed จริงบนคอมพิวเตอร์ที่ต่ออินเทอร์เน็ตเด็ดขาด**

1. **ดาวน์โหลด:** จาก [Release ล่าสุด](https://github.com/chontit/bip39-generator/releases/latest) ให้ดาวน์โหลด `BIP39-Generator.html`, `SHA256SUMS`, `SHA256SUMS.asc` และ `chollatis-bitcoiner-pubkey.asc`
2. **ตรวจสอบ** ลายเซ็น PGP และ SHA-256 (ดูด้านล่าง)
3. **ตัดขาดโลกภายนอก:** ก๊อปปี้ไฟล์ใส่แฟลชไดร์ฟ บูตคอมพิวเตอร์ด้วยระบบออฟไลน์ที่ไม่มีการจำข้อมูล เช่น **Tails OS** และดึงสาย LAN/Wi-Fi ออก
4. **คำนวณ:** เปิดไฟล์ `BIP39-Generator.html` ด้วย Tor Browser ดูให้แถบทดสอบตัวเองเป็นสีเขียว แล้วโยนเหรียญหรือทอยลูกเต๋าของจริง ป้อนข้อมูล และสร้าง Seed Phrase
5. **จดบันทึกและทำลายหลักฐาน:** จดคำศัพท์ลงบนกระดาษหรือตอกลงแผ่นเหล็ก (ห้ามถ่ายรูป) ห้ามลากเมาส์คลุมดำ Seed (Linux จะเก็บไว้ในบัฟเฟอร์คลิกกลาง) เมื่อวางใน Sparrow/Electrum แล้วให้กด **🧹 ล้างคลิปบอร์ด** ปิดเบราว์เซอร์ และ Restart หรือ Shut down เครื่องทันที เพื่อล้างข้อมูลทั้งหมดใน RAM

---

### 🔐 การตรวจสอบความปลอดภัยของไฟล์

**1) ลายเซ็น PGP (แนะนำ)** ทุก Release ลงนามด้วยกุญแจ:

```
Chollatis Maneewong - Bitcoiner <chon_tit@hotmail.com>
Fingerprint: EEFC F3F0 928D 0199 BA7E  56EC 2DB5 4085 AB23 3A47
```

ควรเทียบ Fingerprint นี้กับแหล่งที่สองที่คุณเชื่อถือ (เช่น [learning.chontit.win](https://learning.chontit.win) หรือช่องทางโซเชียลของผู้พัฒนา) ไม่ใช่ดูจากหน้านี้เพียงแห่งเดียว

```bash
gpg --import chollatis-bitcoiner-pubkey.asc
gpg --verify SHA256SUMS.asc SHA256SUMS        # ต้องขึ้น "Good signature" และ Fingerprint ตรงกับด้านบน
sha256sum -c SHA256SUMS --ignore-missing      # ต้องขึ้น "BIP39-Generator.html: OK"
```

Windows: ติดตั้ง Gpg4win เปิด **Kleopatra** → *Import* กุญแจ → *Decrypt/Verify* ไฟล์ `SHA256SUMS.asc`

**2) ค่า SHA-256**

**ชื่อไฟล์:** `BIP39-Generator.html` (v1.0.1)
| อัลกอริทึม | รหัส Hash ที่ถูกต้อง |
|---|---|
| **SHA-256** | `1771de73db70e07e2fe1d9f091a31a2afda05a932b7645fa273934fa7ba3e2b2` |

* **Windows (เปิด PowerShell):** `Get-FileHash .\BIP39-Generator.html -Algorithm SHA256`
* **macOS / Linux / Tails OS (เปิด Terminal):** `sha256sum BIP39-Generator.html`

> ตั้งแต่ v1.0.1 ยกเลิกค่า MD5 เพราะ MD5 ถูกปลอมแปลงได้โดยเจตนา จึงให้ความมั่นใจที่ผิด ๆ

---

### 📝 บันทึกการเปลี่ยนแปลง

ดู [CHANGELOG.md](CHANGELOG.md) **v1.0.1** แก้ปัญหาบิตแรกเอนเอียงในโหมด Raw ของลูกเต๋า 6 หน้าและไพ่ Seed ที่สร้างด้วยวิธีนี้ใน v1.0.0 ยังมีเอนโทรปีราว 127 บิต (12 คำ) หรือ 255.5 บิต (24 คำ) ไม่จำเป็นต้องย้ายเหรียญเร่งด่วน แต่ผลทอยชุดเดิมจะได้ **คำต่างไปจากเดิม** หากต้องการสร้าง Seed เดิมจากผลทอยที่จดไว้ ให้ใช้ [v1.0.0](https://github.com/chontit/bip39-generator/releases/tag/v1.0.0) ส่วนเหรียญ, HEX และโหมด Hash ทุกแบบให้ผลเหมือนเดิมทุกประการ

---

### 🤝 เครดิตผู้พัฒนา

- **พัฒนาโดย:** [Chollatis Bitcoiner](https://github.com/chontit)
- **AI Co-pilot:** ร่วมออกแบบสถาปัตยกรรม เขียนโค้ด และตรวจสอบ/เสริมความปลอดภัย v1.0.1 โดย Claude (Anthropic)
- **Security Audit:** ตรวจสอบตรรกะและช่องโหว่โดย Gemini (Google)

---
*Don't Trust, Verify ⚡*
