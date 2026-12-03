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

### 📋 At a glance

| | |
|---|---|
| **What it does** | Turns physical randomness (coins, dice, cards) into a standard **BIP39 seed phrase** (12–24 words) |
| **Form** | One HTML file, ~57 KB, no libraries, no internet, no external fonts |
| **Crypto** | Only SHA-256 from the browser's built-in Web Crypto API |
| **Transparency** | Shows all 6 calculation steps, so every bit can be checked by hand |
| **Self-test** | 9 official BIP39 vectors + wordlist SHA-256 on every load; refuses to run if anything fails |
| **Tamper lock** | Content-Security-Policy pinned to the script's SHA-256: an edited script will not run |
| **Made for** | Tails OS (Tor Browser) or any other air-gapped, offline computer with a modern browser |
| **Compatible with** | Any BIP39 wallet: Sparrow, Electrum, Coldcard, Trezor, Ledger, … |

Co-developed with Claude AI · Audited by Gemini AI · Built by [@chontit](https://github.com/chontit)

---

### ✨ Entropy sources

| Source | Base | Input | Raw-mode bits per roll |
|---|---|---|---|
| **Coin flips** | 2 | `0` / `1` | 1 bit (128 flips → 12 words) |
| **Hex dice (16-sided)** | 16 | `0-9`, `a-f` | 4 bits (32 rolls → 12 words) |
| **Normal dice (6-sided)** | 6 | `1-6` | 1→`00` 2→`01` 3→`10` 4→`11` · 5→`0` 6→`1` (≈1.67 bits, ~77 rolls → 12 words) |
| **Playing cards** | 52 | `ah`, `7c`, `ts` … | A–8 → 5 bits · 9–Q → 4 bits · K → 2 bits (≈4.46 bits, ~29 cards → 12 words) |

Seed length: **12, 15, 18, 21 or 24 words**.

**Which mode should I use?**
- **Raw** — every bit comes straight from your rolls and can be checked by hand. Needs more rolls for D6/cards.
- **Hash (SHA-256 ×1/×2/×3)** — fewer rolls (D6: 50 for 12 words, 100 for 24 words). For D6/cards it is simply `SHA-256("your rolls as text")`. The seed is withheld until the source entropy reaches the target.

> 🃏 **Cards must be drawn _with replacement_:** draw one card → write it down → put it back → reshuffle. Drawing 23 cards from one deck without putting them back gives only ≈122.8 bits, not 131. The tool detects ≥ 20 cards with no repeats, uses the lower estimate, and withholds the seed if it is not enough.

---

### 🔍 The 6 steps shown on screen

1. **Entropy source** — your input and how many bits of entropy it holds.
2. **Processing** — Raw: each roll → bits by the table above. Hash: SHA-256 of the raw bytes (coin/hex) or of the UTF-8 text (D6/cards), 1–3 rounds.
3. **Entropy** — the 128–256 bits that will become the seed (hex + binary).
4. **Checksum** — first `ENT/32` bits of `SHA-256(entropy)`, with the source hex characters highlighted.
5. **11-bit groups** — entropy (green) + checksum (orange) split into 11-bit numbers 0–2047.
6. **Seed phrase** — each number looked up in the embedded 2,048-word English list.

### ⚙️ Self-test engine

Runs automatically on load. **If any check fails, seed generation is blocked.**

* **9 official BIP39 (Trezor) vectors** for 12, 18 and 24 words, e.g. `00…00` → `abandon … about`, `ff…ff` → `zoo … wrong`, `7f…7f` → `legal winner … yellow`, `00…00 (32 bytes)` → `abandon … art`.
* **Wordlist integrity:** the 2,048 words must hash to the official `english.txt` SHA-256 `2f5eed53a4727b4bf8880d8f3f199efc90e58503646d9ff8eff3a2ed3b24dbda`.
* **Raw-mode tables:** the D6 and card bit tables are checked against known values.

### 🛡️ Security features

* **Content-Security-Policy:** only the `<script>` whose SHA-256 matches the policy can run; all network access is blocked (`default-src 'none'`).
* **No seed from weak input:** Hash mode will not turn a handful of rolls into a seed that only looks random.
* **No leaks from the input box:** spell-check, autocomplete and form restore are off.
* **Clipboard:** **🧹 Clear clipboard** overwrites a copied seed; **🗑 Clear** also wipes it. Copy is disabled in the online demo.
* **Linux Primary Selection:** the final seed phrase cannot be highlighted with the mouse (the other steps can), and the selection is cleared right after copying, so the seed does not sit in the middle-click buffer.
* **Environment warning:** red banner when served from a website; yellow when the browser reports a network connection.
* **🎲 Random button:** uses the system CSPRNG with rejection sampling (no modulo bias). For real funds, prefer physical dice/coins.

---

### 🐧 Quick start on Tails OS

**You need:** a Tails USB stick (from [tails.net](https://tails.net)), a second USB stick with the verified tool file, your dice/coins/cards, and paper or a metal plate.

**A. Prepare (on your everyday computer)**
1. Download from the [latest release](https://github.com/chontit/bip39-generator/releases/latest): `BIP39-Generator.html`, `SHA256SUMS`, `SHA256SUMS.asc`, `chollatis-bitcoiner-pubkey.asc`.
2. Verify the PGP signature and SHA-256 (see [File verification](#-file-verification)).
3. Copy `BIP39-Generator.html` to the second USB stick.

**B. Boot Tails fully offline**
1. Unplug the network cable and, if you can, switch Wi-Fi off in the BIOS.
2. Boot from the Tails USB stick.
3. On the **Welcome Screen**, open **Additional Settings** (shortcut **Alt+A**), turn on **Offline Mode**, then click **Start Tails**.
4. Do **not** unlock Persistent Storage for this session. Nothing about your seed should be saved.

**C. Open the tool**
1. Plug in the second USB stick and open it in **Files**.
2. Copy `BIP39-Generator.html` into your Home folder → **Tor Browser** folder (or **Downloads**). Tor Browser in Tails is confined and only reads files from your Home folders.
3. Optional check: open **Terminal**, `cd ~/"Tor Browser"` and run `sha256sum BIP39-Generator.html`.
4. Start **Tor Browser**. When it says Tor is not ready, choose **Start Tor Browser Offline**.
5. Press **Ctrl+O** and pick the file.
6. Look for the **green** self-test bar. If it stays on "กำลังทดสอบ…", click the shield icon and set the **Security Level** to **Standard** (the tool needs JavaScript), then reload.

**D. Generate**
1. Choose the entropy type, the number of words and the mode.
2. Roll/flip/draw and type each result. Watch the counter until it shows **✓**.
3. Read steps 1–6 and write the words on paper/metal **in order, with numbers**.
4. Read your written copy back against the screen, word by word.

**E. Use the seed and wipe**
1. If you import into a wallet on the same Tails session (Electrum is built in; Sparrow must be installed separately), use **📋 Copy**, paste, then press **🧹 Clear clipboard** straight away.
2. **Avoid** highlighting seed words with the mouse, including the word column in step 5 (Linux keeps it in the middle-click buffer). **Never** take a photo or screenshot.
3. Press **🗑 Clear**, close Tor Browser, then **shut down** Tails. Tails wipes the memory on shutdown.

> 💡 Practice the whole flow once with the 🎲 button and throw that seed away. Then do it for real with physical randomness.

---

### 🔐 File verification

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
| **SHA-256** | `fee82d8031220e782244638862d875724a23475308d5ec88f8ccaacb2ecdf17e` |

* **Windows (PowerShell):** `Get-FileHash .\BIP39-Generator.html -Algorithm SHA256`
* **macOS / Linux / Tails OS:** `sha256sum BIP39-Generator.html`

> MD5 was removed in v1.0.1: it is broken against deliberate tampering, so it gave false assurance.

---

### ❓ Troubleshooting

| Symptom | Fix |
|---|---|
| Self-test bar stays on "กำลังทดสอบ…" | JavaScript is blocked: set Tor Browser Security Level to **Standard**. Or the file was edited, so the CSP blocks it: download it again and verify. |
| Red bar "✗ ไม่ผ่าน" | Do not use this file. Download it again and verify the signature. |
| "Access to the file was denied" | Copy the file into Home → **Tor Browser** or **Downloads** first, then open it with Ctrl+O. |
| Yellow "network" warning on Tails | Confirm Offline Mode is on and the cable is unplugged. Some browsers report "online" anyway; the tool cannot reach the network because the CSP blocks it. |
| Red DEMO banner | You opened the website version. Use the downloaded file offline. |

---

### 📝 Changelog

See [CHANGELOG.md](CHANGELOG.md). **v1.0.1** fixes first-bit bias in Raw mode for 6-sided dice and cards. Seeds made that way with v1.0.0 still have about 127 bits (12 words) or 255.5 bits (24 words) and do not need moving in a hurry. The same rolls now give **different words**; to rebuild an old seed from saved rolls, use [v1.0.0](https://github.com/chontit/bip39-generator/releases/tag/v1.0.0). Coin, Hex and all Hash-mode results are unchanged.

---

### 🤝 Credits

- **Author:** [Chollatis Bitcoiner](https://github.com/chontit)
- **AI Co-pilot:** Architecture, implementation, and v1.0.1 hardening co-developed with Claude (Anthropic)
- **Security Audit:** Logic and vulnerability review by Gemini (Google)

---
## 🇹🇭 ภาษาไทย

### 📋 สรุปภาพรวม

| | |
|---|---|
| **ทำอะไร** | แปลงความสุ่มจากวัตถุจริง (เหรียญ ลูกเต๋า ไพ่) เป็น **Seed Phrase มาตรฐาน BIP39** (12–24 คำ) |
| **รูปแบบ** | ไฟล์ HTML ไฟล์เดียว ขนาดราว 57 KB ไม่มีไลบรารี ไม่ใช้อินเทอร์เน็ต ไม่โหลดฟอนต์ภายนอก |
| **การเข้ารหัส** | ใช้เพียง SHA-256 จาก Web Crypto API ที่มากับเบราว์เซอร์ |
| **ความโปร่งใส** | แสดงการคำนวณครบ 6 ขั้น ตรวจด้วยมือได้ทุกบิต |
| **ทดสอบตัวเอง** | ทุกครั้งที่เปิดไฟล์ ตรวจ Test Vector ทางการ 9 ชุด + SHA-256 ของ wordlist ถ้าไม่ผ่านจะไม่ยอมทำงาน |
| **ล็อกกันแก้ไฟล์** | CSP ผูกกับ SHA-256 ของสคริปต์ ถ้าสคริปต์ถูกแก้ จะไม่ทำงาน |
| **ออกแบบมาเพื่อ** | Tails OS (Tor Browser) หรือคอมพิวเตอร์เครื่องอื่นที่ตัดขาดเครือข่ายและมีเบราว์เซอร์รุ่นใหม่ |
| **ใช้ร่วมกับ** | กระเป๋ามาตรฐาน BIP39 ทุกตัว: Sparrow, Electrum, Coldcard, Trezor, Ledger ฯลฯ |

พัฒนาร่วมกับ Claude AI · ตรวจสอบความปลอดภัยโดย Gemini AI · สร้างโดย [@chontit](https://github.com/chontit)

---

### ✨ แหล่งกำเนิด Entropy

| แหล่ง | ฐาน | การป้อน | โหมด Raw ได้กี่บิตต่อครั้ง |
|---|---|---|---|
| **โยนเหรียญ** | 2 | `0` / `1` | 1 บิต (128 ครั้ง → 12 คำ) |
| **ลูกเต๋า 16 หน้า** | 16 | `0-9`, `a-f` | 4 บิต (32 ครั้ง → 12 คำ) |
| **ลูกเต๋า 6 หน้า** | 6 | `1-6` | 1→`00` 2→`01` 3→`10` 4→`11` · 5→`0` 6→`1` (เฉลี่ย ≈1.67 บิต ราว 77 ครั้ง → 12 คำ) |
| **ไพ่ 1 สำรับ** | 52 | `ah`, `7c`, `ts` … | A–8 → 5 บิต · 9–Q → 4 บิต · K → 2 บิต (เฉลี่ย ≈4.46 บิต ราว 29 ใบ → 12 คำ) |

ความยาว Seed: **12, 15, 18, 21 หรือ 24 คำ**

**ควรเลือกโหมดไหน?**
- **Raw** — ทุกบิตมาจากผลทอยโดยตรง ตรวจด้วยมือได้ แต่เต๋า 6 หน้าและไพ่ต้องทอย/จั่วมากกว่า
- **Hash (SHA-256 ×1/×2/×3)** — ทอยน้อยกว่า (เต๋า 6 หน้า: 50 ครั้งสำหรับ 12 คำ, 100 ครั้งสำหรับ 24 คำ) สำหรับเต๋า/ไพ่คือ `SHA-256("ผลทอยทั้งหมดเป็นข้อความ")` และจะไม่แสดง Seed จนกว่าเอนโทรปีต้นทางถึงเกณฑ์

> 🃏 **ไพ่ต้องจั่วแบบ "คืนไพ่" ทุกครั้ง:** จั่ว 1 ใบ → จด → คืนเข้าสำรับ → สับใหม่ ถ้าจั่ว 23 ใบจากสำรับเดียวโดยไม่คืน เอนโทรปีจริงเหลือ ≈122.8 บิต (ไม่ใช่ 131) ระบบจะตรวจจับเมื่อไพ่ ≥ 20 ใบไม่ซ้ำกันเลย ใช้ค่าประเมินที่ต่ำกว่า และไม่แสดง Seed ถ้าไม่พอ

---

### 🔍 6 ขั้นตอนที่แสดงบนหน้าจอ

1. **แหล่ง Entropy** — ข้อมูลที่ป้อนและปริมาณเอนโทรปี (บิต)
2. **การประมวลผล** — Raw: แปลงทีละครั้งตามตาราง · Hash: SHA-256 ของ Raw Byte (เหรียญ/HEX) หรือข้อความ UTF-8 (เต๋า/ไพ่) 1–3 รอบ
3. **Entropy** — 128–256 บิตที่จะกลายเป็น Seed (hex + binary)
4. **Checksum** — `ENT/32` บิตแรกของ `SHA-256(entropy)` พร้อมไฮไลต์ตัวอักษร hex ต้นทาง
5. **แบ่งชุด 11 บิต** — entropy (เขียว) + checksum (ส้ม) แบ่งเป็นตัวเลข 0–2047
6. **Seed Phrase** — นำตัวเลขไปเทียบกับ wordlist ภาษาอังกฤษ 2,048 คำที่ฝังในไฟล์

### ⚙️ ระบบทดสอบตัวเอง

ทำงานอัตโนมัติทุกครั้งที่เปิดไฟล์ **ถ้าข้อใดไม่ผ่าน ระบบจะระงับการสร้าง Seed**

* **Test Vector ทางการของ BIP39 (Trezor) 9 ชุด** ครอบคลุม 12, 18 และ 24 คำ เช่น `00…00` → `abandon … about`, `ff…ff` → `zoo … wrong`, `7f…7f` → `legal winner … yellow`, `00…00 (32 ไบต์)` → `abandon … art`
* **ตรวจ Wordlist:** คำทั้ง 2,048 คำต้องได้ SHA-256 ตรงกับ `english.txt` ทางการ `2f5eed53a4727b4bf8880d8f3f199efc90e58503646d9ff8eff3a2ed3b24dbda`
* **ตรวจตารางโหมด Raw:** ตารางของเต๋า 6 หน้าและไพ่ต้องได้ค่าตรงตามที่กำหนด

### 🛡️ คุณสมบัติด้านความปลอดภัย

* **Content-Security-Policy:** รันได้เฉพาะ `<script>` ที่มี SHA-256 ตรงกับนโยบาย และบล็อกการเชื่อมต่อเครือข่ายทั้งหมด (`default-src 'none'`)
* **ไม่สร้าง Seed จาก input ที่อ่อน:** โหมด Hash จะไม่เปลี่ยนการทอยไม่กี่ครั้งให้กลายเป็น Seed ที่แค่ "ดูสุ่ม"
* **ช่องป้อนข้อมูลไม่รั่ว:** ปิด spell-check, autocomplete และการกู้คืนฟอร์ม
* **คลิปบอร์ด:** ปุ่ม **🧹 ล้างคลิปบอร์ด** เขียนทับ Seed ที่คัดลอกไว้ ปุ่ม **🗑 ล้างข้อมูล** ก็ล้างให้ด้วย และปุ่มคัดลอกถูกปิดในเดโมออนไลน์
* **Primary Selection ของ Linux:** Seed Phrase สุดท้ายลากคลุมดำไม่ได้ (ส่วนอื่นลากได้ตามปกติ) และยกเลิกการเลือกข้อความทันทีหลังคัดลอก Seed จึงไม่ค้างในบัฟเฟอร์คลิกกลาง
* **เตือนสภาพแวดล้อม:** แถบแดงเมื่อเปิดจากเว็บไซต์ แถบเหลืองเมื่อเบราว์เซอร์รายงานว่าออนไลน์
* **ปุ่ม 🎲 สุ่ม:** ใช้ CSPRNG ของระบบร่วมกับ rejection sampling (ไม่มี modulo bias) แต่สำหรับเงินจริง แนะนำให้ใช้ลูกเต๋า/เหรียญจริง

---

### 🐧 เริ่มใช้งานบน Tails OS แบบเบื้องต้น

**สิ่งที่ต้องเตรียม:** แฟลชไดร์ฟ Tails (จาก [tails.net](https://tails.net)), แฟลชไดร์ฟอีกตัวที่มีไฟล์เครื่องมือที่ตรวจสอบแล้ว, ลูกเต๋า/เหรียญ/ไพ่ และกระดาษหรือแผ่นเหล็ก

**A. เตรียมไฟล์ (บนคอมพิวเตอร์ที่ใช้ประจำ)**
1. ดาวน์โหลดจาก [Release ล่าสุด](https://github.com/chontit/bip39-generator/releases/latest): `BIP39-Generator.html`, `SHA256SUMS`, `SHA256SUMS.asc`, `chollatis-bitcoiner-pubkey.asc`
2. ตรวจลายเซ็น PGP และ SHA-256 (ดู [การตรวจสอบไฟล์](#-การตรวจสอบไฟล์))
3. คัดลอก `BIP39-Generator.html` ลงแฟลชไดร์ฟตัวที่สอง

**B. บูต Tails แบบออฟไลน์สมบูรณ์**
1. ถอดสาย LAN และปิด Wi-Fi ใน BIOS ถ้าทำได้
2. บูตจากแฟลชไดร์ฟ Tails
3. ที่ **Welcome Screen** เปิด **Additional Settings** (คีย์ลัด **Alt+A**) เปิดใช้ **Offline Mode** แล้วกด **Start Tails**
4. **ไม่ต้อง** ปลดล็อก Persistent Storage ในรอบนี้ ไม่ควรมีข้อมูลใดเกี่ยวกับ Seed ถูกบันทึก

**C. เปิดเครื่องมือ**
1. เสียบแฟลชไดร์ฟตัวที่สอง แล้วเปิดในโปรแกรม **Files**
2. คัดลอก `BIP39-Generator.html` ไปไว้ใน Home → โฟลเดอร์ **Tor Browser** (หรือ **Downloads**) เพราะ Tor Browser ใน Tails ถูกจำกัดสิทธิ์ให้อ่านไฟล์ได้เฉพาะในโฟลเดอร์ Home
3. (ทางเลือก) เปิด **Terminal** พิมพ์ `cd ~/"Tor Browser"` แล้ว `sha256sum BIP39-Generator.html` เทียบค่า hash อีกครั้ง
4. เปิด **Tor Browser** เมื่อขึ้นว่า Tor ยังไม่พร้อม ให้เลือก **Start Tor Browser Offline**
5. กด **Ctrl+O** แล้วเลือกไฟล์
6. ดูว่าแถบทดสอบตัวเองเป็น **สีเขียว** ถ้าค้างที่ "กำลังทดสอบ…" ให้คลิกไอคอนโล่ ตั้ง **Security Level** เป็น **Standard** (เครื่องมือต้องใช้ JavaScript) แล้วโหลดหน้าใหม่

**D. สร้าง Seed**
1. เลือกประเภท Entropy, จำนวนคำ และโหมด
2. ทอย/โยน/จั่วจริง แล้วพิมพ์ผลทีละครั้ง ดูตัวนับจนขึ้น **✓**
3. อ่านขั้นที่ 1–6 แล้วจดคำลงกระดาษ/แผ่นเหล็ก **ตามลำดับพร้อมเลขกำกับ**
4. อ่านทวนสิ่งที่จดกับหน้าจอทีละคำ

**E. นำไปใช้และล้างหลักฐาน**
1. ถ้าจะนำเข้ากระเป๋าใน Tails รอบเดียวกัน (Electrum มีมาให้ ส่วน Sparrow ต้องติดตั้งเพิ่ม) ให้กด **📋 คัดลอก** → วาง → กด **🧹 ล้างคลิปบอร์ด** ทันที
2. **ไม่แนะนำ** ให้ลากเมาส์คลุมดำคำของ Seed รวมถึงคอลัมน์คำในขั้นที่ 5 (Linux จะเก็บไว้ในบัฟเฟอร์คลิกกลาง) **ห้าม** ถ่ายรูปหรือแคปหน้าจอ
3. กด **🗑 ล้างข้อมูล** ปิด Tor Browser แล้ว **Shut down** Tails ซึ่งจะล้าง RAM ตอนปิดเครื่อง

> 💡 ซ้อมทั้งขั้นตอนก่อน 1 รอบด้วยปุ่ม 🎲 แล้วทิ้ง Seed นั้นไป จากนั้นค่อยทำจริงด้วยความสุ่มจากวัตถุจริง

---

### 🔐 การตรวจสอบไฟล์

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
| **SHA-256** | `fee82d8031220e782244638862d875724a23475308d5ec88f8ccaacb2ecdf17e` |

* **Windows (เปิด PowerShell):** `Get-FileHash .\BIP39-Generator.html -Algorithm SHA256`
* **macOS / Linux / Tails OS (เปิด Terminal):** `sha256sum BIP39-Generator.html`

> ตั้งแต่ v1.0.1 ยกเลิกค่า MD5 เพราะ MD5 ถูกปลอมแปลงได้โดยเจตนา จึงให้ความมั่นใจที่ผิด ๆ

---

### ❓ แก้ปัญหาเบื้องต้น

| อาการ | วิธีแก้ |
|---|---|
| แถบทดสอบค้างที่ "กำลังทดสอบ…" | JavaScript ถูกปิด: ตั้ง Security Level ของ Tor Browser เป็น **Standard** หรือไฟล์ถูกแก้ไขจน CSP บล็อก ให้ดาวน์โหลดใหม่แล้วตรวจสอบ |
| แถบแดง "✗ ไม่ผ่าน" | ห้ามใช้ไฟล์นี้ ดาวน์โหลดใหม่และตรวจลายเซ็น |
| "Access to the file was denied" | คัดลอกไฟล์ไปไว้ใน Home → **Tor Browser** หรือ **Downloads** ก่อน แล้วเปิดด้วย Ctrl+O |
| แถบเหลืองเตือนเครือข่ายบน Tails | ตรวจว่าเปิด Offline Mode และถอดสายแล้ว บางเบราว์เซอร์รายงานว่า "ออนไลน์" ทั้งที่ไม่ใช่ ส่วนตัวเครื่องมือเชื่อมต่อเครือข่ายไม่ได้อยู่แล้วเพราะ CSP บล็อกไว้ |
| แถบแดง DEMO | คุณเปิดจากเว็บไซต์ ให้ใช้ไฟล์ที่ดาวน์โหลดมาเปิดแบบออฟไลน์ |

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
