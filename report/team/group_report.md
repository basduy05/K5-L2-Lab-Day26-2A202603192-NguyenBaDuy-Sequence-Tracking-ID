# Báo cáo nhóm — Day 26

Nhóm T005 — Crack The Egg, L2. Phân công trong [TEAM.md](../../TEAM.md).

## Kết quả

| | Phase 1 | Phase 2 |
|---|---:|---:|
| Số lượng trong bản ghép | 310 cuboid | 20 Track |
| Chỗ lệch trước khi thống nhất | 15 | không đo lại trên cùng dữ liệu |
| Chỗ lệch sau khi thống nhất | 0 | 0 |

Số 15 đo ở commit `030c8bd` bằng `tools/ghep.py`: frame 4 có 0, frame 9 có 7, frame 15 có 8. Bản ghép khi đó có 277 cuboid. Frame 4 không lệch vì `1.json` và `2.json` lúc đó lấy từ cùng một bản, nên số 0 này không chứng tỏ hai người gán độc lập mà giống nhau.

Phase 2 được dựng lại từ Phase 1 đã thống nhất, nên 0 chỗ lệch là kết quả của cách dựng, không phải của bốn bản gán độc lập.

## Cách làm và việc dùng AI

- Sau khi đối chiếu, nhóm giao STT 3 sửa thống nhất cả bốn khúc.
- Các tệp `nop_bai/p1/1–4.json`, `nop_bai/p2/1–4.json` và hai tệp `nhom.json` được sửa và dựng bằng script do công cụ AI (Claude) viết và chạy, dựa trên point cloud và ảnh camera của đề. Không dùng nhãn KITTI hay mô hình nhận diện vật.
- Theo STT 3, Coach đã cho phép sửa trực tiếp cuboid. `RULES.md` quy định gán tay trên CVAT, nên nhóm nêu rõ điểm này để Coach xét.
- Bản gốc cá nhân trong `goc/` không bị sửa.

## Ba ca khó

1. **Nhóm 3 người ở xa, gid 10, 11, 12.** Ba người đi sát nhau về phía camera. Bản cũ đặt ngược hướng và tráo gid 11 với 12 từ frame 7. Point cloud frame 3–10 cho thấy ba cụm không cắt qua nhau, ảnh camera cho thấy thứ tự áo xanh đậm, áo đen, áo kẻ.
2. **Xe VW, gid 13.** Hai khúc gán `Car`, một khúc gán `Van`. Nhóm chọn `Van` theo GUIDELINE và dùng một cỡ cho cả Track.
3. **Xe đen đỗ thứ ba, gid 17.** Xe bị che nhiều lần. Phase 1 chỉ gán frame có từ 10 điểm. Phase 2 giữ một Track, đặt Occluded ở frame 7 và 17–20.

## Đề xuất bổ sung guideline

- Nêu lớp cho xe buýt. Bộ nhãn hiện không có, nhóm tạm dùng `Truck`.
- Nêu rõ cách xử lý vật nằm ngoài ảnh camera nhưng vẫn có nhiều điểm LiDAR.
- Chốt kích thước mỗi vật ở frame thấy rõ nhất trước khi chia khúc.

## Hạn chế

- Chiều dài xe buýt là ước lượng vì chỉ thấy đuôi xe.
- Các khối đánh dấu `uncertain` và khối ở xa có ít điểm, cần xem lại trên CVAT.
- Xem từng lỗi trong [KIEM_CHEO.md](../../KIEM_CHEO.md) và từng quy ước trong [QUYET_DINH.md](../../QUYET_DINH.md).
