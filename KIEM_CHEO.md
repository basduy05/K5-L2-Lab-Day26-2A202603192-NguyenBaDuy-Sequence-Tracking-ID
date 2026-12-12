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

Chạy lại `tools/ghep.py` sau khi sửa: 0 chỗ lệch tại các frame gối 4, 9 và 15. Các dòng trên ghi nhận đối chiếu tệp và đồng bộ kỹ thuật. Việc kiểm hình học trên CVAT vẫn cần thành viên xác nhận.
