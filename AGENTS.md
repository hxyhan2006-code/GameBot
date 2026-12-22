# Universal Game Bot — Agent Rules

แอป Android (Kotlin, ไม่มีเซิร์ฟเวอร์) ของ Han สำหรับทดลองวงจร **Screen Capture → Vision → Decision → Gesture** บนเกมทดสอบภายในแอปเท่านั้น (4 โปรไฟล์: Green Dot, Bullseye, Swipe Ball, Football Training) · ทดสอบบนเครื่องจริง Xiaomi 15T Pro (HyperOS / Android 16) · Build และปล่อย APK อัตโนมัติผ่าน GitHub Actions (`build-apk.yml`) · **repo นี้แยกจากโปรเจกต์อื่นของ Han ห้ามแก้ repo อื่นจากงานนี้โดยไม่ถามก่อน**

## วิธีสื่อสารกับ Han และหลักรายงานความจริง
- ตอบเป็น **ภาษาไทย** เสมอ สั้น กระชับ เป็นกันเอง อ่านบนมือถือได้ เลี่ยงศัพท์เทคนิค (ถ้าจำเป็นให้อธิบายคำง่ายในประโยคเดียวกัน ยกเว้นโค้ด ชื่อไฟล์ และชื่อเทคนิค) · ใช้สรรพนาม `they/them` หากพูดถึง Han หรือบุคคลที่ไม่ทราบเพศ
- ถ้า Han ถามความเห็น/ขอคำแนะนำ/บอก "คุยกันก่อน" → **ตอบก่อน ห้ามแก้ไฟล์** จนกว่าจะสั่งทำ · เสนอทางเดียวที่แนะนำพร้อมข้อเสีย และถามเฉพาะจุดที่ตัดสินใจแทนไม่ได้ (ไม่เกิน 2–3 ข้อ)
- งานเล็กชัดเจนทำได้เลย · งานใหญ่/เสี่ยง/ตีความได้หลายแบบให้ถามก่อน · งานที่หน้าตาหรือข้อความเป็นหัวใจ ทำตัวอย่าง 3–6 แบบให้เลือกก่อน · ของที่ Han บอกว่า "ชอบแล้ว" ห้ามแก้เอง และของที่สั่งตัดออกห้ามเอากลับมาโดยไม่ถาม
- **รายงานความจริงเสมอ**: สภาพแวดล้อมนี้ไม่มีมือถือจริง → ระบุให้ชัดทุกครั้งว่าอะไรทดสอบแล้ว (เช่น JVM unit tests / GitHub Actions build) และอะไรยังไม่ได้ทดสอบบนเครื่องจริง · ผลที่ Han เจอบนเครื่องจริงเชื่อถือได้กว่าเสมอ
- ห้ามทำให้สถานะ/ตัวเลขในแอปหลอกตา (ต้องสะท้อนผล Capture → Vision → Decision → Gesture จริง) · อย่าสรุปสาเหตุบั๊กก่อนมีหลักฐานจากโค้ดหรือ Debug Log
- เรื่องที่ใช้เงินจริง (API/บริการเสียเงิน) ต้องถามก่อนเสมอ ห้ามเดาราคา · สิ่งที่กระทบ Han (ต้องปิด/เปิด Accessibility ใหม่, อนุญาตจับหน้าจอใหม่, ติดตั้งทับ) บอกก่อนทำ
- จบงานสรุปสั้นเป็นไทย: **เสร็จหรือยัง** → Han จะเห็นอะไร → **สิ่งที่ Han ต้องทำเอง** → ข้อควรระวัง (ไม่ต้องทวนชื่อฟังก์ชัน/เลขบรรทัดถ้าไม่ถูกถาม)

## Tech Stack และโครงสร้างไฟล์สำคัญ
- **Stack**: 100% Kotlin (`2.0.21`), Android Gradle Plugin `8.7.3`, JDK 17, `minSdk = 29`, `compileSdk = 35`, `targetSdk = 35` · **ไม่มี runtime dependency ภายนอกหรือ AndroidX** (ใช้ Android Framework + Canvas ล้วน; dependency เดียวคือ `junit:4.13.2` สำหรับเทสต์) · ไม่มี `gradlew` ใน repo (CI ใช้ Gradle `8.10.2`) · ไม่มี XML layout (`res/layout/`)
- **Package / Version**: `com.example.universalgamebot` · `versionName` ใน `app/build.gradle.kts` (ปัจจุบัน `0.6.0`) · `versionCode` = `GITHUB_RUN_NUMBER` (fallback `1`)
- **Manifest & Permissions**: `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MEDIA_PROJECTION`, `POST_NOTIFICATIONS` · **ไม่มี `INTERNET`** · `res/xml/accessibility_service_config.xml` เปิด `canPerformGestures="true"` และ `canRetrieveWindowContent="true"`
- **ซอร์สหลัก (`app/src/main/java/com/example/universalgamebot/`, 43 ไฟล์)**:
  - *ระบบหลัก (ไม่รู้จักเกมใด)*: `CaptureService.kt` (ท่อทั้งแบบ discrete และ continuous), `DecisionEngine.kt`, `GestureExecutor.kt`, `BotAccessibilityService.kt`, `BotState.kt` (`ArenaGate`), `EmergencyStop.kt`, `OverlayState.kt`, `CloudVision.kt` (interface ปิดอยู่)
  - *Vision*: `Detector.kt` (`VisionEngine`, `ModelDetector` interface), `ColorDetector.kt`, `TemplateDetector.kt` (grayscale SAD), `SampledFrame.kt`, `Model.kt`, `TargetArt.kt`
  - *โปรไฟล์เกม (`GameProfiles.all`)*: `GameProfile.kt`, `Strategy.kt`, `ProfileGreenDot.kt` (`green_dot`), `ProfileBullseye.kt` (`bullseye`), `ProfileSwipeBall.kt` (`swipe_ball`), `ProfileFootball.kt` (`football`)
  - *ควบคุมต่อเนื่อง & ฟุตบอล*: `ControlModel.kt`, `RealtimeEngine.kt`, `ContinuousGestureExecutor.kt` (`continueStroke` + multi-touch), `ControlGestureStats.kt`, `ControlInputStats.kt`, `ControlTestRunner.kt`, `FootballWorld.kt`, `FootballBrain.kt`, `FootballLayout.kt` (`FootballColors`, `FootballVision`, `PadLayout`), `FootballViews.kt`
  - *UI & i18n*: `ProfileSelectActivity.kt` (หน้าแรก: ป้ายสถานะ + แถบล่าง 4 แท็บ Profiles/Access/Report/Settings), `MainActivity.kt` (หน้าเกม: ปุ่มเริ่มเดียว → ตอนรันเป็น `EMERGENCY STOP` + `Stop bot` + สถิติสด, กดปุ่มลดเสียงหยุดฉุกเฉินได้), `Sheets.kt` (`BottomSheet`, `AccessibilitySheet`), `DetectionOverlayView.kt`, `DebugPanel.kt`, `UiKit.kt` (`Palette`, `IconView`), `LocaleHelper.kt`
  - *สถิติ & Log*: `ActionStats.kt`, `SessionStats.kt`, `StatsStore.kt` (`sessions.log`, `GroundTruth`), `DebugMonitor.kt`, `PerfMonitor.kt`, `ErrorLog.kt` (`files/errors.log`)
- **Resources (`app/src/main/res/`)**: `values/strings.xml` + `values-th/strings.xml` (77 คีย์ตรงกันทั้งสองภาษา), `xml/accessibility_service_config.xml`
- **Unit Tests (`app/src/test/java/com/example/universalgamebot/`, 9 ไฟล์)**: `VisionTest`, `DecisionEngineTest`, `StatsTest`, `SimulationTest`, `FootballWorldTest`, `RealtimeEngineTest`, `GestureStatsTest`, `FootballSimulationTest` และตัวช่วย `FootballRaster`

## กฎเหล็ก สไตล์โค้ด และข้อห้าม
### ความปลอดภัยและขอบเขต (ห้ามละเมิด)
- **คุมเฉพาะเกมทดสอบในแอปนี้เท่านั้น**: ห้ามทำให้ควบคุมแอปอื่นหรือเกมออนไลน์ · ห้ามลด/ลบการตรวจใน `ArenaGate`, `GestureExecutor`, `ContinuousGestureExecutor`, `EmergencyStop` (ต้องบล็อกเมื่อ `EmergencyStop.triggered`, `ArenaGate.info == null`, พิกัดนอก `arena.rect`, หรือ `activePackage()` ไม่ตรง `appPackage`)
- **ห้ามซ่อน `BotAccessibilityService` จากการตรวจของแอปการเงิน** (เช่น Dime บล็อกเมื่อเปิดบริการ — เป็นความปลอดภัยของบัญชี Han) · คงปุ่มปิดบริการ (`disableSelf()` หลังหยุด `CaptureService`) ใน `AccessibilitySheet` ไว้เสมอ
- **ห้ามเพิ่ม `INTERNET` / บันทึกหรืออัปโหลดภาพหน้าจอ / เปิด `CloudVisionPolicy.ENABLED_IN_THIS_BUILD`** โดยไม่ได้รับอนุญาตจาก Han · ห้ามใส่ความลับ (คีย์/โทเค็น/รหัสผ่าน) ในโค้ดหรือ commit
- **ห้ามเปลี่ยนหรือลบ `keystore/debug.keystore`** (ไม่งั้นติดตั้งอัปเดตทับเวอร์ชันเดิมไม่ได้ และ CI จะตรวจลายเซ็น SHA-256 ไม่ผ่าน)

### สถาปัตยกรรมและเงื่อนไขเทคนิค
- **แยกแกนจากเกม**: ห้ามใส่ตรรกะเฉพาะเกมในระบบหลัก · เพิ่มเกมใหม่ = เขียน `GameProfile` ใหม่ + เพิ่มใน `GameProfiles.all` + เพิ่มสตริง TH/EN (และตั้งไอคอนใน `ProfileSelectActivity.profileIcon` ถ้าต้องการ)
- **ไฟล์ Pure-JVM (ห้าม `import android.*`)** เพื่อให้รันเทสต์บน JVM ได้โดยไม่ต้องใช้เครื่อง: `Model`, `SampledFrame`, `Detector`, `ColorDetector`, `TemplateDetector`, `TargetArt`, `Strategy`, `DecisionEngine`, `ActionStats`, `SessionStats`, `ControlModel`, `RealtimeEngine`, `ControlGestureStats`, `ControlInputStats`, `FootballWorld`, `FootballBrain`, `FootballLayout`, `CloudVision`, `OverlayState`
- **สีสงวนของ Vision (ห้ามใช้ซ้ำกับ UI อื่นใน arena)**:
  - `Palette` (`UiKit.kt`): เขียวสด (`TARGET`), เหลือง (`BALL`), ฟ้า (`GOAL`) · กรอบ overlay ใช้สีม่วง `Palette.BOX` วาดห่างวัตถุ `5dp` (`DetectionOverlayView.kt`)
  - `FootballColors` (`FootballLayout.kt`): น้ำเงิน (นักเตะ), เหลือง (ลูกบอล), แดง (ผู้รักษาประตู), ฟ้า (ประตู), ม่วง (ฐานจอย), ส้ม (ปุ่มยิง), ชมพู (ปุ่มส่ง)
- **ขนาด arena ต้องคงที่ทุกสถานะ**: ห้ามเปลี่ยนความสูงแถบควบคุมล่าง (`190dp` ใน `MainActivity.kt`) ระหว่าง idle/running เพราะ Vision อ่านพิกเซลจากเฟรมจริง
- **Verify & Respawn**: `samePlacePx` ต้องเล็ก และเกมทดสอบ (`ProfileGreenDot`, `ProfileBullseye`, `ProfileSwipeBall` เทียบ `restX`/`restY`) ต้องเกิดเป้าใหม่ห่างจุดเดิม ≥ 1.2× ขนาดเป้าเพื่อกัน `MISSED_TARGET` หลอก
- **กฎควบคุมต่อเนื่อง / ฟุตบอล (บทเรียน HyperOS)**:
  - ห้ามยิงในคำสั่งที่เพิ่งวางนิ้วจอย (`stickHeld` ต้องเป็น `true` ใน `FootballBrain`)
  - gesture ที่ถูกระบบยกเลิกต้องไม่นับเป็นยิงพลาดและห้ามตัด streak (`RealtimeEngine`)
  - กติกานับประตูจากภาพต้องตรงเกม: จุดกึ่งกลางบอลข้าม `goal.box.left` ภายในช่วงปากประตู `top..bottom`
  - ความเร็วผู้รักษาประตูใช้มัธยฐานที่เรียนรู้ × ทิศล่าสุด · การกดปุ่มพร้อมลากจอยบน HyperOS มักล้มที่ `0 ms` จึงใช้ตัวปรับหน่วงอัตโนมัติ `0/35/70 ms` (`ControlGestureStats` — ปัจจุบันรีเซ็ตทุกรอบ งานค้างที่เสนอไว้คือจำค่าที่เรียนรู้ข้ามรอบ)
  - ปิด `VirtualDisplay`/`ImageReader`/`MediaProjection` บนเธรด `BotVision` (`CaptureService.onDestroy`) และไม่ log error "MediaProjection stopped by system" เมื่อหยุดปกติ · `FootballFieldView` จำกัดเฟรมวาดที่ ~60 fps (`postInvalidateDelayed(15)`)

### สไตล์ UI และวินัยการเขียนโค้ด
- **สองภาษาเสมอ**: ทุกข้อความบนหน้าจอต้องเพิ่มคู่กันใน `values/strings.xml` และ `values-th/strings.xml` (แผง Debug ใช้ภาษาอังกฤษเทคนิคได้) · หลังเปลี่ยนสิทธิ์ใน `accessibility_service_config.xml` ต้องแจ้ง Han ปิด/เปิด Accessibility ใหม่
- **UI**: ธีมมืด เรียบ นิ่ง ไม่กระโดด ปุ่มสูง ≥ 44dp · **ห้ามใช้ `✓` / `✗`** (ใช้คำ เช่น "สำเร็จ"/"ล้มเหลว") · **ห้ามใช้อีโมจิเป็นไอคอน** (วาดเองใน `IconView` ของ `UiKit.kt`) · ใช้ `BottomSheet` เองแทน dialog ระบบที่รก
- **วิธีเขียนโค้ด**: grep หาของเดิมก่อนแก้ (ไม่เขียนซ้อน) · แก้ที่ต้นตอไม่ใช้ handler/loop ปะท้าย และลบ workaround เก่า · บั๊กเดิมแก้ 2 ครั้งไม่หายให้หยุดและเสนอ refactor · แก้น้อยที่สุดตามขอบเขตงาน · เตือน Han เมื่อไฟล์เกิน ~600 บรรทัดก่อนแยก · Log error ผ่าน `DebugMonitor`/`ErrorLog` · ห้ามข้าม/ปิด/ลบเทสต์
- **Review งานเสี่ยงก่อน push**: หากแตะ `ArenaGate`/ระบบความปลอดภัย, `keystore/`, `.github/workflows/`, หรือลบ/ย้ายของที่ย้อนยาก ให้ตรวจ `git diff` ด้วยบริบทใหม่แบบอิสระ (ส่งเฉพาะ diff + หน้าที่ + คำถาม "จะพังหรือหลุดขอบเขตตรงไหน" โดยไม่ชี้นำ) แล้วเช็กกับโค้ดจริงก่อนแก้ตาม

## วิธีรัน ทดสอบ และ Workflow การปล่อยงาน
- **รัน Unit Tests (JVM)**: `gradle testDebugUnitTest --no-daemon`
- **Build Debug APK**: `gradle assembleDebug --no-daemon` (ผลลัพธ์: `app/build/outputs/apk/debug/app-debug.apk` เซ็นด้วย `keystore/debug.keystore`)
- **CI / Release (`.github/workflows/build-apk.yml`)**: รันด้วย `workflow_dispatch` (เลือก branch ได้) และรันอัตโนมัติทุกครั้งที่ **push เข้า `main`** → รัน unit tests → build APK → ตรวจลายเซ็น SHA-256 เทียบ `keystore/debug.keystore` → อัปโหลด artifact `app-debug-apk` → สร้าง GitHub Release `build-<run_number>` ทันที
- **เกณฑ์คุณภาพ**: โปรไฟล์ Tap/Swipe `verified >= 95%` จาก `>= 100` action (เปิดในแท็บ Settings `limit100`) ตรง `GroundTruth` · ฟุตบอลทำประตูติดกัน 10 ครั้งทุก seed ใน `FootballSimulationTest` และตรง `GroundTruth` · ใช้ปุ่ม "ทดสอบ Gesture" เพื่อแยกปัญหา Vision กับ Accessibility
- **การเพิ่มเวอร์ชัน**: เมื่อปล่อยเวอร์ชันแอปใหม่ ให้เพิ่ม `versionName` ใน `app/build.gradle.kts` + อัปเดต `README.md` (`versionCode` เพิ่มเองตามเลขรอบ Actions) · แก้เฉพาะเอกสารไม่ต้องเพิ่มเวอร์ชัน
- **Git**:
  - Push ขึ้น branch ของงานก่อนเสมอ · **push เข้า `main` เฉพาะเมื่อ Han สั่ง** (เพราะจะสร้าง Release ทันที) · ห้ามสร้าง Pull Request ถ้า Han ไม่ได้ขอ
  - บรรทัดแรกของ commit เป็นภาษาไทยสั้นที่คนไม่ใช่สายเทคนิคเข้าใจ รายละเอียดเทคนิคใส่ด้านล่าง
  - คำสั่ง **"ย้อน"** = `git revert` commit ล่าสุดแล้ว push (**ห้าม `git reset` หรือ force push**) · จุดย้อนกลับที่มีบน remote: `stable/v0.5.1` (`build-14`), `stable/v0.4.2` (`build-11`)
  - หลังปล่อย APK รายงาน: เลข build/เวอร์ชัน → เปลี่ยนอะไร → ทดสอบแล้ว/ยังไม่ได้ทดสอบ → ขั้นตอนลองบนมือถือ + ค่าที่ควรดูใน Debug → ย้อนได้ด้วยคำว่า "ย้อน"
