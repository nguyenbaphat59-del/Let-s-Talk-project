# Self-Report — Final Project

## 1. Thông tin cá nhân

| | |
|---|---|
| Họ tên | Nguyễn Bá Phát |
| GitHub | https://github.com/nguyenbaphat59-del |
| Nhóm | Nhóm 3 |
| Vai trò trong nhóm | M3 — Backend & Database Developer |

## 2. Công việc theo Task

### Task 1: Planning & Setup

- **Tuần:** Tuần 1 (20/11 – 22/11/2026)

**Công việc đã làm:**

- Tạo repository (commit khởi tạo 20/11/2026), thêm `.gitignore`, `.env.example` và cấu trúc thư mục ban đầu
- Ghi lại quá trình xử lý góp ý của giảng viên về prototype (commit `e903e7a`, `7693cb0`)
- Cập nhật tài liệu kiến trúc và hồ sơ hoàn thành Step 2 (commit `ea9dc39`, `1cf894d`)

**Tự đánh giá:** [8]/10

### Task 2: UI Implementation

- **Tuần:** Tuần 1–2

**Công việc đã làm:**

- Tích hợp các trang với API, quản lý session Local Storage v2 (`session.js`, `api.js`; PR #3, commit `a6bc8c3`)
- Cấu hình endpoint API production cho Frontend khi chuyển sang Render (commit `eef76c9`)

**Khó khăn gặp phải:**

- Gặp một số vấn đề cá nhân khiến nhóm bị trễ hạn

**Tự đánh giá:** [8]/10

### Task 3: Database Integration

- **Tuần:** Tuần 2

**Công việc đã làm:**

- Thiết kế schema 5 bảng + RLS read-only, seed 880 nội dung (`database/`)
- Express API `/api/v1`, GameplayService chọn ngẫu nhiên an toàn, chống lặp nội dung, 41 test Backend
- Deploy Backend lên Render, cấu hình CORS cho production (commit `a064c96`, `ed745c4`, `2042060`, `b81f11f`, `4c4b20e`), cấu hình Vercel cho Frontend
- Cuối dự án: cập nhật README mục 3(b), 3(c) cho đúng hiện trạng (issue #81, PR #82)

**Khó khăn gặp phải:**

- Lỗi CORS ở môi trường production sau khi deploy lên Render/Vercel, phải sửa qua nhiều commit trong ngày 21/11
- Tính năng Custom Deck (CRUD) và Next.js không kịp hoàn thành trước hạn nộp; bản chạy hiện chỉ có Read. Việc này được ghi rõ trong README mục 3(b), 3(c)

**Tự đánh giá:** [10]/10

### Task 4: Optimization

- **Tuần:** Tuần 2–3

**Công việc đã làm:**

- Sentry Backend (tuỳ chọn qua `SENTRY_DSN`), báo lỗi 5xx kèm requestId, structured JSON access log, 7 test (`backend/src/config/monitoring.js`, `request-logger.middleware.js`)

**Tự đánh giá:** [8]/10

### Task 5: Peer Review

- **Tuần:** Tuần 3 (26/11 – 29/11/2026)

**Công việc đã làm:**

- Review nhóm #2 (Thai Tu Fashion) cùng M4: https://github.com/huynhsy986-droid/thai_tu_fashion/issues/51
- Review (approve) các PR xử lý góp ý nhận được: #69 (trạng thái loading ở Gameplay), #79 (hồ sơ góp ý FocusFlow)

**Tự đánh giá:** [8]/10

## 3. Tổng kết đóng góp

- **Tóm tắt (3–5 câu):** Toàn bộ backend của hệ thống: database (5 bảng, RLS, 880 nội dung), Express API, tích hợp Frontend với API, deploy lên Render và Vercel, Sentry phía Backend. Phần Custom Deck (CRUD) và Next.js chưa làm kịp và đã được ghi trung thực trong README.
- **Ước lượng đóng góp cho nhóm:** ~[50]%
- **Tự đánh giá tổng thể:** [8]/10
