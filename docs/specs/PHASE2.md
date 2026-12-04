# Spec เฟส 2 — R-003 เลือกรูปแบบการแสดงผล (gauge หรือแถบ) จากโปรแกรม Desktop

ผู้เขียน spec: Coding Owner · 2026-12-04 · requirement: `Requirements.md` R-003
สถานะ spec: **นิ่ง** — Inspector ขั้น A รอบ 2 ปิดครบ (เหลือ minor 4 ข้อ แก้แล้ว ตารางท้ายไฟล์)
ต่อจากเฟส 1 (`docs/specs/PHASE1.md`) ซึ่งยังไม่ commit — เฟสนี้เขียนต่อบน working tree เดียวกัน
ฝั่ง Desktop (repo AIMonitor, R-029) เขียนโค้ดตาม §6 — ถ้า §1.1/§2/§5/§6 เปลี่ยน Coding Owner ต้องแจ้ง session นั้น

## 0. ขอบเขต

| ผู้ทำ | ไฟล์ที่แก้ได้ |
|---|---|
| Writing Owner | `src/controls.h`, `src/controls.cpp` (เพิ่มตาม §1 เท่านั้น), `src/model.h`, `src/model.cpp` (§2), `src/ui.h`, `src/ui.cpp` (§3–§4), `src/main.cpp` (§5), `docs/PROTOCOL.md` (§6), `tools/send_mock.py` (§7), `README.md` (§8) |
| Test Author | `test/` เท่านั้น (เทสต์ของ §1 เพิ่มใน `test/test_controls/test_main.cpp` หรือโฟลเดอร์ใหม่ใต้ `test/`) |

ห้ามแตะ: พฤติกรรมของฟังก์ชันเฟส 1 ใน `controls.*`, `src/logos.h`, `platformio.ini`
**ผลบนจอของแบบ gauge ต้องเหมือนเดิมทุกพิกเซล** — แยก helper ออกมาใช้ร่วมได้ แต่ข้อความ สี และตำแหน่งที่ gauge วาดต้องไม่เปลี่ยน

## 1. ตรรกะล้วนใน `controls.h` / `controls.cpp` (ทดสอบด้วย native)

include ได้เฉพาะ `<stdint.h>`, `<stddef.h>` (สำหรับ `size_t` ใน `controls.h`), `<string.h>`, `<stdio.h>` (ห้าม `Arduino.h`/`TFT_eSPI.h`/`ArduinoJson.h`/`<algorithm>` — ใช้ ternary แทน `min`/`max`)

### 1.1 รูปแบบ

```cpp
enum DisplayStyle : uint8_t { STYLE_GAUGE = 0, STYLE_BAR = 1 };
constexpr uint8_t STYLE_KEEP = 255;  // snapshot ไม่ได้ระบุรูปแบบ → คงค่าเดิม
uint8_t styleFromField(bool present, const char* value);
uint8_t sanitizeStyle(uint8_t stored);
```

| `styleFromField` | ผล |
|---|---|
| `present == false` — ไม่สน `value` เลย (แม้ `value` เป็น `"bar"`) | `STYLE_KEEP` |
| `present == true`, `value == nullptr` (มีฟิลด์แต่ไม่ใช่ string เช่น `null`, `1`, `true`, `{}`) | `STYLE_GAUGE` |
| `"gauge"` | `STYLE_GAUGE` |
| `"bar"` | `STYLE_BAR` |
| string อื่นทุกค่า รวม `""`, `"Bar"`, `"BAR"`, `"bar "`, `"x"` (เทียบตรงตัวด้วย `strcmp`) | `STYLE_GAUGE` |

`sanitizeStyle`: 0 → 0, 1 → 1, ค่าอื่นทุกค่า (2–255) → `STYLE_GAUGE`

### 1.2 เลย์เอาต์แถวของแบบแถบ

```cpp
constexpr int BAR_ROWS_MAX = 7;
struct BarRows { int rows; int rowH; bool showCountdown; bool showTimeBar; bool singleLine; };
BarRows barRows(int n, int bodyH);
int barFillWidth(int trackW, bool hasPct, float pct, int minW);
```

`barRows(n, bodyH)` — n = จำนวน service ในหน้า, bodyH = ความสูงพื้นที่เนื้อหา (210 เมื่อจอสูง 240):

- `n <= 0` หรือ `bodyH <= 0` → `{0, 0, false, false, false}`
- `rows = n > BAR_ROWS_MAX ? BAR_ROWS_MAX : n` (เกิน 7 แถววาดเฉพาะ 7 แถวแรก)
- `rowH = bodyH / rows` (หารปัดลง) แล้วถ้าเกิน 80 ใช้ 80
- `showTimeBar = rowH >= 70` · `showCountdown = rowH >= 65` · `singleLine = rowH < 48`
  (ที่มาของเกณฑ์: §4.2 — ความสูงเนื้อหา 56 / 51 / 34 px บวกขอบในบนล่าง 14 px)

ค่าที่ bodyH = 210: n=1,2 → rowH 80 (ครบทุกบรรทัด) · n=3 → 70 (ครบ) · n=4 → 52 (ชื่อ+แถบ) · n=5 → 42 (บรรทัดเดียว) ·
n=6 → 35 (บรรทัดเดียว) · n=7 → 30 (บรรทัดเดียว) · n=9 → rows 7, rowH 30

`barFillWidth(trackW, hasPct, pct, minW)`:
- `hasPct == false` หรือ `trackW <= 0` → 0
- `p` = `pct` บีบให้อยู่ใน 0–100 · `w = (int)(trackW * p / 100.0f + 0.5f)`
- ถ้า `p > 0` และ `w < minW` → `w = minW` · สุดท้ายถ้า `w > trackW` → `trackW`

### 1.3 ข้อความนับถอยหลัง (ย้ายจาก `drawCountdown` ใน `ui.cpp` มาเป็นฟังก์ชันล้วน ผลต้องเหมือนเดิมทุกตัวอักษร)

```cpp
// คืน false = ไม่แสดง (reset หรือ now เป็น 0)
bool countdownText(uint32_t reset, uint32_t now, bool session, char* unit, char* compact, size_t n);
```

- `unit == nullptr` หรือ `compact == nullptr` หรือ `n == 0` → คืน false (ไม่เขียนอะไร)
- `reset == 0` หรือ `now == 0` → คืน false
- `session == true`: `t = reset > now ? reset - now : 0` · `unit` = `compact` = `"%luh %02lum %02lus"` ของ `t/3600, (t%3600)/60, t%60`
  (เช่น `"0h 00m 00s"` เมื่อเลยเวลารีเซ็ต)
- `session == false`:
  - `reset <= now` → `unit = "reset now"`, `compact = "now"`
  - `d > 0` → `"%lud %02luh %02lum"` / `"%lud %02lu:%02lu"` · `h > 0` → `"%luh %02lum %02lus"` / `"%lu:%02lu:%02lu"` ·
    อื่น ๆ → `"%lum %02lus"` / `"%lu:%02lu"` (ตรงกับ `ui.cpp` บรรทัด 295–311 ปัจจุบัน) · ข้อความถูกตัดให้ยาวไม่เกิน `n - 1` แบบ `snprintf`
- `drawCountdown` ของ gauge ต้องเรียกฟังก์ชันนี้ แล้วเลือกฟอนต์/ข้อความตามกติกาเดิม (ผลบนจอเหมือนเดิม)

## 2. รับฟิลด์จาก PC (`model.*`)

- `Snapshot` เพิ่ม `uint8_t style;`
- `parseFrame`: ฟิลด์ระดับบนสุด `style`
  - ไม่มีฟิลด์ → `styleFromField(false, nullptr)` · มีและเป็น string → `styleFromField(true, str)` · มีแต่ไม่ใช่ string (รวม `null`) → `styleFromField(true, nullptr)`
  - แยก "ไม่มีฟิลด์" กับ `"style": null` ด้วย API ที่ไม่ deprecated ใน ArduinoJson 7.2.1 (**ห้ามใช้ `containsKey`** — มี
    `ARDUINOJSON_DEPRECATED` ทำให้เกิด warning) เช่น `doc["style"].isUnbound()` หรือวนดู key ของ `doc.as<JsonObjectConst>()`
    Writing Owner ยืนยันจาก source ของไลบรารีใน `.pio/libdeps` และอธิบายในรายงาน
- ค่าแปลกไม่ทำให้ frame ผิด (ยังตอบ `ok`) · protocol ยังเป็น v1

## 3. API ใน `ui.h`

```cpp
void uiSetStyle(uint8_t style);  // เก็บ sanitizeStyle(style); ค่าเปลี่ยนจริง → ล้างและวาดพื้นที่เนื้อหาใหม่ทั้งหมดในรอบถัดไป
uint8_t uiStyle();
```

## 4. การวาดแบบแถบ (`ui.cpp`)

ใช้เมื่อ `uiStyle() == STYLE_BAR` นอกนั้นเหมือนแบบ gauge: หน้า Session/Weekly/Other, `collectItems`, ธีม, แถบบน, pause,
หน้า waiting / "No services reported" / "Out of memory"

### 4.1 แถวและพิกัดร่วม

- `B = barRows(n, BODY_H)`; แถวที่ i (0 ≤ i < `B.rows`) อยู่ที่ `y = BODY_Y + (BODY_H - B.rows * B.rowH) / 2 + i * B.rowH` กว้าง `W`
- วาดใน sprite `W × B.rowH` แล้ว `pushSprite(0, y)` · สร้าง sprite ไม่ได้ → `drawMessage("Out of memory", ...)` แบบเดิม
- กรอบเหมือน gauge (`FRAME_MARGIN` 2, `FRAME_W` 2, มุม 8, `cc.frame`) · ด้านในเริ่ม `FRAME_INSET` (7): `x0 = 7`, `x1 = W - 7`,
  `top = 7`, พื้นที่ใช้ได้ถึง `B.rowH - 7` (ไม่รวม)
- **คำสถานะ** (`statusOf(p, w)` แยกเป็น helper ที่ gauge ใช้ด้วย ข้อความและสีเหมือน gauge ทุกกรณี): ไม่มีข้อมูล → `err` หรือ `"No data"`;
  `Locked`; `Stale`; ระดับ (`SEV_LABEL`) เมื่อมี %; ว่างเมื่อไม่มี %
- **ตัวเลข** `NN%` = `(int)(pct + 0.5f)` แบบ gauge หรือ `--` เมื่อไม่มี % หรือไม่มีข้อมูล; สี `cc.ink` / `cc.muted`
- **สีแถบค่า**: `C_SEV[effectiveSeverity(*w)]`, `cc.muted` เมื่อ stale (เหมือนวงโค้ง)

### 4.2 แถวเต็ม (`singleLine == false`) — ความสูงเนื้อหา 34 / 51 / 56 px

ช่องขวา `PCT_COL = 70` px (`x1 - 70` ถึง `x1`) สำหรับตัวเลข

| ส่วน | y (จาก `top`) | สูง | รายละเอียด |
|---|---|---|---|
| A ชื่อ | 0–15 | 16 | โลโก้ 14 (`drawLogo` จุดกึ่งกลาง `cx = x0 + 7`, `cy = top + 8`) + ชื่อ (`shortName`) ฟอนต์ 2 ห่างโลโก้ 4 px สี `cc.ink`/`cc.muted` เมื่อ stale · คำสถานะฟอนต์ 2 ชิดขวาที่ `x1 - PCT_COL - 6` |
| B แถบ | แถบที่ 21–30 | 10 | แถบพื้น `x0` ถึง `x1 - PCT_COL - 6` (`trackW = x1 - PCT_COL - 6 - x0`) มุม 5 `cc.track` · แถบค่ากว้าง `barFillWidth(trackW, hasPct, pct, 10)` มุม 5 (ไม่มีข้อมูลหรือไม่มี % → ไม่วาดแถบค่า) |
| ตัวเลข | 4–29 | 26 | ฟอนต์ 4 ชิดขวาที่ `x1` กึ่งกลางแนวตั้งที่ `top + 17` (คร่อม A+B) ถ้ากว้างเกิน `PCT_COL` ใช้ฟอนต์ 2 |
| C นับถอยหลัง (`showCountdown`) | 35–50 | 16 | ชื่อย่อย (`subLabel`) ฟอนต์ 2 `cc.muted` ชิดซ้าย `x0` · นับถอยหลังฟอนต์ 2 `cc.ink2` ชิดขวา `x1`: `unit` ถ้ากว้าง ≤ `x1 - x0` ไม่อย่างนั้น `compact` (§1.3) |
| D แถบเวลา (`showTimeBar`) | 52–55 | 4 | `x0` ถึง `x1` มุม 2 — สัดส่วนและสี (`C_ACCENT`, `cc.muted` เมื่อ stale) แบบ gauge (`CAT_SECONDS`; ไม่ทราบความยาว/ไม่มี reset/now ไม่วาด) · ส่วนค่ากว้างน้อยกว่า 4 ไม่วาด |

กติกาความกว้างบรรทัด A: คำสถานะตัดด้วย `fitText` ไม่เกิน `(x1 - PCT_COL - 6 - x0) / 2` ก่อน แล้วชื่อตัดให้เหลือที่ว่างระหว่าง
ท้ายโลโก้ +4 ถึง (ต้นคำสถานะ − 6) · บรรทัด C: นับถอยหลังวาดก่อน ชื่อย่อยตัดให้เหลือที่ว่างถึง (ต้นนับถอยหลัง − 8); ไม่มีนับถอยหลัง (`countdownText` คืน false) → ชื่อย่อยกว้างได้ถึง `x1 - x0`

ตรวจพอดี: rowH 70 → พื้นที่ 7–62 (56 px) ใช้ถึง `top + 55` = 62 ✓ · rowH 65 → 51 px ใช้ A–C ถึง 57 ✓ · rowH 48 → 34 px ใช้ A–B ถึง 30 (ตัวเลขถึง 29) ✓

### 4.3 แถวบรรทัดเดียว (`singleLine == true`) — ความสูงเนื้อหา 16 px กึ่งกลางแถว (`cy = B.rowH / 2`)

- ซ้าย: โลโก้ 14 (`cx = x0 + 7`) + ชื่อฟอนต์ 2 ห่างโลโก้ 4 px สี `cc.ink`/`cc.muted` เมื่อ stale ในช่อง `x0` ถึง `x0 + 110` (ชื่อตัดด้วย `fitText`)
- ขวา: ช่อง 56 px (`x1 - 56` ถึง `x1`) ชิดขวา ฟอนต์ 2 — `w != nullptr && !w->lock[0] && !p.stale` → ตัวเลข (`NN%` หรือ `--` เมื่อไม่มี %); ไม่อย่างนั้นคำสถานะ (ข้อความและสีจาก `statusOf`)
  ตัดด้วย `fitText` ให้กว้างไม่เกิน 56
- กลาง: แถบสูง 8 มุม 4 จาก `x0 + 116` ถึง `x1 - 62` (`trackW = x1 - 62 - (x0 + 116)`) กึ่งกลางที่ `cy` · แถบค่า `barFillWidth(trackW, hasPct, pct, 8)`
  · ไม่มีข้อมูล (`w == nullptr`) ไม่วาดแถบพื้นและแถบค่า

### 4.4 การล้างจอ

`lastDrawnKey` ต้องรวมรูปแบบและยังเป็นค่า ≥ 0 เสมอ (ค่าติดลบ −1…−4 เป็นสถานะพิเศษเดิม) เช่น
`key = ((page * 32 + n) * 2 + hasSub) * 2 + style` — เปลี่ยนรูปแบบ → ล้างพื้นที่เนื้อหาทั้งหมดก่อนวาด

## 5. `main.cpp`

- NVS คีย์ใหม่ `"style"` (uchar ค่าเริ่ม `STYLE_GAUGE`) · `setup` ก่อน `uiBegin()`: `uiSetStyle(sanitizeStyle(prefs.getUChar("style", STYLE_GAUGE)))`
- `handleLine` หลัง parse สำเร็จ ตามลำดับ:
  1. `bool changed = incoming.style != STYLE_KEEP && incoming.style != uiStyle();` (คำนวณ **ก่อน** เรียก `uiSetStyle`)
  2. ถ้า `changed` → `uiSetStyle(incoming.style)` และ `prefs.putUChar("style", incoming.style)` — **ห้ามเขียน NVS เมื่อค่าเท่าเดิม**
  3. `Serial.println("ok")`
  4. ถ้า `changed` → `Serial.printf("style %u\n", uiStyle())`

## 6. `docs/PROTOCOL.md` (ฝั่ง Desktop เขียนโค้ดตามส่วนนี้)

เพิ่มในตัวอย่าง JSON และตารางฟิลด์:

- `style` ระดับบนสุด ไม่บังคับ: `"gauge"` (วงโค้ง ค่าเริ่ม) หรือ `"bar"` (แถว) — ตัวพิมพ์เล็กตรงตัว
- ไม่ส่งฟิลด์ = บอร์ดคงรูปแบบที่จำไว้ · ค่าอื่น รวม `null` และค่าที่ไม่ใช่ string = `gauge` (**อยากคงค่าเดิมต้องละฟิลด์ ไม่ใช่ส่ง `null`**)
- บอร์ดจำไว้ข้ามการปิดเปิด · protocol ยังเป็น v1 · firmware เก่าไม่สนฟิลด์นี้

"ESP32 → PC": หลัง `ok` อาจมีบรรทัด `style N` (`0` = gauge, `1` = bar) เฉพาะเมื่อรูปแบบเปลี่ยน · บรรทัดอื่นที่บอร์ดพิมพ์เองได้ตลอด
เช่น `rotation N` (ตอนผู้ใช้หมุนจอ) และ `hello aimonitor-cyd 1` (ตอนบูต) — **PC ต้องไม่ถือว่าบรรทัดถัดจากที่ส่งคือคำตอบของ frame นั้นเสมอ**
ให้อ่านทุกบรรทัดแล้วข้ามบรรทัดที่ไม่รู้จัก

หัวข้อ "สำหรับหน้าตั้งค่าใน AIMonitor": ตัวเลือก Gauge / Bar · ส่ง `style` ในทุก snapshot รวม heartbeat ตามค่าที่ผู้ใช้เลือก ·
ถ้าผู้ใช้ยังไม่เคยเลือก ให้ละฟิลด์ (บอร์ดคงค่าที่จำไว้) · AIMonitor รุ่นที่ไม่ส่งฟิลด์ยังใช้ได้

## 7. `tools/send_mock.py`

- `--style STR` (ไม่ระบุ = ไม่ใส่ฟิลด์) ใส่เป็น string ตามที่พิมพ์ · `--style-json JSON` ใส่ค่า JSON ดิบ (เช่น `null`, `1`) — JSON
  ผิดรูปแบบให้ `argparse` error ออก (exit 2) ก่อนเปิดพอร์ต · สองตัวเลือกห้ามใช้พร้อมกัน (mutually exclusive)
- `--edge`: Codex `stale: true` และ AGY `err: "agy.exe not found"` กับ `w: []` (ไม่ระบุ = เฟรมเดิม)
- หลังส่งแต่ละ frame อ่านคำตอบทุกบรรทัดที่มาภายใน 0.5 วินาทีแล้วพิมพ์ (เพื่อเห็น `style N`) — การรอนี้นับรวมใน `--interval`

## 8. README

What it shows: เพิ่ม "Two display styles, chosen in AIMonitor's ESP32 settings: gauges (default) or bars, one row per service;
the board remembers the choice." · ตัวอย่าง mock: `python tools/send_mock.py --port COM5 --style bar --once` (พอร์ตเดียวกับตัวอย่างเดิม)

## 9. เกณฑ์

### 9.1 ก่อนส่ง Integrator (บน PC)

- `pio run -e cyd2usb` ผ่าน ไม่มี warning ใหม่ใน src/ · `pio test -e native` ผ่านทั้งหมด (เฟส 1 + §1) · ไฟล์นอก §0 ไม่เปลี่ยน
- native test พิสูจน์ได้เฉพาะ §1 (`controls.cpp`) — **พิสูจน์ไม่ได้**: การแยกฟิลด์ใน `model.cpp`, การวาด/ล้างจอใน `ui.cpp`,
  NVS และบรรทัด `style N` ใน `main.cpp`, ผลบนจอของ gauge ที่ต้องเหมือนเดิม → ตรวจใน §9.2

### 9.2 บนบอร์ด (Integrator หลังผู้ใช้อนุญาต flash; ส่วนที่ต้องดูภาพผู้ใช้ตรวจ)

เริ่มจากรูปแบบ gauge (ถ้าไม่แน่ใจส่ง `--style gauge --once` ก่อน)

| # | ขั้นตอน (`send_mock.py --once` + ตัวเลือก) | ผลที่ต้องเห็น |
|---|---|---|
| C1 | `--style bar` | `ok` แล้ว `style 1`; จอเป็นแถว 3 service (rowH 70 ครบทุกบรรทัด) |
| C2 | `--style bar` อีกครั้ง | `ok` ไม่มี `style` |
| C3 | ไม่มีตัวเลือก style | `ok` ไม่มี `style`; ยังเป็นแถว |
| C4 | `--style x` | `ok` แล้ว `style 0`; เป็น gauge |
| C4a | `--style bar` แล้ว `--style-json null` | ครั้งที่สอง `ok` แล้ว `style 0` |
| C4b | `--style bar` แล้ว `--style-json 1` | ครั้งที่สอง `ok` แล้ว `style 0` |
| C5 | `--style bar` แล้วปิดเปิดบอร์ด: ดูหน้า waiting แล้วส่งโดยไม่มีตัวเลือก style | หน้า waiting ปกติ (ไม่มี meter); หน้าแรกหลังได้ข้อมูลเป็นแถว |
| C6 | แบบแถบ ทั้งสองทิศจอ ธีมสว่างและมืด หน้า Session และ Weekly | ไม่ทับกันหรือล้นกรอบ, นับถอยหลังเดินทุกวินาที, ไม่กระพริบ |
| C7 | แบบแถบ ส่งปกติ (Codex Weekly `--`, AGY Weekly `Locked`) และ `--edge` (Stale, error) ทั้งสองหน้า | คำสถานะเหมือนแบบ gauge ไม่ล้นช่อง |
| C8 | `--style gauge` | หน้าตาเหมือนเฟส 1 ทุกอย่าง |

ไม่ตรวจบนบอร์ดในเฟสนี้ (mock มี service แค่ 3): n = 4–7 (บรรทัดเดียว) — พิสูจน์ด้วย native test ของ `barRows` และการอ่านโค้ดของ Reviewer
· กรณี `0 < pct < 1%` ใช้ `minW` ของ `barFillWidth` (native)

## 10. ไม่อยู่ในเฟสนี้

หน้าตั้งค่าใน AIMonitor (repo อื่น), ปุ่มเลือกรูปแบบบนบอร์ด, รูปแบบที่สาม, การจัดหน้าแบบ service (R-004 เฟส 3), protocol version ใหม่, commit/flash

---

### Inspector ขั้น A รอบ 1 — คำตัดสินของ Coding Owner

| # | ปัญหา | คำตัดสิน | แก้ที่ |
|---|---|---|---|
| 1 | เรขาคณิต n=3/4 ล้นกรอบ | ออกแบบแถวใหม่: ตัวเลขฟอนต์ 4 คร่อมบรรทัดชื่อ+แถบ, เนื้อหา 34/51/56 px, เกณฑ์ 48/65/70 คำนวณจากความสูงจริง | §1.2, §4.2 |
| 2 | บรรทัดเดียว: คำสถานะ/err ทับแถบ | ช่องขวา 56 px ตัดด้วย `fitText`; ไม่มีข้อมูลไม่วาดแถบ | §4.3 |
| 3 | แถวเต็ม: err ยาวไม่จำกัด | คำสถานะไม่เกินครึ่งช่องว่าง ชื่อได้ที่เหลือ | §4.2 |
| 4 | PROTOCOL ยังกำกวม 4 จุด | ระบุ N, การอ่านทุกบรรทัด, ตัวพิมพ์/null, ค่าเมื่อยังไม่เลือก | §6 |
| 5 | `now` vs `reset now` | ย้ายการสร้างข้อความเป็น `countdownText` ตามโค้ดเดิมทุกตัวอักษร ทั้งสองแบบใช้ร่วมกัน | §1.3, §4.2 |
| 6 | `bodyH <= 0`, n > 6 | คืนศูนย์; จำกัด 7 แถว | §1.2 |
| 7 | ขอบเขต native / รายการบอร์ด | ระบุสิ่งที่ native พิสูจน์ไม่ได้, สถานะเริ่ม C1, C4a/C4b, waiting ใน C5, n=4–7 ด้วย native | §9 |
| 8 | พิกัด/รัศมีแถบ | ระบุ y, สูง, มุม และ `minW` (แทนวงกลม) | §1.2, §4.2, §4.3 |
| 9 | `present == false`, `min` | ย้ำ; ห้าม `<algorithm>` ใช้ ternary | §1, §1.1 |
| 10 | `containsKey` deprecated | ห้ามใช้ | §2 |
| 11 | key ≥ 0, `changed`, รอ serial, COM5 | ระบุทั้งหมด | §4.4, §5, §7, §8 |

### Inspector ขั้น A รอบ 2 — ปิดครบ 11 ข้อ; minor 4 ข้อ

| # | ปัญหา | แก้ที่ |
|---|---|---|
| 1 | `size_t`, null/n==0 ของ `countdownText` | §1 (`<stddef.h>`), §1.3 |
| 2 | บรรทัดเดียว: เงื่อนไขตัวเลข vs คำสถานะ, สี/ระยะชื่อ | §4.3 |
| 3 | `drawLogo` ใช้จุดกึ่งกลาง; ชื่อย่อยเมื่อไม่มีนับถอยหลัง | §4.2 |
| 4 | เลขบรรทัดอ้างอิง/ตัวเลขตรวจพอดี | §1.3, §4.2 |
