# AERON — Intelligent Climate Control (`v1.0.0-alpha.16`)

[🇹🇭 ภาษาไทย](#ภาษาไทย-thai) | [🇬🇧 English](#english)

> **Pre-release / Test Build:** `1.0.0-alpha.16` (`versionCode = 16`) · Package ID: `cc.room411.aeron`  
> **Target Environment:** BYD DiLink 3.0 (Android 10 / API 29, tested on BYD Atto 3)  
> **Download Latest APK:** [GitHub Releases](https://github.com/0xsacool/AERON-Releases/releases/latest)

---

## ภาษาไทย (Thai)

### ภาพรวม (Overview)
**AERON** เป็นแอปควบคุมระบบปรับอากาศสำหรับจอรถ **BYD DiLink 3.0** ที่ออกแบบให้ทำงานลื่นไหล ไม่กินทรัพยากร และไม่พึ่งพา Accessibility Service หรือ Overlay Permission (`SYSTEM_ALERT_WINDOW`)

- **Quick Popup แบบโปร่งแสง:** เปิดซ้อนบน Launcher หรือ Google Maps ได้ทันที ปิดอัตโนมัติเมื่อแตะด้านนอก, ครบเวลาที่ตั้งไว้, เข้าเกียร์ถอย/กล้อง 360°, มีสายเข้า หรือดับหน้าจอ
- **ควบคุมครบจบในหน้าเดียว:** แยกอุณหภูมิฝั่งคนขับ/ผู้โดยสาร, แรงลม 1–7, `AUTO`, `A/C`, `TURBO`, `RECIRC`, ไล่ฝ้าหน้า (`FRONT`) / หลัง (`REAR`), สลับไปหน้า Full View หรือหน้าแอร์เดิมของรถได้
- **แสดงค่า PM2.5 ในรถ / นอกรถ:** แสดงผลแบบเรียลไทม์ที่แถบด้านบน (เปิด/ปิดได้ใน Settings)
- **Native CarBridge (ปุ่มพวงมาลัย — ไม่ใช้ Accessibility):**
  - กดปุ่ม `MODE` บนพวงมาลัยเพื่อเปิด/ปิด Quick Popup
  - หมุนลูกกลิ้งบนพวงมาลัยเพื่อปรับอุณหภูมิ (หรือแรงลมตามที่ตั้งค่า)
  - กด `PREV` ลดแรงลม 1 ขั้น / `NEXT` เปิดพัดลมหรือเพิ่มแรงลม 1 ขั้น
  - เมื่อปิด Popup ระบบจะคืนปุ่มเพลง, เสียง และกล้อง 360° ให้ทันที
- **Instant Auto-Heal:** กู้คืนการเชื่อมต่ออัตโนมัติเมื่อเปิดหน้าจอหรือตื่นจาก Sleep

---

### ข้อกำหนดก่อนติดตั้ง (Requirements)
1. รถ **BYD (DiLink 3.0 / Android 10)** ที่เปิด **USB Debugging / Local ADB (`127.0.0.1:5555`)** ไว้แล้ว
2. ไฟล์ `AERON-Climate-1.0.0-alpha.16-release.apk`

---

### วิธีติดตั้งและใช้งานครั้งแรก (Installation & First-Run Setup)
1. **ติดตั้ง APK:** เปิดไฟล์ `AERON-Climate-1.0.0-alpha.16-release.apk` บนจอรถเพื่อติดตั้ง (หากเคยติดตั้งเวอร์ชันทดลองที่ sign ด้วย key อื่นมาก่อน ให้ถอนการติดตั้งตัวเก่าออกก่อน)
2. **เปิดแอป AERON ครั้งแรก (Initial Setup):**
   - แอปจะเปิดหน้า **Initial Setup** เพื่อตรวจสอบความพร้อม 8 รายการและสร้าง RSA Key เฉพาะของแอป
   - แตะปุ่มขอสิทธิ์ **Local ADB** แล้วกด **Allow / อนุญาต (Always allow from this computer)** เมื่อหน้าต่าง ADB Authorization เด้งขึ้นมา
   - เมื่อสถานะขึ้น **Ready / เชื่อมต่อระบบแอร์สำเร็จ** แตะเข้าสู่หน้าควบคุมแอร์ได้ทันที
3. **เปิดใช้ปุ่มพวงมาลัย (ถ้าต้องการ — CarBridge):**
   - เข้าไปที่ **ตั้งค่า AERON (Settings)** → หัวข้อ **Native CarBridge**
   - กด **เปิด CarBridge (Local ADB)** (หากเปิดแล้ว ระบบจะจำค่าและเริ่มทำงานเบื้องหลังให้อัตโนมัติหลังสตาร์ตรถหรือตื่นจาก Sleep)
4. **ตั้งค่าเสริมที่แนะนำ:**
   - **Launch Mode:** เลือกว่าแตะไอคอน AERON แล้วให้เปิด **Quick Popup** หรือ **Full Control**
   - **Theme & Layout:** เลือกธีม (`AERON Signature`, `Night`, `Day`, `Auto`), ความโปร่งแสง (50–100%), เวลาปิดอัตโนมัติ, ฝั่งพวงมาลัย (`RHD` / `LHD`), และการแสดงผล `PM2.5`
   - **Usage Access (ไม่บังคับ):** เปิดสิทธิ์ Usage Access ให้ AERON เพื่อให้ Popup ปิดอัตโนมัติทันทีเมื่อเข้าเกียร์ถอยหรือเปิดกล้อง 360°
   - **อัปเดตเวอร์ชันใหม่ในแอป (In-App GitHub Update):** เข้า **ตั้งค่า AERON → อัปเดตแอป (GitHub Releases)** กด **เช็กอัปเดต** เพื่อตรวจสอบและดาวน์โหลดติดตั้งเวอร์ชันใหม่ได้ทันที (หากติดตั้งครั้งแรกจากในแอป ให้กดอนุญาต `Install unknown apps` สำหรับ AERON)

---

### การแก้ปัญหาเบื้องต้น (Troubleshooting)
- **ขึ้นสถานะ `Authorization Required`:** ตรวจสอบว่าเปิด USB Debugging บน DiLink แล้ว และกด `Pair / Connect` ในหน้า Initial Setup เพื่อกดอนุญาต popup ADB บนหน้าจอ
- **ปุ่ม `MODE` พวงมาลัยไม่เปิด Popup:** เข้า **Settings → Native CarBridge** กด **เช็กสถานะ** หรือกด **เปิด CarBridge (Local ADB)** ใหม่อีกครั้ง
- **ส่งข้อมูลช่วยตรวจสอบบั๊ก:** เข้าหน้า **Diagnostics** (จาก Initial Setup หรือ Settings) แล้วกดคัดลอกรายงาน (ข้อมูลถูกตัดคีย์ลับออกแล้ว ปลอดภัยต่อการแชร์)

---

## English

### Overview
**AERON** is a standalone native automotive climate control app built for **BYD DiLink 3.0** head units. It is engineered for instant responsiveness and low resource usage without requiring `AccessibilityService` or overlay (`SYSTEM_ALERT_WINDOW`) permissions.

- **Translucent Quick Popup:** Opens cleanly over your Launcher or Google Maps, and automatically dismisses on outside tap, inactivity timeout, Reverse/360° camera, active phone call, or screen off.
- **Full Climate Controls:** Independent Driver & Passenger temperature rollers, Fan speed 1–7, `AUTO`, `A/C`, `TURBO`, `RECIRC`, `FRONT` / `REAR` defrost, plus quick switch to `Full View` or OEM Climate.
- **Real-Time PM2.5 Badge:** Displays indoor and outdoor PM2.5 readings in the top bar (can be toggled in Settings).
- **Native CarBridge (Steering Wheel Controls — Zero Accessibility):**
  - Press `MODE` on the steering wheel to toggle the Quick Popup.
  - Scroll the steering wheel roller to adjust temperature (or fan speed, configurable in Settings).
  - Press `PREV` to decrease fan speed by 1 step, or `NEXT` to start/increase fan speed by 1 step.
  - Closing the popup immediately restores normal music, volume, and 360° camera controls.
- **Instant Auto-Heal:** Automatically recovers connection when opening the UI or waking from vehicle sleep.

---

### Requirements
1. **BYD Head Unit (DiLink 3.0 / Android 10)** with **USB Debugging / Local ADB (`127.0.0.1:5555`)** enabled.
2. `AERON-Climate-1.0.0-alpha.16-release.apk`

---

### Installation & First-Run Setup
1. **Install the APK:** Sideload `AERON-Climate-1.0.0-alpha.16-release.apk` on your head unit. *(If you previously installed a build signed with a different key, uninstall the old build first.)*
2. **First Launch (Initial Setup):**
   - On first launch, **Initial Setup** runs an 8-point readiness check and generates AERON's own local RSA keypair.
   - Tap the ADB pairing/connect button and select **Always allow** when the Android ADB authorization prompt appears.
   - Once the status shows **Ready**, tap to enter the climate control UI.
3. **Enable Steering Wheel Controls (Optional — Native CarBridge):**
   - Open **AERON Settings** → **Native CarBridge**.
   - Tap **Start CarBridge (Local ADB)**. Once enabled, AERON remembers your preference and auto-starts CarBridge in the background after vehicle start or wake from sleep.
4. **Recommended Settings:**
   - **Launch Mode:** Choose between **Quick Popup** or **Full Control** when tapping the AERON icon.
   - **Appearance & Layout:** Customize theme (`AERON Signature`, `Night`, `Day`, `Auto`), popup opacity (50–100%), auto-close timer, `RHD` / `LHD` layout, and `PM2.5` top badge.
   - **Usage Access (Optional):** Grant Usage Access if you want the popup to immediately auto-dismiss when Reverse or 360° camera opens.
   - **In-App Updates (GitHub Releases):** Open **Settings → App Update (GitHub Releases)** and tap **Check Update** to check, download, and install newer releases directly from GitHub (grant `Install unknown apps` if prompted on first update).

---

### Troubleshooting
- **`Authorization Required` status:** Ensure USB Debugging is enabled on DiLink, then tap Pair/Connect in Initial Setup and accept the ADB authorization dialog.
- **Steering wheel `MODE` does not open popup:** Open **Settings → Native CarBridge**, check status, and tap **Start CarBridge (Local ADB)**.
- **Sharing bug reports:** Open **Diagnostics** (from Initial Setup or Settings) to copy a sanitized diagnostic report (all private keys/secrets are excluded).

---

### Build & Verification Info
- **File:** `AERON-Climate-1.0.0-alpha.16-release.apk`
- **Package ID:** `cc.room411.aeron`
- **Version:** `1.0.0-alpha.16` (`versionCode = 16`)
- **APK SHA-256:** `23FA50610885D9BEE2E3508B73FF942AD4DE2F82FF22D13D2BD3969BA2178790`
- **Signing Certificate SHA-256:** `0383d82bdaae61f94b30d314564bcf2e0e0a6713a1053fb6863a017577b9c97d`
