# Báo cáo nhóm — Day 26

Nhóm T005 — Crack The Egg, L2. Phân công trong [TEAM.md](../../TEAM.md).

## Kết quả

| Chỉ tiêu | Phase 1 | Phase 2 |
|---|---:|---:|
| Số lượng trong bản ghép cuối | 310 cuboid | 20 Track |
| Chỗ lệch khi ghép thử từ bản lưu và bản nháp lịch sử | 66 | 36 |
| Chỗ lệch sau khi thống nhất | 0 | 0 |

Nhóm chạy lại [công cụ ghép](../../tools/ghep.py) với bốn đầu vào mỗi phase theo bảng nguồn bên dưới. Khi thiếu bản gốc cá nhân, phép so sánh dùng tệp của cùng STT trong lịch sử Git. Một vật có thể phát sinh nhiều dòng chênh lệch.

### Phase 1 theo frame gối

| Frame gối | Trước | Sau | Loại chính |
|---|---:|---:|---|
| 4 | 20 | 0 | 10 kích thước, 6 vật chỉ một người gán, 4 hướng |
| 9 | 23 | 0 | 10 kích thước, 9 vật chỉ một người gán, 3 hướng, 1 lớp |
| 15 | 23 | 0 | 11 vật chỉ một người gán, 8 kích thước, 3 hướng, 1 lớp |

### Phase 2 và các mốc đối chiếu

Phase 2 lệch 17 chỗ ở frame 4 và 18 chỗ ở frame 9, trong đó gid 11 và 12 bị tráo ở frame 9. Dòng còn lại ghi nhận `gid 13` có hai lớp Car và Van. Frame 15 không lệch vì hai khúc 3 và 4 dùng cùng bản nháp Phase 2.

Ở lần ghép từ bốn tệp làm việc tại commit `030c8bd`, Phase 1 có 277 khối và 15 chỗ lệch, gồm 7 ở frame 9 và 8 ở frame 15. Frame 4 dùng cùng bản nháp ở hai khúc. Lần đó dùng bộ đầu vào khác với lần đối chiếu 66 chỗ lệch ở trên.

Sau khi thống nhất, cả hai bản ghép đều khớp với `nhom.json` của từng phase trên 25 frame. Kết quả 0 chỗ lệch chỉ phản ánh mức độ nhất quán giữa các tệp sau khi nhóm đã đồng bộ.

## Nguồn dữ liệu

| STT | Đầu vào đối chiếu Phase 1 | Đầu vào đối chiếu Phase 2 |
|---|---|---|
| 1 · Duy | Bản nháp chung [`3ccd0f3` · STT 1](https://github.com/basduy05/K5-L2-Lab-Day26-2A202603192-NguyenBaDuy-Sequence-Tracking-ID/blob/3ccd0f3febc275cc403e7d86eb3792befaad2d4b/nop_bai/p1/1.json), 59 khối | Bản nháp chung [`c879875` · STT 1](https://github.com/basduy05/K5-L2-Lab-Day26-2A202603192-NguyenBaDuy-Sequence-Tracking-ID/blob/c879875c857062195d0787f65330f3e586537189/nop_bai/p2/1.json) |
| 2 · Nhật Anh | [Bản lưu 89 khối](../../nop_bai/p1/goc/2.json) | [Bản lưu 17 track](../../nop_bai/p2/goc/2.json) |
| 3 · Cường | [Bản lưu 172 khối](../../nop_bai/p1/goc/3.json), gồm 148 khối ở frame 9–15 | Bản nháp chung [`c879875` · STT 3](https://github.com/basduy05/K5-L2-Lab-Day26-2A202603192-NguyenBaDuy-Sequence-Tracking-ID/blob/c879875c857062195d0787f65330f3e586537189/nop_bai/p2/3.json) |
| 4 · Hùng | [Bản lưu 112 khối](../../nop_bai/p1/goc/4.json), gồm 84 khối ở frame 15–24 | Bản nháp chung [`c879875` · STT 4](https://github.com/basduy05/K5-L2-Lab-Day26-2A202603192-NguyenBaDuy-Sequence-Tracking-ID/blob/c879875c857062195d0787f65330f3e586537189/nop_bai/p2/4.json) |

Trong `goc/` còn thiếu bản cá nhân của STT 1 ở Phase 1 và của STT 1, 3, 4 ở Phase 2. Các tệp nháp trong bảng chỉ dùng để đối chiếu. Bản Phase 1 của STT 2 đã lưu ở `e5fe173` trước mốc khóa và được bổ sung nguyên vẹn vào `main` ở `3afdd6d` sau mốc khóa.

## Cách làm và việc dùng AI

- Sau khi đối chiếu, nhóm giao STT 3 sửa thống nhất cả bốn khúc.
- Các tệp `nop_bai/p1/1–4.json`, `nop_bai/p2/1–4.json` và hai tệp `nhom.json` được sửa và dựng bằng script do công cụ AI (Claude) viết và chạy, dựa trên point cloud và ảnh camera của đề. Không dùng nhãn KITTI hay mô hình nhận diện vật.
- Theo STT 3, Coach đã cho phép sửa trực tiếp cuboid. `RULES.md` quy định gán tay trên CVAT, nên nhóm nêu rõ điểm này để Coach xét.
- Bản gốc cá nhân trong `goc/` không bị sửa.

Theo ghi chú của nhóm, trường `source` trong bản nháp Phase 2 đã được sửa ở các tệp của STT 1, 3 và 4. Khi tạo track, `tools/ghep.py` gán cùng giá trị `source` cho các track đầu ra. Để xác định nguồn gán cần đối chiếu cả bản lưu và lịch sử chỉnh sửa.

## Ba ca khó

1. **Nhóm 3 người ở xa, gid 10, 11, 12.** Ba người đi sát nhau về phía camera. Bản cũ đặt ngược hướng và tráo gid 11 với 12 từ frame 7. Point cloud frame 3–10 cho thấy ba cụm không cắt qua nhau, ảnh camera cho thấy thứ tự áo xanh đậm, áo đen, áo kẻ.
2. **Xe VW, gid 13.** Các khúc gán lẫn `Car` và `Van`. Nhóm chọn `Van` theo GUIDELINE và dùng một cỡ 4,78 × 1,90 × 1,93 m cho cả Track.
3. **Xe đen đỗ thứ ba, gid 17.** Xe bị che nhiều lần. Phase 1 chỉ gán frame có từ 10 điểm. Phase 2 giữ một Track, đặt `Occluded` ở frame 7 và 17–20. Mã 20 trong [sổ ID cuối](../../SO_ID.csv) thuộc xe nhỏ đỗ xa nhất.

## Đề xuất bổ sung guideline

- Nêu lớp cho xe buýt. Bộ nhãn hiện không có, nhóm tạm dùng `Truck`.
- Nêu rõ cách xử lý vật nằm ngoài ảnh camera nhưng vẫn có nhiều điểm LiDAR.
- Chốt kích thước mỗi vật ở frame thấy rõ nhất trước khi chia khúc.

## Hạn chế

- Chiều dài xe buýt là ước lượng vì chỉ thấy đuôi xe.
- Khối ở xa có ít điểm và các khối `uncertain` chưa được xem lại từng khối trên CVAT.
- Xem từng lỗi trong [KIEM_CHEO.md](../../KIEM_CHEO.md) và từng quy ước trong [QUYET_DINH.md](../../QUYET_DINH.md).
