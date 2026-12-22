# Báo cáo phân tích cách đưa mockup vào dự án (Bài 12)

## 1. So sánh các cách đưa thiết kế cho agent

| Tiêu chí | Cách 1: Tả bằng lời trong chat | Cách 2: Dán ảnh vào chat | Cách 3: Lưu vào dự án (`docs/design/mockup-v2.png` + `README.md`) |
| :--- | :--- | :--- | :--- |
| **Độ giống thiết kế** | Thấp–trung bình (dễ lệch màu đỏ, bo góc, bố cục badge) | Cao (agent nhìn trực tiếp ảnh) | **Cao nhất** (có cả ảnh gốc lẫn ghi chú nguồn, quy ước dữ liệu thật) |
| **Phần thừa** | Dễ bị agent tự suy diễn thêm/bớt chi tiết | Dễ dựng cả tab `Tổng quan`, avatar, ảnh phòng giả vì chỉ nhìn ảnh | **Ít nhất** vì `README.md` ghi rõ phần nào không dựng |
| **Công phải làm** | Tốn nhiều lượt sửa đi sửa lại | Nhanh ở 1 phiên, nhưng phải dán lại mỗi khi mở hội thoại mới | Tốn 1 lần tạo `docs/design/` và `README.md`, dùng lại mãi |
| **Đồng đội dùng lại được không?** | Không (nằm rải rác trong chat cá nhân) | Không (mất khi sang hội thoại/máy khác) | **Có** (nằm trong Git repo, ai clone về cũng đọc được) |

## 2. Cách đã chọn
- **Chọn Cách 3:** lưu ảnh mockup đã chốt vào `docs/design/mockup-v2.png` kèm `docs/design/README.md` ghi rõ tên màn, nguồn, ngày lấy và phạm vi dữ liệu thật.
- **Lý do:** Đảm bảo độ giống cao, giảm phần thừa, và toàn bộ thành viên trong nhóm lẫn các hội thoại agent sau này đều tham chiếu được từ cùng một nguồn chuẩn trong Git.

## 3. Các phần trên mockup **không dựng** và lý do

| Phần trong `mockup-v2.png` | Lý do không dựng |
| :--- | :--- |
| Tab **Tổng quan** trên thanh điều hướng | Không có yêu cầu nghiệp vụ hay API dashboard; mockup không phải danh sách tính năng. |
| Khối thông tin **Nguyễn Minh Anh / Quản lý vận hành** (avatar góc phải) | Ứng dụng `starter-booking-app` chưa có hệ thống đăng nhập/hồ sơ người dùng. |
| **Ảnh chụp từng phòng họp** | Bảng `rooms` trong SQLite chỉ có `id`, `name`, `capacity`, không có cột lưu ảnh hay tải ảnh. |
| Số lượng phòng mẫu **6 phòng** (Sao Mai, Titan, Sáng Tạo...) | Phải dùng **dữ liệu thật** từ API `/api/rooms` (Phòng Sen, Phòng Trúc, Phòng Mai). |
