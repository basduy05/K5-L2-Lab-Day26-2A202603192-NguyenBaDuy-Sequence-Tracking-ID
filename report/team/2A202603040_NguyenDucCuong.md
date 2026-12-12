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
- **Phase 1 (cuboid):** `goc/3.json` có 148 khối ở frame 9–15, gán trên CVAT. Sau khi loại các khối ngoài ảnh camera và chỉnh hướng, kích thước, bản cuối còn 84 khối. Quá trình đồng bộ có dùng script do AI viết và chạy, như đã ghi trong báo cáo nhóm.
- **Kiểm chéo & sửa lỗi:** So khúc 9–15 với khúc 4–9 và 15–24, sửa các lỗi ghi trong `KIEM_CHEO.md`.
- **Phase 2 (tracking & `gid`):** Dựng 20 Track từ Phase 1, sửa chỗ tráo gid 11 và 12. Khi đối chiếu Phase 2, nhóm dùng bản nháp chung tại `c879875` vì chưa có bản xuất riêng trong `goc/`.

## 4. Bằng chứng

- [Bản gốc Phase 1](../../nop_bai/p1/goc/3.json) và [bản nháp chung Phase 2 dùng để đối chiếu](https://github.com/basduy05/K5-L2-Lab-Day26-2A202603192-NguyenBaDuy-Sequence-Tracking-ID/blob/c879875c857062195d0787f65330f3e586537189/nop_bai/p2/3.json).
- Bản sau thống nhất gồm [Phase 1](../../nop_bai/p1/3.json) và [Phase 2](../../nop_bai/p2/3.json).
- Xem thêm [sổ quyết định](../../QUYET_DINH.md), [sổ ID](../../SO_ID.csv), [biên bản kiểm chéo](../../KIEM_CHEO.md) và [báo cáo nhóm](group_report.md).

## 5. Tự đánh giá và bài học rút ra

Bản đầu có cả người nằm ngoài ảnh camera và đặt ngược hướng ba người ở xa. Số khối trong khúc giảm 64 sau khi đối chiếu. Bài học là đọc điều kiện "nhìn thấy trong ảnh camera" trước khi gán, và xem frame trước, sau để xác định hướng.
