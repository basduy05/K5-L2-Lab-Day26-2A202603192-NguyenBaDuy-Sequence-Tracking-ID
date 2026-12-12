# Báo cáo cá nhân — Phạm Mạnh Hùng - 2A202603240

## 1. Thông tin thành viên

- Họ tên: Phạm Mạnh Hùng
- MSSV: 2A202603240
- Email: không công khai
- STT trong nhóm: 4
- Khúc phụ trách (frame): 15–24
- Vai trò trong nhóm: QC, viết báo cáo

## 2. Phần việc phụ trách

Phụ trách khúc 15–24, đồng bộ frame gối, ghi biên bản kiểm chéo và báo cáo nhóm lần đầu (`030c8bd`, `47296a6`).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Có frame 0 và 12 trong `goc/4.json`, lần lượt 17 và 11 khối.
- **Phase 1 (cuboid):** `goc/4.json` có 84 khối ở frame 15–24. Tệp có tổng cộng 112 khối. Khúc này có 87 khối trước khi rà 40 m. Sau khi bỏ 13 khối người đi bộ và 5 khối xe buýt ngoài phạm vi, còn 69 khối.
- **Kiểm chéo & sửa lỗi:** Đo 15 chỗ lệch ở frame 9 và 15, đồng bộ theo `3.json` và ghi vào `KIEM_CHEO.md`. Sau đó STT 3 thống nhất kích thước frame 16–24.
- **Phase 2 (tracking & `gid`):** [Tệp khôi phục](../../nop_bai/p2/goc/4.json) trùng với bản nháp chung tại `c879875`. Khúc 15–24 sau khi rà còn 11 track. Xe buýt được đánh dấu `Outside` ở frame 20.

## 4. Bằng chứng

- [Bản gốc Phase 1](https://github.com/basduy05/K5-L2-Lab-Day26-2A202603192-NguyenBaDuy-Sequence-Tracking-ID/blob/ce5921625cc0ab1cacc16395e2a4b3a6fc6151d0/nop_bai/p1/goc/4.json) và [bản nháp chung Phase 2 dùng để đối chiếu](https://github.com/basduy05/K5-L2-Lab-Day26-2A202603192-NguyenBaDuy-Sequence-Tracking-ID/blob/c879875c857062195d0787f65330f3e586537189/nop_bai/p2/4.json).
- Bản sau thống nhất gồm [Phase 1](../../nop_bai/p1/4.json) và [Phase 2](../../nop_bai/p2/4.json).
- Xem thêm [sổ quyết định](../../QUYET_DINH.md), [sổ ID](../../SO_ID.csv), [biên bản kiểm chéo](../../KIEM_CHEO.md) và [báo cáo nhóm](group_report.md).

## 5. Tự đánh giá và bài học rút ra

Khúc này gán đúng xe VW là `Van` và đúng hướng ba người ở xa ngay từ đầu. Điểm cần sửa là chiều cao xe VW và kích thước người thay đổi giữa các frame. Bài học là chốt kích thước ở frame thấy rõ nhất.
