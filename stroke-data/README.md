# Stroke-order data used in ดิกจีน (Dikjeen)

This folder contains the Chinese character stroke-order data bundled in the app "ดิกจีน"
(iOS and Android), published here as required by the Arphic Public License.

## Source
- **Make Me a Hanzi** — `graphics.txt` (stroke outlines and medians)
  https://github.com/skishore/makemeahanzi
  commit `bddc96d41bef78427ed0e034e9f7e31d71fd1b92`
- The stroke graphics are derived from fonts by **Arphic Technology Co., Ltd.**
  (AR PL KaitiM GB, AR PL UKai) and are licensed under the **Arphic Public License**.
  The full licence text is in [`ARPHICPL.TXT`](ARPHICPL.TXT) (unaltered).

## What we changed (notice under APL section 2(a))
On **2026-12-06** the ดิกจีน project modified `graphics.txt` as follows:
1. **Subset:** kept only the 2,666 characters that appear in HSK 3.0 levels 1–6 vocabulary
   (Simplified forms and their Traditional forms) — characters without data in the source are
   not included.
2. **Format:** converted to JSON with the keys `s` (stroke outline SVG paths, in writing order)
   and `m` (stroke medians, flattened `[x0, y0, x1, y1, …]`); path strings were shortened
   losslessly (spaces next to command letters removed). Coordinates are unchanged (1024 box,
   y axis flipped: draw inside `translate(0,900) scale(1,-1)`).
3. **App database:** `strokes.sqlite` holds the same data, one row per character
   (`strokes(char, data)`), where `data` is the JSON for that character compressed with raw
   DEFLATE (RFC 1951). Table `meta` repeats this notice.

## Files
| File | Content |
|---|---|
| `strokes-hsk1-6.json` | The converted data (JSON) |
| `strokes.sqlite` | The same data as shipped in the app |
| `ARPHICPL.TXT` | Arphic Public License (unaltered) |

## Licence
These files are distributed under the **Arphic Public License** (see `ARPHICPL.TXT`). You may
copy, modify and redistribute them under the same licence. No further restrictions apply.
This licence covers only the files in this folder, not the rest of the ดิกจีน app.

---

ข้อมูลลำดับขีดในแอปดิกจีนมาจากโครงการ Make Me a Hanzi ซึ่งพัฒนาจากฟอนต์ของ Arphic Technology
เผยแพร่ภายใต้ Arphic Public License เราคัดเฉพาะตัวอักษรในคำศัพท์ HSK 1–6 และแปลงรูปแบบไฟล์
(รายละเอียดด้านบน) ไฟล์ในโฟลเดอร์นี้ดาวน์โหลดและใช้ต่อได้ภายใต้สัญญาอนุญาตเดียวกัน
