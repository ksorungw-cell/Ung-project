# Star Knightess Aura - Việt hóa 100% (AI) - bản 1.5.1

Gói Việt hóa đầy đủ cho **Star Knightess Aura** (RPG Maker MZ), hỗ trợ cả **PC** và **JoiPlay (Android)**.  
Giữ riêng hoàn toàn `languages/EN/` và `languages/VI/` để chuyển đổi qua lại trực tiếp trong game.

## Tải về
- **[Star Knightess Aura Việt 100% AI bản 1.5.1.zip](https://github.com/ksorungw-cell/Ung-project/raw/main/Star%20Knightess%20Aura%20Vi%E1%BB%87t%20100%25%20AI%20b%E1%BA%A3n%201.5.1.zip)** (`9.26 MB`) — **gói cài đặt trọn bộ (khuyên dùng)**

### File lẻ (nếu chỉ cần cập nhật từng phần)
- [VI.zip](https://github.com/ksorungw-cell/Ung-project/raw/main/VI.zip) (`3.9 MB`) — thư mục `VI/` gồm 339 file JSON + sẵn `VI/fonts/GameFont*` cỡ gọn (`82%`)
- [Languages.zip](https://github.com/ksorungw-cell/Ung-project/raw/main/Languages.zip) (`415 B`) — file `Languages.json` đã giữ riêng `"EN": 1` và thêm `"VI": 1`
- [fonts.zip](https://github.com/ksorungw-cell/Ung-project/raw/main/fonts.zip) (`1.3 MB`) — bộ `fonts/GameFont*` cỡ gọn (`82%`) giải nén vào `languages/VI/`
- [fonts_root_VI.zip](https://github.com/ksorungw-cell/Ung-project/raw/main/fonts_root_VI.zip) (`5.3 MB`) — 15 font tiếng Việt khớp tên gốc (cỡ gọn `74–86%`) thay cho thư mục `fonts/` ngoài game

## Nội dung trong gói 1.5.1
- `HUONG_DAN.txt` — hướng dẫn cài đặt nhanh.
- `languages/Languages.json` — giữ nguyên `"EN": 1`, thêm riêng `"VI": 1` và `"vietnamese": "VI"`.
- `languages/VI/` — toàn bộ **339/339 file JSON** tiếng Việt + sẵn `fonts/GameFont*` cỡ gọn (`82%`).
- `fonts/` — **15/15 font tiếng Việt** khớp đúng tên gốc (cỡ gọn `74–86%`, đủ toàn bộ dấu tiếng Việt & ký hiệu `•`, `≥`, `▸`, `←↑→↓`).

## Cách cài đặt
1. **Sao lưu** thư mục `languages/` và `fonts/` gốc của game.
2. Giải nén `Star Knightess Aura Việt 100% AI bản 1.5.1.zip` trực tiếp vào thư mục gốc của game (nơi chứa `Game.exe` / `index.html`).
3. Mở game → **Options / Tùy chọn** → chọn ngôn ngữ **`VI`**.

*(Nếu gặp lỗi riêng ở `good times rg.otf`, khôi phục lại file đó từ bản gốc.)*

## Thông tin kỹ thuật & kiểm tra
- 14 file giao diện / hệ thống / dữ liệu chính được biên dịch tay.
- 325 file còn lại (nhiệm vụ, vật phẩm, kỹ năng, hội thoại, bản đồ) dịch bằng mô hình AI cục bộ kết hợp hậu kiểm:
  - **74,908** chuỗi văn bản đã xử lý.
  - **71,934 / 71,934** mã lệnh RPG Maker được giữ nguyên (`0` lỗi lệch).
  - **0** lỗi menu lựa chọn `choice-*`.
  - Đã dịch tránh từ nhạy cảm & đồng bộ thuật ngữ game.
