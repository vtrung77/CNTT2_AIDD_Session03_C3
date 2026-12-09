# Trả lời bài tập C3

## 1. Kết quả lệnh so (`node src/app.js 2026-12-11 | diff ban_luu.txt -`) trước khi sửa

```diff
11c11
< Sắp đến hạn (thứ Bảy – thứ Hai):
---
> Sắp đến hạn (thứ Bảy - thứ Hai):
```

*(Ghi chú: Dòng 11 trong `ban_luu.txt` dùng dấu gạch nối dài en-dash `–` (U+2013), còn đầu ra trước khi sửa dùng dấu gạch ngang ASCII `-` (U+002D)).*

## 2. Dòng code đã sửa trong `src/report.js` và lý do

- **Vị trí:** Dòng 24 trong `src/report.js` (hằng số `SOON_TITLE`).
- **Trước khi sửa:**
  ```js
  const SOON_TITLE = 'Sắp đến hạn (thứ Bảy - thứ Hai):';
  ```
- **Sau khi sửa:**
  ```js
  const SOON_TITLE = 'Sắp đến hạn (thứ Bảy – thứ Hai):';
  ```
- **Lý do:** Khi agent gom tiêu đề dùng chung vào hằng số `SOON_TITLE`, ký tự en-dash `–` bị đổi thành dấu gạch ngang thường `-`, làm lệch dòng tiêu đề phần sắp đến hạn ở cả báo cáo chung và báo cáo riêng so với `ban_luu.txt` và bản gốc trước khi giao việc. Sửa lại đúng ký tự `–` giúp giữ nguyên phần dùng chung (`line` và `SOON_TITLE`) mà vẫn khớp 100% đầu ra.

## 3. Kết quả lệnh so (`node src/app.js 2026-12-11 | diff ban_luu.txt -`) sau khi sửa

*(Không in gì — đầu ra báo cáo chung khớp hoàn toàn với `ban_luu.txt`.)*

- Kiểm tra báo cáo riêng của Bình (`node src/app.js 2026-12-11 Bình`): hiển thị đúng định dạng với tiêu đề `Sắp đến hạn (thứ Bảy – thứ Hai):`.
- Kiểm tra `npm test`: 4/4 test đạt (`pass 4, fail 0`).
