# IMPLEMENTATION — Tiến độ và minh chứng

Cập nhật 13/12/2026 | Nhánh `refactor/project-structure` (chưa xác nhận merge main).

## 1. Các giai đoạn

Define → Design → Chuẩn bị dữ liệu → Triển khai → Kiểm thử → Thực nghiệm → Bàn giao.

## 2. Đối chiếu yêu cầu

| Mã | Chức năng | Bằng chứng / giới hạn |
|---|---|---|
| F01 | Trạm ba cửa | Giao diện đã mở sau refactor nhóm khởi tạo |
| F02 | Đọc QR | Kết quả trước refactor: 30/30 mỗi bộ |
| F03 | Nhập tay | Đã thử trước refactor; dùng cùng backend |
| F04 | Định tuyến | Đối chiếu đúng 30/30 demo và final_test trước refactor |
| F05 | Mô phỏng tuần tự | Đã đo lô 30 kiện trước refactor |
| F06 | Quản lý phiên | Kiểm thử đóng phiên và phục hồi |
| F07 | Chống trùng | Kiểm thử tự động đạt |
| F08 | Xử lý lỗi | Kiểm thử nghiệp vụ đạt; không suy rộng sang mọi lỗi vật lý |
| F09 | Lịch sử | Kiểm thử gửi lại, đồng thời và hoàn tác đạt |
| F10 | Thống kê | Demo trước refactor 10 kiện/cửa |
| F11 | Đánh giá | Có số liệu đối chiếu, QR độc lập, năng suất và baseline |

## 3. Refactor tháng 12

15 file nghiệp vụ được chuyển vào `scripts/`, `preprocessing/`, `experiments/`, `tests/`; ba file Flask giữ ở thư mục gốc. Thêm bốn `__init__.py` rỗng. Chỉnh import và BASE để giữ đường dẫn dữ liệu.

| Mốc kiểm thử | Kết quả |
|---|---|
| Trước refactor | 21/21, 4.228 s |
| Sau nhóm khởi tạo | 21/21, 4.069 s |
| Sau chuyển tests và sửa import/BASE | 21/21, 4.018 s |
| Sau chuyển experiments (13/12) | 21/21, 3.876 s |
| Kiểm tra dữ liệu | 60 kiện, 30 ảnh mỗi bộ, 10 kiện/cửa/bộ |
| Kiểm tra module thực nghiệm | compileall và --help của ba module chạy được |

Các thời lượng unittest chỉ mô tả lần chạy, không chứng minh cải thiện hiệu năng. Kiểm tra dữ liệu không giải mã ảnh QR. Web đã mở và báo backend kết nối sau nhóm khởi tạo.

## 4. Các việc chưa xác nhận trên cấu trúc mới

- Khởi tạo từ đầu trên bản sao không có database; không xóa database hiện tại.
- Chạy lại web và demo lô 30 kiện trên phiên riêng sau khi hoàn tất toàn bộ refactor.
- Chạy xuất và tổng hợp thực nghiệm đầy đủ; kiểm tra các đường dẫn tài liệu cũ.
- Kiểm tra lọc lịch sử và xuất CSV web theo phạm vi phiên trước khi nghiệm thu riêng.
- Rà diff, commit và tích hợp main theo quy trình nhóm.

## 5. Tài liệu liên quan

[Define](project-description.md) · [Design](system-design.md) · [Kiểm thử](testing.md) · [Đánh giá](evaluation.md) · [Demo](demo.md).

Kết quả đánh giá đã lưu trước refactor được trình bày tại Evaluation, không phải phép đo mới ngày 13/12. Các phân công trong Design là vai trò dự kiến, không phải xác nhận đóng góp cá nhân.
