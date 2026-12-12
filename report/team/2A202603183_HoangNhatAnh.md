# Báo cáo cá nhân — Hoàng Nhật Anh-2A202603183

> Bản nháp đối chiếu của STT 2, nhóm T005 - Crack The Egg, lớp L2. Các số liệu dưới đây lấy từ tệp trên nhánh `codex/day26-stt2-review`. Nhóm chưa duyệt bản này để nộp.

## 1. Thông tin thành viên

- Họ tên: Hoàng Nhật Anh
- MSSV: 2A202603183
- Email chưa được xác nhận để công khai.
- STT trong nhóm (khớp `2.json`): 2
- Khúc phụ trách (frame): 4–9
- Vai trò trong nhóm: Giữ guideline và ghi sổ quyết định

## 2. Phần việc phụ trách

Theo [kế hoạch nhóm](../../KE_HOACH_NHOM_DAY26.md), Nhật Anh phụ trách sáu frame từ 4 đến 9, giữ sổ quyết định và kiểm chéo khúc 9–15 của Cường. Frame 4 dùng để so với Duy, frame 9 dùng để so với Cường. Khi ghép, công cụ lấy frame 4 từ STT 1 và frame 5–9 từ STT 2.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh.** Nhật Anh đã gán frame 0 và 12. Bản sao lưu ban đầu có 25 và 26 khối ở hai frame này. [Sổ quyết định](../../QUYET_DINH.md) ghi số liệu của ba thành viên để đối chiếu. Sổ đã ghi nhận năm quyết định về ID, hướng, lớp, kích thước và phạm vi camera. Chưa có kết luận đầy đủ cho hai frame hiệu chỉnh.
- **Phase 1.** Nhật Anh phát hiện frame 6 được sao chép từ frame 5 và cần căn lại. Trong bản sao lưu, cả 25 khối của hai frame có cùng tọa độ và kích thước. Bản nháp được chọn để đối chiếu có 89 khối, trong đó 76 khối có cờ `uncertain` và 41 khối chưa đủ mẫu nền để kiểm tra đáy. Hai nhóm này có thể trùng nhau.
- **Kiểm chéo và sửa lỗi.** Ở frame 9, hai tệp của Nhật Anh và Cường ghép được 13 cặp. Sau khi đối chiếu với bản `9c167d1`, còn 8 cặp lệch kích thước trên 15% và không còn cặp khác lớp ở Phase 1. [Biên bản](../../KIEM_CHEO.md) ghi tọa độ và các trường hợp chờ xác nhận. Xe VW xanh đã được chốt là Van. Khúc 4–9 dùng kích thước 4,78 × 1,90 × 1,93 m ở cả hai phase. Ở Phase 2, khúc tiếp theo vẫn ghi Car cho mã 13.
- **Phase 2.** Bản nháp có 17 track, gồm các mã 1–16 và mã 20 cho xe đỗ. Ở khúc 4–9, áo xanh đậm mang mã 10, áo đen mã 11, áo kẻ mã 12. Xe VW xanh mang mã 13. [Sổ ID nhóm](../../SO_ID.csv) hiện chỉ có các mã 1–19.

| Frame | 4 | 5 | 6 | 7 | 8 | 9 | Tổng |
|---|---:|---:|---:|---:|---:|---:|---:|
| Cuboid Phase 1 | 16 | 16 | 15 | 14 | 15 | 13 | 89 |
| Khối hiện diện Phase 2 | 16 | 16 | 15 | 14 | 15 | 13 | 89 |

## 4. Bằng chứng

- Hai bản lưu nháp trước khi sửa theo kiểm chéo nằm ở [Phase 1](../../nop_bai/p1/goc/2.json) và [Phase 2](../../nop_bai/p2/goc/2.json). Các tệp giữ nguyên trường nguồn `source=auto`. Bản sao lưu gán tay từ CVAT được giữ riêng, chỉ có các frame 0, 4, 5, 6 và 12.
- Hai tệp làm việc [Phase 1](../../nop_bai/p1/2.json) và [Phase 2](../../nop_bai/p2/2.json) đã cập nhật xe VW xanh theo quyết định số 3 và giữ nguyên độ cao đáy. Hai bản lưu trước kiểm chéo vẫn được bảo toàn.

### Nguồn tệp làm việc

Theo xác nhận của Nhật Anh, Lab Coach đã cho phép dùng hai tệp `MANUAL_SIZE_PLUS_0_01.zip`. So với bản nháp tự động ban đầu, hai tệp này đổi trường `source` sang `manual` và tăng mỗi chiều 0,01 m. Giá trị này là thông tin trong tệp xuất, không xác nhận các khối đã được vẽ lại bằng tay.

Trong khúc 4–9, 83 khối ở Phase 1 và 16 track ở Phase 2 được lấy nguyên từ hai tệp mới. Riêng 6 khối VW và track 13 giữ nguyên từ bản `e5fe173` để khớp kích thước và hướng đã thống nhất trong sổ quyết định.

## 5. Tự đánh giá và bài học rút ra

Nhật Anh đã chỉ ra lỗi sao chép từ frame 5 sang frame 6 và yêu cầu so từng cuboid với point cloud của đúng frame. Phần tự đánh giá sau kiểm chéo còn chờ Nhật Anh bổ sung.
