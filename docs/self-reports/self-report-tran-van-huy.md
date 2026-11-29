# Self-Report — Final Project

## 1. Thông tin cá nhân

| | |
|---|---|
| Họ tên | Trần Văn Huy |
| GitHub | https://github.com/VanHuyTran0oooo |
| Nhóm | Nhóm 3 |
| Vai trò trong nhóm | M4 — QA, Optimization & Monitoring |

## 2. Công việc theo Task

### Task 1: Planning & Setup

- **Tuần:** Tuần 1 (20/11 – 22/11/2026)

**Công việc đã làm:**

- Thiết lập bộ test và validator chạy bằng `npm run check`
- Thêm tài khoản GitHub của M4 vào `docs/01_Team_Roles.md` (issue #35)

**Tự đánh giá:** [8]/10

### Task 2: UI Implementation

- **Tuần:** Tuần 1–2, bổ sung 27/11/2026

**Công việc đã làm:**

- Kiểm thử giao diện trên 3 nhóm thiết bị và các tương tác chính
- Chạy tay 19 ca kiểm thử trên bản production và lập báo cáo `docs/12_Test_Report.md` kèm ảnh (issue #65, PR #77): 17 ca đạt, 1 đạt một phần, 1 không đạt; ghi lại các phát hiện F-01 (cảnh báo aria-hidden) và F-02 (Exit sang màn Session Complete, lệch tài liệu)

**Khó khăn gặp phải:**

- Báo cáo chỉ chạy ở desktop (~1920 px), một số ca không có ảnh và chưa kiểm thử trên điện thoại; các giới hạn này được ghi trong báo cáo

**Tự đánh giá:** [8]/10

### Task 3: Database Integration

- **Tuần:** Tuần 2

**Công việc đã làm:**

- Kiểm thử API và dữ liệu động; sửa test API client sau khi chuyển sang Render (branch `fix/frontend-api-tests`)

**Tự đánh giá:** [8]/10

### Task 4: Optimization

- **Tuần:** Tuần 2–3 (21/11 – 29/11/2026)

**Công việc đã làm:**

- Lighthouse audit lần 1 (`docs/optimization/lighthouse/`)
- Tối ưu: font không chặn render, khai báo kích thước ảnh, ưu tiên ảnh LCP; nén logo sang WebP dùng `<picture>` kèm PNG dự phòng (issue #43, PR #44); đo lại và ghi kết quả trước/sau
- Google Analytics 4 (17 sự kiện gameplay) và Sentry Frontend kèm wrapper ghi lỗi API, 10 test; chuyển sang Sentry Browser SDK tự host (issue #27, PR #28); ảnh bằng chứng Sentry/GA4 (issue #37)
- Đo Lighthouse trên bản production ngày 29/11/2026 cho Home, Gameplay, Game Complete (issue #64, PR #80): mobile 71 / 74 / 75, desktop 99 / 98 / 99

**Khó khăn gặp phải:**

- Điểm Performance mobile mới đạt 71–75 do Total Blocking Time còn cao (500–590 ms); hạn chế này được ghi trung thực trong README 4(a)

**Tự đánh giá:** [9]/10

### Task 5: Peer Review

- **Tuần:** Tuần 3 (26/11 – 29/11/2026)

**Công việc đã làm:**

- Review nhóm #2 (Thai Tu Fashion) cùng M3: https://github.com/huynhsy986-droid/thai_tu_fashion/issues/51

**Tự đánh giá:** [8]/10

## 3. Tổng kết đóng góp

- **Tóm tắt (3–5 câu):** Kiểm thử và giám sát chất lượng: chạy báo cáo test thủ công 19 ca, đo và tối ưu hiệu năng bằng Lighthouse (WebP logo, font, LCP), tích hợp Google Analytics 4 và Sentry Frontend, sửa các lỗi liên kết giữa Frontend và backend sau khi chuyển sang Render.
- **Ước lượng đóng góp cho nhóm:** ~[25]%
- **Tự đánh giá tổng thể:** [9]/10
