# Báo cáo đối chiếu dữ liệu nhóm — Day 26

Nhóm T005 — Crack The Egg, L2. Danh sách bốn thành viên và phân công có trong [TEAM.md](../../TEAM.md).

| Phase | Kết quả ghép kiểm tra | Chênh lệch tại frame gối 4, 9, 15 |
|---|---|---:|
| 1 | 347 cuboid trên 25 frame. Bốn tệp theo khúc được trích từ bản nhóm review. | 0 trên các tệp trích xuất |
| 2 | 19 track ghép từ bốn tệp review, khớp bản nhóm review. `SO_ID.csv` được tính lại từ các frame hiện diện trong từng track. | 0 trên bản review |

Các tệp theo khúc ở Phase 1 có chung nguồn dữ liệu. Kết quả so sánh frame gối chỉ xác nhận tính nhất quán của dữ liệu trích xuất. Phase 2 có đủ gid từ 1 đến 19.

Còn thiếu các bản xuất cá nhân trước kiểm chéo của cả hai phase, biên bản hiệu chỉnh và kiểm chéo, số liệu bất đồng lần ghép đầu và bốn báo cáo cá nhân. Kết quả trên dựa vào kiểm tra tệp JSON và phép ghép. Chưa xác nhận chất lượng hình học trên dữ liệu LiDAR trong CVAT.
