# Spec เฟส 1 — R-001 หมุนจอ 180° เฉพาะแนวนอน · R-002 ปุ่ม pause

ผู้เขียน spec: Coding Owner · 2026-12-04 · requirement: `Requirements.md` R-001, R-002
สถานะ spec: แก้ตาม Inspector ขั้น A รอบ 1 (6 ข้อ) รอบ 2–6 (ตารางท้ายไฟล์) — **นิ่งแล้ว** (Inspector ขั้น A รอบ 6: พร้อมให้เริ่ม เหลือ minor 1 ข้อ แก้แล้ว)

| Inspector A1 | คำตัดสินของ Coding Owner | แก้ที่ |
|---|---|---|
| 1 ชนิด `pageCat` ไม่ตรง signature | `pageCat` เปลี่ยนเป็น `uint8_t[]` | §2 |
| 2 บูตแล้ว `buildPages(nullptr)` เขียนทับหน้าที่กู้คืน | แยก "หน้าที่ผู้ใช้เลือก" (`selCat`) ออกจาก "หน้าที่แสดง" — `buildPages` ไม่แก้ `selCat` | §2 |
| 3 ความหมายของหน้าที่ค้างเมื่อหน้าหายชั่วคราว | หน้าที่ค้าง = หน้าที่ผู้ใช้เลือก หายชั่วคราวแสดงหน้าแรกแทน กลับมาเมื่อหน้านั้นมีข้อมูลอีก ไม่เขียน NVS | §2, §4.2 |
| 4 hit zone ลงไปถึง y 38 ทับเนื้อหา | ทุกปุ่ม y 0–29 (ดูรอบ 2 ข้อ 4) · x 200–206 ที่เคยเป็นธีมเปลี่ยนเป็น pause โดยตั้งใจ | §1.2 |
| 5 native test พิสูจน์การเชื่อม/NVS/สัมผัสไม่ได้ | แยกเกณฑ์: native (§5) กับตรวจบนบอร์ด (§6.2) | §6 |
| 6 การไม่ทับกันในแถบบนเป็นผลด้านภาพ | เพิ่มรายการตรวจภาพบนบอร์ดที่ 320 px | §6.2 |

## 0. ขอบเขต

| ผู้ทำ | ไฟล์ที่แก้ได้ |
|---|---|
| Writing Owner | `src/controls.h` (ใหม่), `src/controls.cpp` (ใหม่), `src/ui.h`, `src/ui.cpp`, `src/main.cpp`, `platformio.ini` (เพิ่ม env `native` ตาม §5 เท่านั้น), `README.md` (หัวข้อ Controls) |
| Test Author | `test/` เท่านั้น |

ห้ามแตะ: `src/model.*`, `src/logos.h`, `docs/PROTOCOL.md`, `tools/`, การวาด gauge (`drawGauge`, `computeLayout`, `drawCountdown`)
และห้ามเปลี่ยน protocol

## 1. โมดูลใหม่ `src/controls.h` / `src/controls.cpp`

ตรรกะล้วน **ห้าม include `Arduino.h`, `TFT_eSPI.h` หรือ header ของ ESP32** ใช้ได้เฉพาะ `<stdint.h>`
(เพื่อให้ `pio test -e native` คอมไพล์บน PC ได้) ทุกชื่ออยู่ใน global namespace ตามที่เขียนไว้ข้างล่าง

### 1.1 ทิศจอ (R-001)

```cpp
constexpr uint8_t ROTATION_LANDSCAPE_DEFAULT = 3;  // MADCTL 0xE8 แบบเดิม
uint8_t landscapeRotation(uint8_t saved);  // ค่าจาก NVS → ทิศที่ใช้จริง
uint8_t flipRotation(uint8_t current);     // ทิศถัดไปเมื่อผู้ใช้สั่งหมุน
```

| ฟังก์ชัน | อินพุต | ผล |
|---|---|---|
| `landscapeRotation` | 1 | 1 |
| | 3 | 3 |
| | 0, 2, หรือค่าอื่นทุกค่า (4–255) | 3 |
| `flipRotation` | 1 | 3 |
| | 3 | 1 |
| | ค่าอื่นทุกค่า | `flipRotation(landscapeRotation(x))` = 1 |

### 1.2 ปุ่มในแถบบน

แถบบนสูง `HEADER_H = 28` เรียงจากขวา: นาฬิกา, ⟳ หมุนจอ, ◐ ธีม, ⏸/▶ pause (ใหม่)

```cpp
constexpr int HEADER_H = 28;
constexpr int CLOCK_W = 36, BTN_W = 28, BTN_H = 22, BTN_GAP = 6, BTN_HIT_SLACK = 10;
constexpr int BODY_Y = HEADER_H + 2;  // เนื้อหาเริ่มที่ y 30 (ย้ายมาจาก ui.cpp)
constexpr int BTN_Y = (HEADER_H - BTN_H) / 2;  // = 3
constexpr int BTN_HIT_BELOW = 1;     // กดเลยขอบล่างแถบบนได้ถึง y 29 = BODY_Y - 1 ไม่ล้ำเนื้อหา
int rotateBtnX(int screenW);  // = screenW - 6 - CLOCK_W - 6 - BTN_W
int themeBtnX(int screenW);   // = rotateBtnX(screenW) - BTN_GAP - BTN_W
int pauseBtnX(int screenW);   // = themeBtnX(screenW)  - BTN_GAP - BTN_W

enum HeaderHit : uint8_t { HIT_NONE, HIT_PAUSE, HIT_THEME, HIT_ROTATE };
HeaderHit headerHit(int x, int y, int screenW);
```

กติกา `headerHit` (r = rotateBtnX, t = themeBtnX, p = pauseBtnX, g = BTN_GAP / 2 = 3, s = BTN_HIT_SLACK):

- ถ้า `y < 0` หรือ `y > HEADER_H + BTN_HIT_BELOW` (> 29) → `HIT_NONE`
- `r - g <= x <= r + BTN_W + s` → `HIT_ROTATE`
- `t - g <= x <  r - g` → `HIT_THEME`
- `p - s <= x <  t - g` → `HIT_PAUSE`
- อื่น ๆ → `HIT_NONE`

ค่าที่ W = 320: r = 244, t = 210, p = 176 → ROTATE x 241–282, THEME 207–240, PAUSE 166–206, ทุกปุ่ม y 0–29
ตั้งใจเปลี่ยนจากเดิมสองจุด: (ก) เดิมปุ่มหมุนจอและธีมกดได้ถึง y 38 ตอนนี้ถึง 29 — แตะ y 30 ขึ้นไป (เนื้อหา) เป็นการเปลี่ยนหน้าเสมอ
(ข) เดิมปุ่มธีมกดได้ตั้งแต่ x 200 ตอนนี้ช่วง 166–206 เป็นของปุ่ม pause

`ui.cpp` ต้องใช้ค่าคงที่และฟังก์ชันพิกัดจาก `controls.h` แทนค่าที่ประกาศซ้ำในไฟล์ (ลบ `btnX()`, `themeBtnX()`,
`CLOCK_W`, `BTN_*`, `HEADER_H`, `BODY_Y` เดิมใน `ui.cpp`) เพื่อให้พิกัดที่วาดกับพิกัดที่กดเป็นค่าเดียวกัน

### 1.3 การเปลี่ยนหน้า (R-002)

```cpp
constexpr uint32_t PAGE_ROTATE_MS = 10000;
bool shouldAutoTurn(bool paused, int pageCount, uint32_t msSinceLastTurn);
int pageIndexFor(const uint8_t* pageCats, int pageCount, uint8_t cat);
```

- `shouldAutoTurn` = `!paused && pageCount > 1 && msSinceLastTurn >= PAGE_ROTATE_MS`
- `pageIndexFor` คืน index แรก **ในช่วง `0 <= i < pageCount`** ที่ `pageCats[i] == cat`; ไม่พบ หรือ `pageCount <= 0` หรือ `pageCats == nullptr` → 0 (คำตัดสินจากคำถาม Test Author)

## 2. หน้าที่ผู้ใช้เลือก กับหน้าที่แสดง (`ui.cpp`)

ตอนนี้ `ui.cpp` จำ `page` เป็น index เมื่อหน้าเพิ่ม/หายระหว่างรอบ index เดิมจะชี้ไปหน้าอื่นเงียบ ๆ ซึ่งผิดกับ pause
ให้แยกสองค่า:

- `pageCat` เปลี่ยนชนิดเป็น `uint8_t pageCat[CAT_COUNT]` (ค่าของ enum `Category`: 0 Session, 1 Weekly, 2 Other)
  ที่ใช้ `pageCat[...]` เป็น `Category` ให้ cast `(Category)pageCat[i]`
- `uint8_t selCat` = **หน้าที่ผู้ใช้เลือก** ค่าเริ่ม 0 เปลี่ยนได้สองทางเท่านั้น: `uiNextPage()` และ `uiSelectCategory()`
- `page` = **หน้าที่แสดง** ทุก `buildPages` คำนวณ `page = pageIndexFor(pageCat, pageCount, selCat)` และ**ห้ามแก้ `selCat`**
  ผล: หน้าที่เลือกไม่มีข้อมูล (รวมตอนยังไม่มี snapshot) → แสดงหน้าแรก แต่ยังจำหน้าที่เลือกไว้ พอหน้านั้นมีข้อมูลอีกก็กลับไปแสดง
  กติกานี้ใช้ทั้งตอน pause และไม่ pause แต่ตอนไม่ pause การเปลี่ยนหน้าอัตโนมัติเรียก `uiNextPage()` ซึ่งเปลี่ยน `selCat`
  ตามปกติ การรับประกันว่า "กลับมาหน้าเดิม" จึงมีผลจริงเฉพาะตอน pause
- `uiNextPage()`: ถ้า `pageCount > 1` → `page = (page + 1) % pageCount`, `selCat = pageCat[page]` (เลื่อนจากหน้าที่แสดง)
  ถ้า `pageCount <= 1` ไม่ทำอะไร

API ใหม่ใน `ui.h`:

```cpp
uint8_t uiShownCategory();             // pageCat[page] — หน้าที่แสดงอยู่ตอนนี้
uint8_t uiSelectedCategory();          // selCat — หน้าที่ผู้ใช้เลือก
bool uiShowingData();                  // รอบวาดล่าสุดมี snapshot (st.snap != nullptr) — false ตั้งแต่บูตจนได้ snapshot แรก
void uiSelectCategory(uint8_t c);      // selCat = (c > 2 ? 0 : c); มีผลใน buildPages ครั้งถัดไป
void uiSetPaused(bool paused);         // ไอคอนในแถบบน; วาดแถบบนใหม่ในรอบถัดไป
bool uiPaused();
```

`uiHitRotateButton` และ `uiHitThemeButton` ให้ลบออก และเพิ่ม `HeaderHit uiHeaderHit(int x, int y)` ที่เรียก
`headerHit(x, y, W)` (ให้ `ui.h` include `controls.h`)

## 3. แถบบน (`drawHeader`)

- วาดปุ่ม pause ที่ `pauseBtnX(W)` ด้วยกรอบมนแบบเดียวกับปุ่มอื่น (`drawRoundRect(x, BTN_Y, BTN_W, BTN_H, 4, cc.hdrTrack)`)
- ไอคอน: ไม่ pause → สองแท่งแนวตั้ง (⏸) กว้างแท่งละ 3 px สูง 10 px ห่างกัน 4 px กึ่งกลางปุ่ม
  · pause อยู่ → สามเหลี่ยมชี้ขวา (▶) สูง 10 px กว้าง 9 px กึ่งกลางปุ่ม · สี `cc.hdrInk2`
- ข้อความ "waiting" / "no update Nm" / จุดบอกหน้า: กึ่งกลางระหว่างท้ายชื่อหน้ากับ `pauseBtnX(W)`
  พื้นที่ `room = pauseBtnX(W) - titleRight - 4` (เดิมใช้ปุ่มธีม) กติกาย่อข้อความคงเดิม
  ยกเว้นข้อความลิงก์ขาด (คำตัดสิน Reviewer1 ข้อ 1): ลองตามลำดับ `no update Nm` ฟอนต์ 2 → `stale Nm` ฟอนต์ 2 →
  `stale Nm` ฟอนต์ 1 ผ่าน `fitText` — หน่วย `m` ต้องไม่หายในกรณีที่ N ไม่เกิน 999
- `BTN_Y` ใช้จาก `controls.h` (§1.2)

## 4. `main.cpp`

### 4.1 ทิศจอ (R-001)

- `setup`: `applyRotation(landscapeRotation(prefs.getUChar("rot", ROTATION_LANDSCAPE_DEFAULT)))` — ไม่เขียนค่ากลับตอนบูต
- `rotateScreen()`: `applyRotation(flipRotation(rotation))` แล้ว `prefs.putUChar("rot", rotation)` และพิมพ์ `rotation N`
- ลบ `DEFAULT_ROTATION` ใน `main.cpp` (ใช้ `ROTATION_LANDSCAPE_DEFAULT`)
- การกดค้าง 2 วินาทียังเรียก `rotateScreen()` เหมือนเดิม
- `applyRotation` ไม่ต้องรับค่าแนวตั้งอีก แต่ไม่ต้อง assert

### 4.2 pause (R-002)

NVS namespace `aimonitor` คีย์ใหม่: `"pause"` (bool, ค่าเริ่ม false), `"pcat"` (uchar, ค่าเริ่ม 0)

- `setup` ก่อน `uiBegin()`: `uiSetPaused(prefs.getBool("pause", false))`
  และเฉพาะเมื่อ pause อยู่: `uiSelectCategory(prefs.getUChar("pcat", 0))`
  (ไม่ pause → บูตแล้วเริ่มหน้าแรกเหมือนเดิม)
- แตะสั้นแล้วปล่อย (ไม่ใช่กดค้าง): ใช้ `uiHeaderHit(pressX, pressY)`
  - `HIT_ROTATE` → `rotateScreen()`
  - `HIT_THEME` → สลับธีมและบันทึก `"light"` (เหมือนเดิม)
  - `HIT_PAUSE` → `uiSetPaused(!uiPaused())`, บันทึก `"pause"`; ถ้าเพิ่ง pause:
    1. ถ้า `uiShowingData()` → `uiSelectCategory(uiShownCategory())` (ค้างหน้าที่ผู้ใช้เห็นอยู่ตอนกด)
       ถ้ายังไม่มี snapshot (จอ waiting) → ไม่เปลี่ยน `selCat`
    2. **ทุกกรณี** บันทึก `"pcat"` = `uiSelectedCategory()` — ค่าใน NVS จึงตรงกับหน้าที่จะค้างจริงเสมอ
       (ระหว่าง waiting หลังบูตมาแบบ pause: `selCat` = `pcat` เดิม จึงบันทึกค่าเดิม · บูตมาแบบไม่ pause: `selCat` = 0 จึงค้าง Session);
    ถ้าเพิ่งเลิก pause ให้ `lastPageTurn = millis()` (หน้าถัดไปมาใน 10 วินาที ไม่ใช่ทันที)
  - `HIT_NONE` → จำ `before = uiShownCategory()`, `uiNextPage()`, `lastPageTurn = millis()`;
    ถ้า `uiPaused()` **และ** `uiShownCategory() != before` ให้บันทึก `"pcat"` = `uiShownCategory()`
    (มีหน้าเดียว แตะแล้วหน้าไม่เปลี่ยน → ไม่เขียน NVS หน้าที่จำไว้เดิมไม่หาย)
- เปลี่ยนหน้าอัตโนมัติ: แทนเงื่อนไขเดิมด้วย `shouldAutoTurn(uiPaused(), uiPageCount(), millis() - lastPageTurn)`
- ลบ `PAGE_ROTATE_MS` ใน `main.cpp` (ใช้จาก `controls.h`)
- เขียน NVS เฉพาะตอนผู้ใช้แตะตามรายการข้างบน ห้ามเขียนในลูปหรือตอนเปลี่ยนหน้าอัตโนมัติ (ถนอม flash)

## 5. เทสต์ (`pio test -e native`)

Writing Owner เพิ่มใน `platformio.ini` (ห้ามเปลี่ยน `default_envs` และ env `cyd2usb`):

```ini
[env:native]
platform = native
test_build_src = yes
build_src_filter = -<*> +<controls.cpp>
build_flags = -std=gnu++17
```

Test Author เขียนเทสต์ Unity ใน `test/test_controls/test_main.cpp` ครอบทุกแถวของตาราง §1.1, ขอบทุกด้านของช่วง x/y ใน §1.2
ที่ W = 320 (ค่าข้างในและข้างนอกขอบหนึ่ง px) และที่ W = 240, ทุกเงื่อนไขของ `shouldAutoTurn` รวมขอบ 9999/10000 ms,
และ `pageIndexFor` กรณีพบ/ไม่พบ/ซ้ำ/ว่าง/nullptr

คำสั่ง: `pio test -e native` (ต้องมี gcc ใน PATH)

## 6. เกณฑ์ที่ต้องผ่าน

### 6.1 ก่อนส่ง Integrator (ตรวจบน PC ได้)

- `pio run -e cyd2usb` build ผ่าน ไม่มี warning ใหม่ในไฟล์ที่แตะ
- `pio test -e native` ผ่านทุกเทสต์ — พิสูจน์ได้เฉพาะตรรกะใน `controls.cpp` (§1)
- ไม่มีชื่อ `uiHitRotateButton`/`uiHitThemeButton`/`btnX`/`DEFAULT_ROTATION`/`uiSetCurrentCategory` เหลือในโค้ด
- README หัวข้อ Controls: ⟳ = "Turn the screen upside down (180°, landscape only; remembered across power cycles)",
  แถวใหม่ ⏸ = "Hold the current page (▶ resumes; tapping elsewhere still turns the page; remembered across power cycles)",
  "Hold 2 s anywhere" = "Turn the screen upside down as well"; บรรทัด "Tap anywhere" คงเดิม

### 6.2 บนบอร์ดจริง (Integrator ทำหลังผู้ใช้อนุญาตให้ flash แล้วส่งให้ผู้ใช้ตรวจรับ)

native test พิสูจน์ข้อเหล่านี้ไม่ได้: การเชื่อมใน `main.cpp`/`ui.cpp`, NVS, พิกัดสัมผัสจริง และภาพบนจอ

| # | ขั้นตอน (ส่ง mock ด้วย `python tools/send_mock.py --port COM5`) | ผลที่ต้องเห็น | requirement |
|---|---|---|---|
| B1 | แตะ ⟳ สองครั้ง | ครั้งแรกจอกลับหัว ยังแนวนอน ครั้งที่สองกลับทิศเดิม serial พิมพ์ทิศใหม่สลับ `1`/`3` (เริ่มจากทิศ 3 → `rotation 1` แล้ว `rotation 3`; เริ่มจากทิศ 1 → กลับกัน) | R-001 |
| B2 | ในแต่ละทิศ แตะ ⏸, ◐, ⟳ และกลางจอ | แต่ละจุดได้ผลของปุ่มนั้นเท่านั้น | R-001, R-002 |
| B3 | กดค้าง 2 วินาที | เหมือนแตะ ⟳ | R-001 |
| B4 | ปิดเปิดบอร์ด (ทั้งสองทิศ) | ทิศเดิม | R-001 |
| B4a | flash firmware v0.2.0 (`dist/aimonitor-cyd-v0.2.0.bin` หรือ release) แตะ ⟳ จนเป็นแนวตั้ง (rot 0) แล้ว `pio run -t upload` firmware ใหม่ (upload ไม่ลบ NVS) | บูตเป็นแนวนอนทิศตั้งต้น (rot 3) | R-001 |
| B4b | ทำแบบ B4a แต่หยุดที่แนวตั้งอีกทิศ (rot 2) | บูตเป็นแนวนอนทิศตั้งต้น (rot 3) | R-001 |
| B5 | แตะ ⏸ รอ 30 วินาที | หน้าไม่เปลี่ยน ไอคอนเป็น ▶; แตะ ▶ แล้วหน้าเปลี่ยนเองภายใน 10 วินาที | R-002 |
| B6 | ระหว่าง pause แตะกลางจอ | ไปหน้าถัดไปแล้วค้าง | R-002 |
| B7 | pause ที่หน้า Weekly แล้วปิดเปิดบอร์ด ส่ง mock | หลังได้ข้อมูลแสดงหน้า Weekly และยัง ▶ | R-002 |
| B7a | ต่อจาก B7: ปิดเปิดบอร์ด ก่อนส่ง mock แตะ ▶ แล้วแตะ ⏸ อีกครั้ง แล้วจึงส่ง mock | แสดงหน้า Weekly (หน้าที่ค้างไว้ไม่ถูกเขียนทับระหว่าง waiting) | R-002 |
| B7b | เลิก pause ปิดเปิดบอร์ด ก่อนส่ง mock แตะ ⏸ แล้วส่ง mock; จากนั้นปิดเปิดบอร์ดอีกครั้งแล้วส่ง mock | ทั้งสองรอบค้างหน้า Session (หน้าแรก) และเป็น ▶ | R-002 |
| B8a | แตะ ▶ ให้เลิก pause ก่อน แล้วบูตโดยยังไม่ส่ง mock | แถบบน: `AIMonitor`, `waiting`, ⏸ ◐ ⟳ ไม่ทับกัน (ยังไม่มีนาฬิกาและจุด) | R-002 |
| B8b | ส่ง mock (หน้า Session และ Weekly) ดูทั้งสองหน้า | แถบบน: ชื่อหน้า, จุดบอกหน้า 2 จุด, ⏸ ◐ ⟳, นาฬิกา ไม่ทับกัน | R-002 |
| B8c | หยุดส่ง mock เกิน 3 นาที ดูทั้งสองหน้า | แถบบน: ชื่อหน้า, `no update Nm` (ไม่มีจุด), ⏸ ◐ ⟳, นาฬิกา ไม่ทับกัน | R-002 |

ข้อ B1–B8 Integrator ทำได้เท่าที่ไม่ต้องแตะจอ (build, flash, ส่ง mock, อ่าน serial) ส่วนที่ต้องแตะและดูภาพ ผู้ใช้เป็นผู้ตรวจ

## 7. ไม่อยู่ในเฟสนี้

รูปแบบแถบ (R-003), การเปลี่ยน protocol, การลบโค้ดเลย์เอาต์แนวตั้ง, การ flash ลงบอร์ด (Integrator ทำเมื่อผู้ใช้อนุญาต)

### Inspector ขั้น A รอบ 2 — คำตัดสินของ Coding Owner

| # | ปัญหา | คำตัดสิน | แก้ที่ |
|---|---|---|---|
| 3 | หน้าเดียว แตะแล้ว `pcat` ถูกเขียนเป็นหน้าแรก | เขียน `pcat` เฉพาะเมื่อหน้าที่แสดงเปลี่ยนจริง | §4.2 |
| 4 | เขตปุ่ม y 30–32 ล้ำเนื้อหา | ขอบล่างเขตปุ่ม = y 29 (`BODY_Y - 1`) | §1.2 |
| 5 | ไม่มีกรณี NVS เดิมเป็นแนวตั้ง | เพิ่ม B4a/B4b | §6.2 |
| 6 | B8 ทำตามไม่ได้ | แยก B8a/B8b/B8c ตามสถานะ | §6.2 |

### Inspector ขั้น A รอบ 3 — คำตัดสินของ Coding Owner

| # | ปัญหา | คำตัดสิน | แก้ที่ |
|---|---|---|---|
| 1 | กด pause ระหว่าง waiting เขียน `pcat` ทับด้วยหน้าสำรอง | ไม่มี snapshot → กด pause ไม่เปลี่ยน**ค่า** `selCat` (`uiShowingData()`) · การบันทึก `pcat` ให้ยึดคำตัดสินรอบ 4 ข้อ 1 · เพิ่ม B7a | §2, §4.2, §6.2 |
| 2 | ขอบเขตการจำหน้าที่หายชั่วคราว | ระบุว่ามีผลจริงตอน pause | §2 |
| 3 | B8a คาด ⏸ แต่ NVS ยัง pause | ให้เลิก pause ก่อน B8a | §6.2 |

### Inspector ขั้น A รอบ 4 — คำตัดสินของ Coding Owner

| # | ปัญหา | คำตัดสิน | แก้ที่ |
|---|---|---|---|
| 1 | เริ่ม pause ระหว่าง waiting หลังบูตแบบไม่ pause → NVS กับหน้าที่ค้างไม่ตรงกัน | ตอนเริ่ม pause บันทึก `pcat` = `selCat` ทุกครั้ง · เพิ่ม `uiSelectedCategory()` และ B7b | §2, §4.2, §6.2 |
| 2 | `BTN_Y` ไม่ระบุที่ประกาศ | ย้ายไป `controls.h` | §1.2, §3 |

### Inspector ขั้น A รอบ 5 — คำตัดสินของ Coding Owner

| # | ปัญหา | คำตัดสิน | แก้ที่ |
|---|---|---|---|
| 1 | ตารางรอบ 3 ขัดกับ §4.2 เรื่องบันทึก `pcat` | แก้ตารางรอบ 3 ให้ยึด §4.2 (บันทึก `pcat` = `selCat` ทุกครั้งที่เริ่ม pause) | ตารางรอบ 3 |
| 2 | B1 สมมติทิศเริ่มต้น | ระบุผลตามทิศเริ่มต้น | §6.2 |

### Inspector ขั้น A รอบ 6

พร้อมให้เริ่ม · minor 1 ข้อ (ตัวอย่างบันทึก `pcat` ค่าเดิมใช้เฉพาะช่วง waiting) แก้ใน §4.2 แล้ว

### Reviewer1 — คำตัดสินของ Coding Owner

| # | ปัญหา | คำตัดสิน |
|---|---|---|
| 1 | `no update Nm` ตกเป็นฟอนต์ 1 และหน่วย m หายที่หน้า Session เพราะพื้นที่หด | เพิ่มลำดับสำรอง `stale Nm` (§3) · README บอกทั้งสองแบบ |
| 2 | `uiSelectCategory` ใช้ `c > 2` ตายตัว | ใช้ `c >= CAT_COUNT ? 0 : c` |
