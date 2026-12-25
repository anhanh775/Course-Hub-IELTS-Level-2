# Course Hub – IELTS Level 2 (6.0–6.5+)

## Cấu trúc
- `index.html` – trang chủ
- `unit1.html` … `unit8.html` – mỗi unit một trang. Dữ liệu của unit nằm ngay trong file đó (khối `window.UNIT`).
- `config.js` – tiêu đề trang, tên lớp, link Google Classroom, tên 8 unit
- `style.css`, `common.js` – giao diện và code dùng chung
- `unit1/vocab-exercises.html` – bài tập từ vựng Unit 1 (làm online)

## Đã có nội dung
- Unit 1 → Từ vựng & bài tập ở nhà → "làm online"
- Unit 2 → Working File → `unit2/working-file.html`

Các mục còn lại đang hiển thị "sắp cập nhật".

## Thêm nội dung cho một unit
Mở `unitN.html`, thêm vào khối `window.UNIT`. Ví dụ link:
```
"links": {
  "coursebook": ["link-coursebook.pdf"],
  "vocab": ["link-pdf-tu-vung.pdf", "unitN/vocab-exercises.html"],
  "speaking": ["https://drive.google.com/..."]
}
```
Bài luyện thêm: `practiceL` / `practiceR` = danh sách `{ "t": "Tên bài", "u": "link" }`.

## Đưa lên Netlify
Tải toàn bộ thư mục lên GitHub rồi Add new site → Import an existing project. Không cần lệnh build.
