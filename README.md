# AERON — Smart Climate Control (`v1.0.0-alpha.16`)

[🇹🇭 ภาษาไทย](#ภาษาไทย-thai) | [🇬🇧 English](#english)

> **รุ่นทดสอบ (Test Build):** `1.0.0-alpha.16` · สำหรับรถ BYD DiLink 3.0 (ทดสอบบน BYD Atto 3)  
> **ดาวน์โหลดเวอร์ชันล่าสุด (Download Latest):** [GitHub Releases](https://github.com/0xsacool/AERON-Releases/releases/latest)

---

## ภาษาไทย (Thai)

### ภาพรวม
**AERON** เป็นแอปควบคุมระบบปรับอากาศสำหรับหน้าจอรถ **BYD** ที่ออกแบบให้เปิดใช้งานได้รวดเร็ว สวยงาม และใช้งานสะดวกในชีวิตประจำวัน

- **หน้าต่างควบคุมแบบโปร่งแสง (Quick Popup):** เปิดซ้อนทับบนหน้าจอหลักหรือแผนที่นำทางได้ทันที และปิดเองอัตโนมัติเมื่อแตะพื้นที่ว่าง, ครบเวลาที่ตั้งไว้, เข้าเกียร์ถอย/เปิดกล้อง 360°, มีสายโทรเข้า หรือเมื่อดับหน้าจอ
- **สั่งงานแอร์ได้ครบจบในหน้าเดียว:** ปรับอุณหภูมิแยกฝั่งคนขับและผู้โดยสาร, แรงลม 1–7, `AUTO`, `A/C`, `TURBO`, `RECIRC`, ไล่ฝ้าหน้า (`FRONT`) / หลัง (`REAR`) รวมถึงสลับไปหน้าเต็มจอ (`Full View`) หรือหน้าแอร์เดิมของรถได้
- **แสดงค่าฝุ่น PM2.5:** ดูค่า PM2.5 ทั้งในรถและนอกรถได้ทันทีจากแถบด้านบน (เลือกเปิด/ปิดการแสดงผลได้ในหน้าตั้งค่า)
- **ควบคุมผ่านปุ่มพวงมาลัย:**
  - กดปุ่ม `MODE` บนพวงมาลัยเพื่อเปิด/ปิดหน้าต่างแอร์
  - หมุนลูกกลิ้งบนพวงมาลัยเพื่อปรับอุณหภูมิ (หรือเปลี่ยนเป็นปรับแรงลมได้ในหน้าตั้งค่า)
  - กดปุ่มเปลี่ยนเพลงก่อนหน้า (`PREV`) เพื่อลดแรงลม 1 ระดับ / กดถัดไป (`NEXT`) เพื่อเปิดพัดลมหรือเพิ่มแรงลม 1 ระดับ
  - เมื่อปิดหน้าต่างแอร์ ปุ่มควบคุมเพลง เสียง และกล้อง 360° จะกลับมาทำงานตามปกติทันที

---

### วิธีติดตั้งและเริ่มต้นใช้งาน
1. **ติดตั้งแอป:** ดาวน์โหลดไฟล์ `AERON-Climate-1.0.0-alpha.16-release.apk` แล้วเปิดติดตั้งบนหน้าจอรถ *(หากเคยติดตั้งเวอร์ชันทดสอบก่อนหน้านี้แล้วลงทับไม่ได้ ให้ลบตัวเก่าออกก่อน)*
2. **ตั้งค่าครั้งแรก:** เปิดแอป AERON แล้วทำตามขั้นตอนแนะนำบนหน้าจอ และกดอนุญาตสิทธิ์ตามที่ระบบแจ้งจนสถานะขึ้นพร้อมใช้งาน
3. **เปิดใช้งานปุ่มพวงมาลัย (ถ้าต้องการ):** เข้า **ตั้งค่า AERON** → เปิดใช้งานหัวข้อ **ควบคุมผ่านปุ่มพวงมาลัย**
4. **ปรับแต่งตามสไตล์คุณ:**
   - เลือกรูปแบบการเปิดแอปเริ่มต้น (**Quick Popup** หรือ **Full Control**)
   - เลือกธีมสี (`AERON Signature`, `Night`, `Day`, `Auto`), ความโปร่งใส (50–100%), เวลาปิดอัตโนมัติ, ฝั่งพวงมาลัย (`RHD` / `LHD`) และการแสดงค่า `PM2.5`
   - สามารถตรวจเช็กและอัปเดตเวอร์ชันใหม่ได้โดยตรงจากในหน้า **ตั้งค่า AERON → อัปเดตแอป**

---

### การแก้ปัญหาเบื้องต้น
- **เปิดหน้าต่างแอร์แล้วยังไม่เชื่อมต่อ:** เข้าไปที่หน้าตั้งค่าเริ่มต้นแล้วกดเชื่อมต่อใหม่อีกครั้ง
- **ปุ่มพวงมาลัยไม่ตอบสนอง:** เข้า **ตั้งค่า AERON** แล้วกดเปิดใช้งานปุ่มพวงมาลัยใหม่อีกครั้ง
- **ต้องการแจ้งปัญหา:** เข้าหน้า **Diagnostics** ในแอปเพื่อคัดลอกข้อมูลส่งให้ผู้พัฒนาตรวจสอบ

---

## English

### Overview
**AERON** is a clean, responsive climate control app designed for **BYD** head units, making everyday A/C adjustments fast and effortless.

- **Translucent Quick Popup:** Opens smoothly over your home screen or navigation map, and automatically closes when tapping outside, after your chosen timer, when shifting into Reverse / 360° camera, during a phone call, or when the screen turns off.
- **Complete Climate Controls:** Independent Driver & Passenger temperature controls, Fan speed 1–7, `AUTO`, `A/C`, `TURBO`, `RECIRC`, `FRONT` / `REAR` defrost, plus quick switching to `Full View` or the original vehicle climate screen.
- **Live PM2.5 Display:** View indoor and outdoor PM2.5 readings right in the top bar (can be shown or hidden in Settings).
- **Steering Wheel Controls:**
  - Press `MODE` on the steering wheel to open or close the climate popup.
  - Scroll the steering wheel roller to adjust temperature (or fan speed, configurable in Settings).
  - Press `PREV` to lower fan speed by 1 step, or `NEXT` to start/increase fan speed by 1 step.
  - Closing the popup immediately restores normal music, volume, and 360° camera button behavior.

---

### Installation & Getting Started
1. **Install the App:** Download `AERON-Climate-1.0.0-alpha.16-release.apk` and install it on your vehicle head unit. *(If updating from an older incompatible test build, uninstall the previous version first.)*
2. **First-Time Setup:** Open AERON and follow the on-screen setup prompts, granting any requested permissions until the status shows ready.
3. **Enable Steering Wheel Controls (Optional):** Open **AERON Settings** and enable the steering wheel control option.
4. **Customize Your Experience:**
   - Choose your default launch view (**Quick Popup** or **Full Control**).
   - Pick your preferred theme (`AERON Signature`, `Night`, `Day`, `Auto`), popup transparency (50–100%), auto-close timer, `RHD` / `LHD` layout, and `PM2.5` badge visibility.
   - Check for and install future updates directly inside **Settings → App Update**.

---

### Troubleshooting
- **Climate controls not connected:** Open the setup screen from Settings and tap reconnect.
- **Steering wheel buttons not responding:** Open **AERON Settings** and re-enable the steering wheel control option.
- **Reporting an issue:** Open **Diagnostics** in the app to copy a report for troubleshooting.

---

### Verification
- **File:** `AERON-Climate-1.0.0-alpha.16-release.apk`
- **APK SHA-256:** `23FA50610885D9BEE2E3508B73FF942AD4DE2F82FF22D13D2BD3969BA2178790`
