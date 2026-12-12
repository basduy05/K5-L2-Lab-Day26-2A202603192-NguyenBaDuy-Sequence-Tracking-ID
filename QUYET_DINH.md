# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 1 | Frame 9, danh sách vật và hướng người đi bộ | Dùng bản nào để đồng bộ hai khúc `4–9` và `9–15`? | Theo yêu cầu đối chiếu, dùng nguyên frame 9 trong `p1/3.json` của Đức Cường làm chuẩn cho `p1/2.json`. Frame này còn 13 cuboid sau đồng bộ. | Ghi từ đối chiếu tệp |
| 2 | Frame 15, kích thước cuboid và đối tượng `Car` / `Van` | Dùng bản nào để đồng bộ hai khúc `9–15` và `15–24`? | Dùng nguyên frame 15 trong `p1/3.json` làm chuẩn cho `p1/4.json`, gồm nhãn `Car` ở tâm khoảng `(27,3; 3,8)`. Nhãn này được ghi theo bản tham chiếu, cần đối chiếu ảnh camera khi kiểm hình học. | Ghi từ đối chiếu tệp |
| 3 | Frame 1–22, xe VW xanh lam (gid 13) | `Car` hay `Van`? | `Van`, vì là xe minibus cỡ nhỏ theo GUIDELINE mục 1. Hướng khoảng 180°. Kích thước ban đầu 4,78 × 1,90 × 1,93 m, bản xuất lại 4,79 × 1,89 × 1,92 m. Thay cho phần nhãn `Car` ở dòng 2. | STT 3 (đề xuất, nhóm giao sửa) |
| 4 | Frame 0–24, nhóm 3 người ở xa (gid 10, 11, 12) | Hướng nào, ai là 11 và 12? | Cả ba đi về phía camera nên hướng 180°. 10 là áo xanh đậm, 11 là áo đen, 12 là áo kẻ. Thứ tự này giữ nguyên cả chuỗi; bản cũ tráo 11 và 12 từ frame 7. | STT 3 (đề xuất, nhóm giao sửa) |
| 5 | Frame 0–24, xe đen đỗ thứ ba (gid 17) | Giữ hay bỏ? | Giữ, lớp `Car`, ở các frame có từ 10 điểm LiDAR. Frame 7 và 17–20 bị che: Phase 1 không gán, Phase 2 nội suy với Occluded. | STT 3 (đề xuất, nhóm giao sửa) |
| 6 | Frame 0–15, vật ngoài ảnh camera | Có gán không? | Không, theo GUIDELINE mục 1. Người ở mép phải được bỏ từ frame họ ra khỏi ảnh. | STT 3 (đề xuất, nhóm giao sửa) |
| 7 | Frame 0–24, xe buýt (gid 9) | Lớp và kích thước? | `Truck`, do bộ nhãn không có lớp xe buýt. Kích thước ban đầu 8,11 × 2,60 × 2,90 m, bản xuất lại 8,13 × 2,61 × 2,91 m. Chiều dài là ước lượng vì chỉ thấy đuôi xe. | STT 3 (đề xuất, nhóm giao sửa) |
| 8 | Frame 17–24, hai người ở xa (gid 18, 19) | Có gán không? | Có, khi đủ 10 điểm. Bổ sung frame 17, đánh dấu `uncertain`. | STT 3 (đề xuất, nhóm giao sửa) |
