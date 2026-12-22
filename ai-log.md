# Nhật ký giao việc (Bài 12)

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 (Cách 1 — tả bằng lời) | Dựng thẻ phòng họp dạng lưới, nền trắng, viền xám nhạt, tên phòng bên trái, badge số lịch hôm nay bên phải, dòng sức chứa và nút đỏ "Đặt phòng này". | Đề xuất cấu trúc HTML/CSS tương đối nhưng thiếu nhất quán về màu đỏ và style badge trạng thái 0 lịch. | So sánh trực tiếp với `ex12/mockups/mockup-v2.png`. |
| 2 (Cách 3 — lưu vào dự án) | Đọc `docs/design/mockup-v2.png` và `docs/design/README.md`, dựng thẻ phòng dùng dữ liệu thật từ `/api/rooms` và không dựng các phần ngoài yêu cầu. | Đúng bố cục, đúng màu đỏ chủ đạo, không bịa ảnh phòng hay tab `Tổng quan`. | Đối chiếu bảng so sánh và danh sách phần không dựng trong `answers.md`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Khi chỉ đưa ảnh mockup mà không có ghi chú phạm vi, agent dễ dựng thêm tab `Tổng quan`, avatar người dùng và ảnh minh họa giả.
- Phát hiện bằng cách nào: Đối chiếu từng phần trên `mockup-v2.png` với schema bảng `rooms` (`id`, `name`, `capacity`).
- Đã xử lý và kiểm lại ra sao: Ghi rõ các phần **không dựng** vào cả `docs/design/README.md` và `answers.md`.
