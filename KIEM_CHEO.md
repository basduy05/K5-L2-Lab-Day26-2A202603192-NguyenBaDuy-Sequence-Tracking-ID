# Biên bản kiểm chéo

Các dòng dưới đây là kết quả so sánh tệp bằng `tools/ghep.py` trên nhánh nháp STT 2 với dữ liệu nhóm tại `9c167d1`. Cột người kiểm ghi phân công. Chủ khúc cần xem lại hình chiếu và xác nhận trước khi đánh dấu đã sửa.

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| 1 | Duy → Nhật Anh | 4 | Xe tại (37,4 / 3,5) và (39,7 / 3,4) | Hai tâm cách nhau trên 2 m. Duy kiểm hướng hai xe gid 13 và 7 tại frame gối. | STT 2 đã căn Van về 180°. Chờ Duy kiểm bản STT 1 |
| 1 | Nhật Anh → Cường | 9 | Xe xanh gần (33,1 / 3,5) | Trước đây STT 2 ghi Van, STT 3 ghi Car. | Cả hai tệp Phase 1 hiện ghi Van, cùng cỡ 4,78 × 1,90 × 1,93 m |
| 1 | Nhật Anh → Cường | 9 | Xe đỗ gần (31,7 / 6,3) | Chiều rộng hiện tại là 1,56 m và 1,64 m. | Đã hết cảnh báo kích thước, cần xác nhận độ khít trên ảnh |
| 1 | Nhật Anh → Cường | 9 | Cyclist gần (20,3 / 4,1) | Chiều dài 1,39 m và 2,00 m. Kiểm tra cả người và hai bánh xe. | Chờ đối chiếu |
| 1 | Nhật Anh → Cường | 9 | Truck gần (33,1 / 0,3) | Chiều dài 6,01 m và 8,11 m. Cần xác định đầu và đuôi xe ở frame thấy rõ. | Chờ đối chiếu |
| 1 | Nhật Anh → Cường | 9 | Sáu người đi bộ | Có ít nhất một chiều lệch trên 15% ở mỗi cặp. Các tâm gần (14,7 / −6,0), (33,0 / −3,8), (23,1 / 8,5), (33,3 / −4,6), (33,2 / −5,4), (23,1 / 8,0). | Chờ đối chiếu |
| 1 | Nhật Anh → Cường | 15 | Xe xanh gần (27,3 / 3,8) | Trước đây STT 3 ghi Car, STT 4 ghi Van. | Hai chủ khúc hiện cùng ghi Van ở Phase 1 |
| 2 | Nhật Anh → Cường | 9 | Người đi bộ, gid 11 và 12 | Hai cặp tâm gần nhau có gid đảo thứ tự giữa STT 2 và STT 3. Thứ tự được xác định theo màu áo và quỹ đạo ở frame 3–10. | STT 2 đúng thứ tự 10 xanh đậm, 11 đen, 12 kẻ. Bản nhóm còn đảo 11 và 12 từ frame 7 |

## Kết quả đối chiếu theo sổ quyết định

- STT 2 có 13 khối ở frame 9 trong cả hai phase. Ba người đã ra ngoài ảnh không có trong tệp STT 2 nhưng vẫn còn trong bản nhóm tại `9c167d1`.
- Xe đỗ gần (31,7 / 6,3) được giữ ở frame 4, 5, 8 và 9 với mã mới 20 trên bản STT 2. Chờ đối chiếu với sổ ID nhóm.
- Cả ba người đi về phía camera có hướng khoảng −173° trong bản STT 2. Giữ nguyên góc này để tránh xoay ngược lần nữa.

## Phạm vi đã so sánh

Ở frame 9, công cụ ghép được 13 cặp từ hai tệp Phase 1 của STT 2 và 3. Còn 8 cặp lệch kích thước và không còn cặp khác lớp. Ở frame 15, STT 3 và 4 có 10 cặp, trong đó 6 cặp lệch kích thước và không còn cặp khác lớp. Các giá trị trong bảng dùng đơn vị mét và được làm tròn để tra vị trí.

Trong tệp Phase 1 của STT 3 có 84 cuboid từ frame 9–15. Phép đếm trên point cloud cho thấy mỗi khối chứa ít nhất 32 điểm. Cần dùng ảnh camera để kiểm tra vật nào thuộc phạm vi gán và tránh đếm lẫn điểm của vật bên cạnh.
