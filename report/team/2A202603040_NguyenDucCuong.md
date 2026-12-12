# Báo cáo cá nhân — Nguyễn Đức Cường - 2A202603040

## 1. Thông tin thành viên

- Họ tên: Nguyễn Đức Cường
- MSSV: 2A202603040
- Email: không công khai
- STT trong nhóm: 3
- Khúc phụ trách (frame): 9–15
- Vai trò trong nhóm: Giữ sổ ID

## 2. Phần việc phụ trách

Gán khúc 9–15, sau đó được nhóm giao thống nhất cả bốn khúc, dựng lại Phase 2 và lập `SO_ID.csv`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Đã gán frame 0 và 12, lần lượt 24 và 21 khối.
- **Phase 1 (cuboid).** Em gán 148 khối trên CVAT ở frame 9–15. Bản đầu còn cả những người đã ra khỏi ảnh camera. Sau khi loại các khối ngoài ảnh và chỉnh lại hướng, kích thước, khúc của em còn 84 khối.
- **Kiểm chéo và sửa lỗi.** Khi so khúc của em với hai khúc bên cạnh, em thấy xe VW xanh được gán cả `Car` và `Van`. Em đề xuất chọn `Van` vì đây là xe minibus cỡ nhỏ theo mục 1 của guideline. Em phụ trách [đồng bộ bốn khúc](group_report.md#cách-nhóm-đối-chiếu-và-sửa-nhãn). Ở bản xuất lại, xe giữ cùng kích thước 4,79 × 1,89 × 1,92 m suốt track.
- **Phase 2 (tracking & `gid`):** Bản đầu có 20 track và đã sửa chỗ tráo gid 11 và 12. Sau khi rà phạm vi 40 m, cả nhóm còn 18 track. [Tệp khôi phục](../../nop_bai/p2/goc/3.json) trùng với bản nháp chung tại `c879875`.

## 4. Bằng chứng

- [Bản gốc Phase 1](https://github.com/basduy05/K5-L2-Lab-Day26-2A202603192-NguyenBaDuy-Sequence-Tracking-ID/blob/ce5921625cc0ab1cacc16395e2a4b3a6fc6151d0/nop_bai/p1/goc/3.json) và [bản nháp chung Phase 2 dùng để đối chiếu](https://github.com/basduy05/K5-L2-Lab-Day26-2A202603192-NguyenBaDuy-Sequence-Tracking-ID/blob/c879875c857062195d0787f65330f3e586537189/nop_bai/p2/3.json).
- Bản sau thống nhất gồm [Phase 1](../../nop_bai/p1/3.json) và [Phase 2](../../nop_bai/p2/3.json).
- Xem thêm [sổ quyết định](../../QUYET_DINH.md), [sổ ID](../../SO_ID.csv), [biên bản kiểm chéo](../../KIEM_CHEO.md) và [báo cáo nhóm](group_report.md).

## 5. Tự đánh giá và bài học rút ra

Bản đầu có cả người nằm ngoài ảnh camera và đặt ngược hướng ba người ở xa. Số khối trong khúc giảm 64 sau khi đối chiếu. Bài học là đọc điều kiện "nhìn thấy trong ảnh camera" trước khi gán, và xem frame trước, sau để xác định hướng.
