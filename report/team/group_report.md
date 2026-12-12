# Báo cáo đối chiếu dữ liệu nhóm — Day 26

Nhóm T005 — Crack The Egg, L2. Xem phân công trong [TEAM.md](../../TEAM.md).

## Phase 1

Đối chiếu bốn tệp theo khúc ở commit `030c8bd` bằng `tools/ghep.py`. Bản ghép lại trước sửa có 277 cuboid. Sau khi đồng bộ hai frame gối theo `nop_bai/p1/3.json` của Đức Cường, bản ghép có **275 cuboid trên đủ 25 frame** và thay cho `p1/nhom.json` cũ có 347 cuboid.

| Frame gối | Cặp STT | Số chỗ lệch trước | Số chỗ lệch sau |
|---:|---|---:|---:|
| 4 | 1 và 2 | 0 | 0 |
| 9 | 2 và 3 | 7 | 0 |
| 15 | 3 và 4 | 8 | 0 |
| **Tổng** | | **15** | **0** |

### Ba ca cần rà trên CVAT

1. **Frame 9, danh sách vật.** Bản STT 2 có ba `Pedestrian` gần mép phải mà bản STT 3 không có. Bản STT 3 có thêm một `Car` ở gần `(31,7; 6,3)` m. Đồng bộ theo STT 3 đưa tổng frame này từ 15 xuống 13 khối. Khi rà, đối chiếu phần xuất hiện trong ảnh và số điểm LiDAR ở mép ảnh.
2. **Frame 9, hướng người đi bộ.** Ba khối `Pedestrian` có hướng lệch trên 15°. Bản ghép dùng hướng của STT 3. Dùng các frame liền kề để xác định hướng của từng người khi rà.
3. **Frame 15, lớp xe và kích thước.** Xe quanh `(27,3; 3,8)` m mang nhãn `Car` ở STT 3 và `Van` ở STT 4. Bảy khối khác lệch kích thước trên 15%. Các tệp đã lấy lớp và hình học từ STT 3. Việc xác nhận cần dựa vào ảnh camera và ba hình chiếu LiDAR.

### Đề xuất bổ sung guideline

- Với vật ở mép ảnh, ghi rõ lý do giữ hay bỏ dựa trên phần còn thấy trong ảnh và ngưỡng 10 điểm LiDAR, rồi thống nhất `truncated` ở frame gối.
- Với `Pedestrian`, xem chuyển động ở hai frame lân cận và kiểm tra đầu mũi cuboid trước khi ghép.
- Với ca `Car` / `Van`, dùng kiểu thân xe và ảnh rõ nhất trong chuỗi. Chốt lớp, kích thước và frame dùng để đối chiếu trong sổ quyết định.

Xem từng chỗ lệch trong [KIEM_CHEO.md](../../KIEM_CHEO.md). Kết quả 0 là kết quả so sánh tệp tại frame gối. Phase 1 còn thiếu bản xuất cá nhân `goc/1.json` và `goc/2.json`. Trong `p1/4.json` trước sửa, 102 cuboid có `source=auto`, cần đối chiếu yêu cầu gán tay của lab khi chốt dữ liệu.

## Phase 2

Bản cũ ghép được 19 track với 347 khối theo frame, tính cả khối nội suy. So với Phase 1 vừa đồng bộ, 117 khối trùng frame, lớp và toàn bộ tham số cuboid khi làm tròn 6 chữ số thập phân. Kết quả 0 lệch ở frame gối của bản Phase 2 cũ chỉ áp dụng cho các tệp cùng nguồn cũ. Phase 2 cần dựng lại sau khi chốt Phase 1. Còn thiếu cả bốn bản xuất cá nhân trước kiểm chéo trong `p2/goc/` và bốn báo cáo cá nhân.
