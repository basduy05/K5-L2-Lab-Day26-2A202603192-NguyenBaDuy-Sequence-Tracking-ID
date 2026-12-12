# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| 1 | Đối chiếu tệp STT 2-3 | 9 | Pedestrian tại (14.4; -8.3) m | chỉ người 2 gán | Bỏ khỏi frame 9 theo bản tham chiếu |
| 1 | Đối chiếu tệp STT 2-3 | 9 | Pedestrian tại (14.7; -6.8) m | chỉ người 2 gán | Bỏ khỏi frame 9 theo bản tham chiếu |
| 1 | Đối chiếu tệp STT 2-3 | 9 | Pedestrian tại (14.8; -7.4) m | chỉ người 2 gán | Bỏ khỏi frame 9 theo bản tham chiếu |
| 1 | Đối chiếu tệp STT 2-3 | 9 | Car tại (31.7; 6.3) m | chỉ người 3 gán | Bổ sung vào frame 9 theo bản tham chiếu |
| 1 | Đối chiếu tệp STT 2-3 | 9 | Pedestrian tại (33.2; -4.6) m | hướng lệch quá 15 độ | Đồng bộ `p1/2.json` theo `p1/3.json` |
| 1 | Đối chiếu tệp STT 2-3 | 9 | Pedestrian tại (32.9; -3.8) m | hướng lệch quá 15 độ | Đồng bộ `p1/2.json` theo `p1/3.json` |
| 1 | Đối chiếu tệp STT 2-3 | 9 | Pedestrian tại (33.0; -5.3) m | hướng lệch quá 15 độ | Đồng bộ `p1/2.json` theo `p1/3.json` |
| 1 | Đối chiếu tệp STT 3-4 | 15 | Pedestrian tại (31.2; -4.2) m | kích thước lệch quá 15% | Đồng bộ `p1/4.json` theo `p1/3.json` |
| 1 | Đối chiếu tệp STT 3-4 | 15 | Pedestrian tại (30.8; -3.5) m | kích thước lệch quá 15% | Đồng bộ `p1/4.json` theo `p1/3.json` |
| 1 | Đối chiếu tệp STT 3-4 | 15 | Pedestrian tại (31.1; -4.9) m | kích thước lệch quá 15% | Đồng bộ `p1/4.json` theo `p1/3.json` |
| 1 | Đối chiếu tệp STT 3-4 | 15 | Car tại (27.3; 3.8) m | khác lớp: Car / Van | Đổi `Van` thành `Car` theo bản tham chiếu |
| 1 | Đối chiếu tệp STT 3-4 | 15 | Pedestrian tại (24.6; 8.3) m | kích thước lệch quá 15% | Đồng bộ `p1/4.json` theo `p1/3.json` |
| 1 | Đối chiếu tệp STT 3-4 | 15 | Pedestrian tại (24.4; 9.0) m | kích thước lệch quá 15% | Đồng bộ `p1/4.json` theo `p1/3.json` |
| 1 | Đối chiếu tệp STT 3-4 | 15 | Car tại (31.3; 6.7) m | kích thước lệch quá 15% | Đồng bộ `p1/4.json` theo `p1/3.json` |
| 1 | Đối chiếu tệp STT 3-4 | 15 | Truck tại (39.2; 0.3) m | kích thước lệch quá 15% | Đồng bộ `p1/4.json` theo `p1/3.json` |
| 1 | Rà bằng script → STT 1, 2 | 1–8 | VW xanh lam | Khối lệch khỏi xe khoảng 1–2 m, thiếu ở frame 1 và 5, sai lớp | Đặt lại theo mặt trước xe, đổi `Van`, hướng 180° |
| 1 | Rà bằng script → STT 1, 2 | 0–8 | Người đạp xe | Thiếu ở frame 0–7 dù có 34–107 điểm; frame 8 lệch khoảng 1 m | Thêm và đặt lại theo đám điểm |
| 1 | Rà bằng script → STT 1, 2 | 0–8 | Nhóm 3 người ở xa | Hướng ngược 180°; thiếu cả ba ở frame 0 | Xoay 180°, thêm ở frame 0 |
| 1 | Rà bằng script → STT 1 | 0–5 | Cặp người sau dãy xe đỗ | Thiếu | Thêm, `occlusion` theo phần bị che |
| 1 | Rà bằng script → STT 1 | 0–5 | Mercedes đỗ thứ hai | Hướng ngược với các frame sau | Xoay về khoảng -175° |
| 1 | Rà bằng script → STT 1, 2 | 0–8 | Xe đen đỗ thứ ba | Thiếu | Thêm, trừ frame 7 chỉ có 8 điểm |
| 1 | Rà bằng script → STT 2 | 5–8 | Người ở mép phải | Đã ra khỏi ảnh camera | Bỏ 5 khối |
| 1 | Rà bằng script → STT 4 | 16–24 | Xe buýt, 5 người, VW | Kích thước khác với frame 15 | Đưa về một cỡ cho mỗi vật |
| 1 | Rà bằng script → STT 4 | 17–18 | Hai người ở xa, xe nhỏ xa nhất | Đủ 10 điểm nhưng chưa gán | Ban đầu thêm và đánh dấu `uncertain`. Xem kết quả rà 40 m bên dưới |
| 2 | Rà bằng script → Cả nhóm | 7–24 | gid 11 và 12 | Tráo ID từ frame 7 | Dựng lại Track, thứ tự ba người không đổi |
| 2 | Rà bằng script → Cả nhóm | 0–24 | gid 13 | Kích thước đổi từ 3,83 đến 4,53 m | Một cỡ cho cả Track |

## Rà lại theo khoảng cách

| Phase | Khúc | Frame | Vật | Kết quả đo | Đã sửa |
|---|---|---|---|---|---|
| 1 và 2 | 15–24 | 17–24 | Hai người, gid cũ 18 và 19 | Mép gần nhất cách gốc tọa độ trên 47 m | Bỏ 13 cuboid Phase 1 và hai track Phase 2 |
| 1 và 2 | 15–24 | 20–24 | Xe buýt, gid 9 | Không có điểm trong bán kính 40 m | Bỏ 5 cuboid và đặt `Outside` ở frame 20 |
| 1 và 2 | Các khúc liên quan | 1, 4–7, 16–19 | VW, xe nhỏ, xe buýt | Tâm ngoài 40 m nhưng có 25–545 điểm trong vùng | Giữ nguyên hình học của 9 khối |
| 2 | Cả bốn khúc | 4–24 | Xe nhỏ đỗ xa nhất | Dãy ID bị khuyết sau khi bỏ hai người | Đổi 20 thành 18 và cập nhật sổ ID |

Ở bản trước, Đức Cường phụ trách 11 trường hợp ghi “Rà bằng script”. [Báo cáo nhóm](report/team/group_report.md#cách-nhóm-đối-chiếu-và-sửa-nhãn) mô tả cách đối chiếu đám mây điểm với hình chiếu của các khối trên ảnh camera.

Theo nhóm, các khối đã được chỉnh tay trước khi xuất lại ngày 12/12/2026. Ghép lại bằng `tools/ghep.py` cho kết quả 0 chỗ lệch ở frame 4, 9 và 15 trong cả hai phase. Phép kiểm này chỉ so sánh các khúc tại frame gối.
