# Báo cáo cá nhân — Hoàng Nhật Anh - 2A202603183

## 1. Thông tin thành viên

- Họ tên: Hoàng Nhật Anh
- MSSV: 2A202603183
- Email: hnathpt@gmail.com
- STT trong nhóm: 2
- Khúc phụ trách (frame): 4–9
- Vai trò trong nhóm: Giữ guideline và ghi sổ quyết định

## 2. Phần việc phụ trách

Em phụ trách khúc 4–9, đối chiếu frame 4 với Duy và frame 9 với Cường. Khi ghép, nhóm lấy frame 4 từ khúc của Duy và frame 5–9 từ khúc của em. Em cũng phụ trách kiểm chéo khúc 9–15 của Cường và ghi các trường hợp cần thống nhất về lớp, kích thước, hướng và ID.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12).** Bản sao lưu CVAT ban đầu của em có 25 khối ở frame 0 và 26 khối ở frame 12. Khi đối chiếu với các bạn, em ghi lại chênh lệch về số người ở mép ảnh và xe đỗ bị che. Với các trường hợp này, cần kiểm tra cả ảnh camera, khoảng cách 40 m và ngưỡng 10 điểm LiDAR.
- **Phase 1 (cuboid).** Em phát hiện cả 25 khối ở frame 6 còn nguyên tọa độ của frame 5 do em sao chép sang. Em yêu cầu kiểm tra lại theo đám mây điểm riêng của frame 6. Bản cá nhân dùng để đối chiếu có 89 khối trong sáu frame. Bản nhóm sau thống nhất có 95 khối trong cùng khúc, trong đó 78 khối ở frame 5–9 được đưa vào bản ghép.
- **Kiểm chéo và sửa lỗi.** Em ghi lại năm quyết định trên nhánh cá nhân. Ở frame 9, em ghi nhận ba người đã ra khỏi ảnh và xe đỗ gần (31,7 m, 6,3 m) cần giữ. Với xe VW xanh, nhóm chốt lớp `Van`, kích thước 4,78 × 1,90 × 1,93 m và hướng về camera. Cường thực hiện phần đồng bộ bốn khúc theo phân công của nhóm.
- **Phase 2 (tracking và `gid`).** Em ghi lại cách nhận diện ba người đi cạnh nhau khi bản cũ bị đảo ID từ frame 7. Áo xanh đậm là 10, áo đen là 11 và áo kẻ là 12. Bản cá nhân có 17 track. Sau khi Cường dựng lại track, khúc 4–9 có 18 track với 100 lượt hiện diện, gồm 5 lượt đánh dấu `Occluded`. Xe đỗ gần (31,7 m, 6,3 m) mang mã tạm 20 trong bản cá nhân và mã 17 trong sổ ID cuối của nhóm.

## 4. Bằng chứng

- [Bản Phase 1 trước kiểm chéo](https://github.com/basduy05/K5-L2-Lab-Day26-2A202603192-NguyenBaDuy-Sequence-Tracking-ID/blob/e5fe1736b666b1ae20fba21f074e2d34554c5315/nop_bai/p1/goc/2.json) được lưu trong commit `e5fe173` trên nhánh cá nhân trước mốc `Phase 1`. Nhóm bổ sung [bản sao nguyên vẹn](../../nop_bai/p1/goc/2.json) vào nhánh chính ở commit `3afdd6d` sau mốc khóa.
- [Bản Phase 2 trước kiểm chéo](../../nop_bai/p2/goc/2.json) trùng với [bản lưu cùng commit](https://github.com/basduy05/K5-L2-Lab-Day26-2A202603192-NguyenBaDuy-Sequence-Tracking-ID/blob/e5fe1736b666b1ae20fba21f074e2d34554c5315/nop_bai/p2/goc/2.json). Hai bản cá nhân có hỗ trợ tự động và giữ nguyên trường `source=auto`.
- Bản sau thống nhất gồm [cuboid Phase 1](../../nop_bai/p1/2.json) và [track Phase 2](../../nop_bai/p2/2.json). [Báo cáo nhóm](group_report.md) mô tả cách Cường dùng script để đồng bộ dữ liệu.
- Các trường hợp em ghi trên [nhánh cá nhân](https://github.com/basduy05/K5-L2-Lab-Day26-2A202603192-NguyenBaDuy-Sequence-Tracking-ID/blob/e5fe1736b666b1ae20fba21f074e2d34554c5315/QUYET_DINH.md) có thể đối chiếu với [sổ quyết định](../../QUYET_DINH.md), [biên bản kiểm chéo](../../KIEM_CHEO.md) và [sổ ID nhóm](../../SO_ID.csv).

## 5. Tự đánh giá và bài học rút ra

Điểm em cần cải thiện là kiểm tra từng khối ngay sau khi sao chép sang frame kế tiếp. Ở frame 6, số khối vẫn bằng frame 5 nên chỉ đếm số lượng sẽ không phát hiện được lỗi. Lần sau em sẽ kiểm tra đáy và hướng khối ở cả ba hình chiếu trước khi chuyển frame. Với những người đi sát nhau, em sẽ đối chiếu màu áo với quỹ đạo qua nhiều frame để tránh đổi ID khi hai tâm khối ở gần nhau.
