# Sổ quyết định

Nhóm T005 · Day 26 · Hoàng Nhật Anh (STT 2) ghi nhận. Các quyết định dưới đây áp dụng khi đối chiếu và ghép các khúc. Tọa độ (x, y) và kích thước tính bằng mét.

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 1 | Frame 3–10, ba người đi cạnh nhau ở xa | Ai mang mã 10, 11 và 12? | Áo xanh đậm giữ `gid 10`, áo đen giữ `gid 11`, áo kẻ giữ `gid 12`. Từ frame 7, sửa các đoạn bị đảo 11 và 12 theo màu áo. Giữ nguyên thứ tự ở đoạn đã đúng. | Nhật Anh |
| 2 | Ba người có `gid` 10–12 | Mũi khối hướng về đâu? | Cả ba đi về phía camera. Xoay 180° đối với khối đang chỉ ngược chiều, giữ tâm và kích thước. | Nhật Anh |
| 3 | VW xanh đi về phía camera, `gid 13` | Dùng lớp, kích thước và hướng nào? | Chốt `Van`, thống nhất với Hùng. Dùng dài × rộng × cao **4,78 × 1,90 × 1,93 m** ở mọi frame xe hiện diện. Không tăng dần chiều dài từ 3,83 lên 4,53 m. Ở frame 4, hướng đầu xe khoảng 180°. | Nhật Anh |
| 4 | Xe đỗ gần (31.7, 6.3) | Khi nào gán và dùng ID nào? | Giữ lớp `Car`. Chỉ gán khi xe hiện trên camera, trong 40 m và có ít nhất 10 điểm LiDAR của xe. Cấp một `gid` mới ở Phase 2, giữ cùng mã khi xe hiện lại. Bản STT 2 dùng mã 20, tách biệt với xe đỗ `gid 7`. | Nhật Anh |
| 5 | Frame 9, ba người ngoài ảnh | Có giữ khối khi còn điểm LiDAR? | Bỏ ba khối ở (14.4, −8.3), (14.7, −6.8) và (14.8, −7.4) vì người đã ra ngoài ảnh camera. Áp dụng điều kiện quan sát trong [GUIDELINE.md](GUIDELINE.md) cho cả hai phase. | Nhật Anh |

## Căn cứ và việc cần kiểm tra khi ghép

- **Nhận diện ba người.** Theo đối chiếu của nhóm, point cloud từ frame 3 đến 10 cho thấy ba người tách riêng, không đi cắt qua nhau. Ảnh camera ở frame 4, 6, 7 và 9 giữ cùng thứ tự màu áo. Tại frame 9, tâm gần (33.3, −4.6) thuộc áo đen và (33.2, −5.4) thuộc áo kẻ trong bản STT 2.
- **Duy kiểm tra frame 4.** Đối chiếu hướng đầu xe VW xanh `gid 13` và xe đỗ `gid 7` với các frame sau. Bản nhóm tại `030c8bd` ghi cả hai gần 0° ở frame 4, còn frame 6 lần lượt gần 179° và −176°. Duy phụ trách frame 4 trong bản ghép. Chưa có xác nhận Duy đã sửa.
- **Xe đỗ mới.** Bản STT 2 cập nhật có 12, 11, 23 và 52 điểm trong khối lần lượt ở frame 4, 5, 8 và 9. Vùng tham chiếu ban đầu ở frame 6 và 7 chỉ có 6 và 7 điểm. Giữ khối ở 4, 5, 8, 9. Không thêm khối ở 6, 7. Cường đối chiếu mã 20 với sổ ID toàn nhóm và các khúc tiếp theo.

## Dữ liệu hiệu chỉnh đang chờ thống nhất

Đếm trực tiếp trên bản sao lưu CVAT của STT 2 và hai bản gốc của STT 3, STT 4 tại `030c8bd`. Bản sao lưu CVAT của STT 2 có cả frame 0 và 12, được giữ riêng với tệp nháp 4–9. Chưa có bản gốc STT 1.

- Frame 0 có 25, 24 và 17 khối lần lượt ở STT 2, 3 và 4. Hai bản đầu có 19 người đi bộ, bản STT 4 có 11. Cần kiểm phạm vi camera và số điểm của từng người.
- Frame 12 có 26, 21 và 11 khối theo cùng thứ tự. Cần đối chiếu người đi bộ ở mép ảnh và xe đỗ bị che. Số lượng giữa các bản chỉ dùng để tìm vùng cần xem.
