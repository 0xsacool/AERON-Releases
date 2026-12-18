# AERON — Smart Climate Control (`v1.0.0-alpha.23`)

[🇹🇭 ภาษาไทย](#ภาษาไทย-thai) | [🇬🇧 English](#english) | [🐱 โดเนทค่าแมวเลีย](#สนับสนุนค่าขนมแมวเลีย-)

> **รุ่นทดสอบ (Test Build):** `1.0.0-alpha.23` · สำหรับรถ BYD DiLink 3.0 (ทดสอบบน BYD Atto 3)  
> **ดาวน์โหลดเวอร์ชันล่าสุด (Download Latest):** [GitHub Releases](https://github.com/0xsacool/AERON-Releases/releases/latest)

---

## ภาษาไทย (Thai)

### ภาพรวม
**AERON** เป็นแอปควบคุมระบบปรับอากาศและมุมกล้อง 360° จากปุ่มพวงมาลัยสำหรับหน้าจอรถ **BYD** ที่ออกแบบให้เปิดใช้งานได้รวดเร็ว สวยงาม และใช้งานสะดวกในชีวิตประจำวัน *(เปิดให้ใช้ฟรีทุกฟีเจอร์ ไม่มีโฆษณา)*

- **หน้าต่างควบคุมแบบโปร่งแสง (Quick Popup):** เปิดซ้อนทับบนหน้าจอหลักหรือแผนที่นำทางได้ทันที และปิดเองอัตโนมัติเมื่อแตะพื้นที่ว่าง, ครบเวลาที่ตั้งไว้, เข้าเกียร์ถอย (`R`) / เปิดกล้อง 360°, มีสายโทรเข้า หรือเมื่อดับหน้าจอ
- **สั่งงานแอร์ได้ครบจบในหน้าเดียว:** ปรับอุณหภูมิแยกฝั่งคนขับและผู้โดยสาร, แรงลม 1–7, `AUTO`, `A/C`, `TURBO`, `RECIRC`, ไล่ฝ้าหน้า (`FRONT`) / หลัง (`REAR`) รวมถึงสลับไปหน้าเต็มจอ (`Full View`) หรือหน้าแอร์เดิมของรถได้
- **แสดงค่าฝุ่น PM2.5:** ดูค่า PM2.5 ทั้งในรถและนอกรถได้ทันทีจากแถบด้านบน (เลือกเปิด/ปิดการแสดงผลได้ในหน้าตั้งค่า)
- **ควบคุมแอร์ผ่านปุ่มพวงมาลัย:**
  - กดปุ่ม `MODE` บนพวงมาลัยเพื่อเปิด/ปิดหน้าต่างแอร์ *(ระบบจะไม่เด้งหน้าต่างแอร์ขณะเข้าเกียร์ถอย, เปิดกล้อง 360° หรือปิดหน้าจอ)*
  - หมุนลูกกลิ้งบนพวงมาลัยเพื่อปรับอุณหภูมิ (หรือเปลี่ยนเป็นปรับแรงลมได้ในหน้าตั้งค่า)
  - กดปุ่มเปลี่ยนเพลงก่อนหน้า (`PREV`) เพื่อลดแรงลม 1 ระดับ / กดถัดไป (`NEXT`) เพื่อเปิดพัดลมหรือเพิ่มแรงลม 1 ระดับ
  - เมื่อปิดหน้าต่างแอร์ ปุ่มควบคุมเพลง เสียง และกล้อง 360° จะกลับมาทำงานตามปกติทันที
- **คุมมุมกล้อง 360° ด้วยปุ่มพวงมาลัย (เปิด/ปิดได้ในหน้าตั้งค่า):**
  - ทำงานเฉพาะตอนหน้าจอกล้อง 360° เปิดอยู่: กลิ้งขึ้น/ลง = กล้องหน้า/หลัง · ปุ่มก่อนหน้า/ถัดไป = กล้องซ้าย/ขวา
  - ปุ่มกล้อง 360° เดิมของรถใช้งานได้ตามปกติ และเมื่อปิดกล้องจะคืนปุ่มปรับเสียงและเปลี่ยนเพลงให้รถทันที

---

### วิธีติดตั้งและเริ่มต้นใช้งาน
1. **ติดตั้งแอป:** ดาวน์โหลดไฟล์ `AERON-Climate-1.0.0-alpha.23-release.apk` แล้วเปิดติดตั้งบนหน้าจอรถ *(ผู้ใช้เวอร์ชัน `alpha.21` ขึ้นไปสามารถกดอัปเดตจากในแอปได้ทันที)*
2. **ตั้งค่าครั้งแรก (3 ขั้นตอนง่ายๆ บนหน้าจอ):**
   - **ขั้นตอนที่ 1:** แตะเชื่อมต่อระบบแอร์ของรถ และกดอนุญาตสิทธิ์ตามที่หน้าจอรถแจ้ง
   - **ขั้นตอนที่ 2:** แตะเปิดใช้งานปุ่มพวงมาลัย (แอร์ + กล้อง 360°)
   - **ขั้นตอนที่ 3:** แตะ **"เปิดหน้าเริ่มอัตโนมัติ BYD"** แล้วอนุญาตให้ AERON เริ่มทำงานอัตโนมัติ เพื่อให้พร้อมใช้งานทุกครั้งที่สตาร์ตรถ
3. **ปรับแต่งตามสไตล์คุณ:**
   - เลือกรูปแบบการเปิดแอปเริ่มต้น (**Quick Popup** หรือ **Full Control**)
   - เปิด/ปิดฟีเจอร์คุมมุมกล้อง 360° และเลือกลูกกลิ้งปรับอุณหภูมิหรือแรงลมได้ตามต้องการ
   - เลือกธีมสี (`AERON Signature`, `Night`, `Day`, `Auto`), ความโปร่งใส (50–100%), เวลาปิดอัตโนมัติ, ฝั่งพวงมาลัย (`RHD` / `LHD`) และการแสดงค่า `PM2.5`
   - ตรวจเช็กและอัปเดตเวอร์ชันใหม่ได้โดยตรงจากหน้า **ตั้งค่า AERON → อัปเดตแอป**

---

### การแก้ปัญหาเบื้องต้น
- **สตาร์ตรถแล้วปุ่มพวงมาลัยไม่เริ่มทำงานเอง (โดยเฉพาะหลังอัปเดตแอป):** เข้า **ตั้งค่า AERON → เริ่มอัตโนมัติ (BYD)** แล้วแตะ **"เปิดหน้าเริ่มอัตโนมัติ BYD"** เพื่อเปิดสิทธิ์ให้ AERON อีกครั้ง
- **เปิดหน้าต่างแอร์แล้วยังไม่เชื่อมต่อ:** เข้า **ตั้งค่า AERON → เปิดหน้าตั้งค่าเชื่อมต่อรถใหม่** แล้วแตะเชื่อมต่ออีกครั้ง
- **ปุ่มพวงมาลัยไม่ตอบสนอง:** เข้า **ตั้งค่า AERON** แล้วแตะ **"เปิดใช้ปุ่มพวงมาลัย"** ใหม่อีกครั้ง
- **ต้องการแจ้งปัญหา:** แตะที่หัวข้อ **"เกี่ยวกับ AERON"** 5 ครั้งในหน้าตั้งค่า เพื่อเปิดหน้าข้อมูลสำหรับตรวจสอบ (Diagnostics)

---

### สนับสนุนค่าขนมแมวเลีย 🐱
**AERON** เปิดให้ใช้งานฟรีทุกฟีเจอร์ ไม่มีโฆษณา และไม่เก็บค่าใช้จ่าย  
หากถูกใจและอยากสมทบทุน **ค่าขนมแมวเลีย** ให้น้อง สามารถสแกน PromptPay QR ด้านล่างตามกำลังได้เลยครับ (รองรับทุกแอปธนาคารและ TrueMoney)

<table>
  <tr>
    <td align="center" valign="middle">
      <img src="assets/donate-cat.jpg" alt="น้องแมวรอขนมแมวเลีย" width="240" /><br />
      <b>ขอบคุณสำหรับค่าแมวเลียครับ 🐱</b>
    </td>
    <td align="center" valign="middle">
      <img src="assets/donate-qr.jpg" alt="PromptPay QR โดเนทค่าแมวเลีย" width="260" /><br />
      <sub>สแกนได้ทุกแอปธนาคารและ TrueMoney (ใส่ยอดตามกำลังครับ)</sub>
    </td>
  </tr>
</table>

---

## English

### Overview
**AERON** is a clean, responsive climate and 360° camera steering-wheel control app designed for **BYD** head units, making everyday adjustments fast and effortless. *(100% free, all features unlocked, no ads.)*

- **Translucent Quick Popup:** Opens smoothly over your home screen or navigation map, and automatically closes when tapping outside, after your chosen timer, when shifting into Reverse (`R`) / 360° camera, during a phone call, or when the screen turns off.
- **Complete Climate Controls:** Independent Driver & Passenger temperature controls, Fan speed 1–7, `AUTO`, `A/C`, `TURBO`, `RECIRC`, `FRONT` / `REAR` defrost, plus quick switching to `Full View` or the original vehicle climate screen.
- **Live PM2.5 Display:** View indoor and outdoor PM2.5 readings right in the top bar (can be shown or hidden in Settings).
- **Climate Steering Wheel Controls:**
  - Press `MODE` on the steering wheel to open or close the climate popup *(automatically blocked while in Reverse, during 360° camera view, or when the screen is off)*.
  - Scroll the steering wheel roller to adjust temperature (or fan speed, configurable in Settings).
  - Press `PREV` to lower fan speed by 1 step, or `NEXT` to start/increase fan speed by 1 step.
  - Closing the popup immediately restores normal music, volume, and 360° camera button behavior.
- **360° Camera Steering Wheel Controls (Toggleable in Settings):**
  - Active only while the 360° camera screen is open: scroll up/down = Front/Rear view · `PREV`/`NEXT` = Left/Right view.
  - The factory 360° camera button continues to work normally, and media/volume controls are restored immediately once the camera closes.

---

### Installation & Getting Started
1. **Install the App:** Download `AERON-Climate-1.0.0-alpha.23-release.apk` and install it on your vehicle head unit. *(Users on `alpha.21` or newer can update directly from inside the app.)*
2. **First-Time Setup (3 Simple Steps):**
   - **Step 1:** Tap to connect to the vehicle climate system and grant the prompt shown on screen.
   - **Step 2:** Tap to enable steering wheel controls (Climate + 360° Camera).
   - **Step 3:** Tap **"Open BYD Auto-Start"** and allow AERON to auto-start so it starts automatically whenever the vehicle boots.
3. **Customize Your Experience:**
   - Choose your default launch view (**Quick Popup** or **Full Control**).
   - Toggle 360° camera steering controls and choose whether the roller adjusts temperature or fan speed.
   - Pick your preferred theme (`AERON Signature`, `Night`, `Day`, `Auto`), popup transparency (50–100%), auto-close timer, `RHD` / `LHD` layout, and `PM2.5` badge visibility.
   - Check for and install future updates directly inside **Settings → App Update**.

---

### Troubleshooting
- **Steering controls do not auto-start after booting (especially after updating):** Open **AERON Settings → BYD Auto-Start** and tap the shortcut to re-enable auto-start permission for AERON.
- **Climate controls not connected:** Open the setup screen from Settings and tap reconnect.
- **Steering wheel buttons not responding:** Open **AERON Settings** and tap enable steering wheel controls again.
- **Reporting an issue:** Tap **About AERON** 5 times in Settings to reveal the Diagnostics screen.

---

### Support (Cat Treats 🐱)
AERON is completely free with all features unlocked. If you enjoy using it and would like to buy some cat treats for the developer's cat, voluntary PromptPay donations are welcome via the QR code above or inside **Settings → Support**.

---

### Verification
- **File:** `AERON-Climate-1.0.0-alpha.23-release.apk`
- **APK SHA-256:** `B3DA26218ACD7CF730978239D0895FD65C62582D532F36D45DE44AB8D40E4517`
