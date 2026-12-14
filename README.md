# RESIZE LAB — tải bộ cài

Bản mới nhất: **v3.7** → vào mục [Releases](https://github.com/zakiel88/resize-lab-download/releases/latest), kéo xuống **Assets** và tải file đúng máy:

| Máy | File |
|---|---|
| Windows 10 / 11 (64-bit) | `RESIZE_LAB_v3.7_Setup.exe` |
| Mac chip Apple (M1/M2/M3/M4…) | `RESIZE_LAB_v3.7_AppleSilicon.dmg` |
| Mac chip Intel | `RESIZE_LAB_v3.7_Intel.dmg` |

Không cần tài khoản GitHub để tải.

**Mới ở v3.7:** cách fill nền **Model AI (không cần Photoshop)** — máy không có Photoshop vẫn fill được nền.

## Cài trên Windows

```
1. Chạy RESIZE_LAB_v…_Setup.exe → Next → Install. Cài cho tài khoản đang dùng, KHÔNG cần quyền Administrator.
   Có lối tắt ở Start Menu (và Desktop nếu chọn).
2. Windows SmartScreen có thể báo "Windows protected your PC" (app chưa ký số):
   bấm "More info" → "Run anyway".
3. App đã gồm sẵn mọi thứ (Python, model AI, 7-Zip) — KHÔNG cần cài thêm gì, trừ:
   - Adobe Photoshop 2024+ CHỈ khi fill nền bằng Generative (Firefly) / Content-Aware.
     App điều khiển Photoshop qua COM (Photoshop tự mở nếu chưa chạy; đăng nhập Adobe trước để dùng Firefly).
     Nếu Photoshop hiện hộp thoại (vd "chậm lại"), bấm OK trong Photoshop rồi bấm Chạy lại.
     KHÔNG chạy RESIZE LAB bằng "Run as administrator" (lệch quyền với Photoshop).
     Không có Photoshop: app tự fill bằng Model AI (có sẵn trong app), hoặc chọn Fill = GPT (OpenAI) + dán OpenAI API key.
4. Dữ liệu lưu ở %USERPROFILE%\ResizeLab\data. Key OpenAI / Telegram được mã hoá bằng tài khoản Windows (DPAPI).
5. Gỡ cài đặt: Settings → Apps → RESIZE LAB → Uninstall (dữ liệu trong ResizeLab\data được giữ lại).

Hướng dẫn đầy đủ: Start Menu → RESIZE LAB → Hướng dẫn sử dụng.
```

## Cài trên Mac

```
1. Mở file .dmg, kéo RESIZE_LAB_v….app vào thư mục Applications (biểu tượng bên cạnh).
   File DMG có 2 bản: _AppleSilicon (Mac chip M1/M2/M3/M4…) và _Intel (Mac chip Intel) — chọn đúng máy.
2. Lần đầu mở, app chưa đăng ký với Apple nên macOS sẽ chặn:
   - Bấm Done / OK, rồi vào System Settings → Privacy & Security → kéo xuống, bấm "Open Anyway".
     (macOS cũ: chuột phải vào app → Open → Open.)
   - Nếu macOS báo app "bị hỏng" (damaged): mở Terminal, chạy
       xattr -cr /Applications/RESIZE_LAB_v3.7.app
     rồi mở lại.
3. App đã gồm sẵn mọi thứ (Python, model AI, 7-Zip) — KHÔNG cần cài thêm gì, trừ:
   - Adobe Photoshop 2024+ CHỈ khi fill nền bằng Generative (Firefly) / Content-Aware.
     Không có Photoshop: app tự fill bằng Model AI (có sẵn trong app), hoặc chọn Fill = GPT (OpenAI) + dán OpenAI API key.
   - Lần đầu fill bằng Photoshop, macOS hỏi quyền điều khiển Photoshop → bấm OK
     (System Settings → Privacy & Security → Automation → RESIZE LAB → Adobe Photoshop).
     Muốn app tự bấm OK hộp thoại "chậm lại" của Photoshop: cấp thêm quyền Accessibility cho RESIZE LAB.
4. Dữ liệu (sơ đồ size, logo, hàng đợi) lưu ở ~/ResizeLab/data. Key OpenAI / Telegram lưu trong Keychain.

Hướng dẫn đầy đủ: file "Hướng dẫn sử dụng RESIZE LAB.md" đi kèm.
```
