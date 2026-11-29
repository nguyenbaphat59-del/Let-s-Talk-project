# Self-Report — Final Project

## 1. Thông tin cá nhân

| | |
|---|---|
| Họ tên | Võ Duy Anh |
| GitHub | https://github.com/tuananhvo588-design |
| Nhóm | Nhóm 3 |
| Vai trò trong nhóm | M2 — Frontend Developer (UI/UX) |

## 2. Công việc theo Task

### Task 1: Planning & Setup

- **Tuần:** Tuần 1 (20/11 – 22/11/2026), bổ sung 26/11 – 27/11/2026

**Công việc đã làm:**

- Thiết kế wireframe 5 trang (desktop + mobile) bằng Google Stitch, không dùng Figma (`docs/wireframes/`, issue #39)
- Lập biên bản họp duyệt wireframe bổ sung và bảng đối chiếu wireframe với giao diện thật trong README 2(a) (`docs/meetings/`, issue #53)

**Tự đánh giá:** [9]/10

### Task 2: UI Implementation

- **Tuần:** Tuần 1–2

**Công việc đã làm:**

- Xây dựng prototype 5 trang HTML/CSS/JS (commit `738ed76`)
- Design system: tokens, glass panel, button, animation (`frontend/css/site.css`, `gameplay.css`, `docs/DESIGN-SYSTEM.md`)
- Responsive mobile/tablet/desktop với hơn 40 media query; hỗ trợ reduced-motion
- Tương tác: chọn chủ đề/độ dài, intro, roulette, Pick Your Fate, modal Exit/End/Rules
- Cài Tailwind CSS v4 và chuyển phần Game Complete sang utility class (issue #41, PR #42)
- Thêm trạng thái loading ở Gameplay khi chờ API (issue #47, PR #69)

**Khó khăn gặp phải:**

- Tailwind mới áp dụng cho trang Game Complete; Home, About, How to Play chưa chuyển do không đủ thời gian (README 2(b))

**Tự đánh giá:** [8]/10

### Task 3: Database Integration

- **Tuần:** Tuần 2

**Công việc đã làm:**

- Phối hợp M3 hiển thị dữ liệu động trên Home và Gameplay

**Tự đánh giá:** [8]/10

### Task 4: Optimization

- **Tuần:** Tuần 2–3

**Công việc đã làm:**

- Review để bản tối ưu Lighthouse không làm thay đổi giao diện (so sánh ảnh trước/sau)

**Tự đánh giá:** [8]/10

### Task 5: Peer Review

- **Tuần:** Tuần 3 (26/11 – 29/11/2026)

**Công việc đã làm:**

- Review nhóm #1 (FocuSpace, issue #164) cùng M1
- Xử lý feedback nhận được: issue #47 của nhóm Thai Tu Fashion (PR #69, #70) và issue #71 của nhóm FocusFlow (PR #79). Các góp ý chưa kịp làm được ghi rõ là "Hoãn" kèm lý do, trong đó phần kiểm tra giao diện mobile của #47 hoãn lại
- Sửa bảng xử lý feedback ở README 5(b) (issue #74, PR #75)

**Tự đánh giá:** [8]/10

## 3. Tổng kết đóng góp

- **Tóm tắt (3–5 câu):** Frontend từ wireframe đến prototype hoàn chỉnh: thiết kế wireframe, giao diện 5 trang, design system, responsive và các tương tác của game. Thiết lập Tailwind và chuyển trang Game Complete, thêm trạng thái loading, đồng thời xử lý và ghi lại feedback nhận được từ các nhóm khác.
- **Ước lượng đóng góp cho nhóm:** ~[25]%
- **Tự đánh giá tổng thể:** [9]/10
