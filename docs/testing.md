# TESTING — Kiểm thử hệ thống

## 1. Kiểm thử tự động

Từ thư mục gốc, với môi trường Python đã cài requirements và database hợp lệ:

```powershell
python -m unittest discover -v
```

| Module | Số test | Trọng tâm |
|---|---:|---|
| tests/test_completion_flow.py | 16 | Prepare/complete, chống trùng, số đo, rollback, sao lưu |
| tests/test_concurrent_requests.py | 3 | Gửi lại và yêu cầu đồng thời |
| tests/test_destination_errors.py | 2 | Thiếu điểm đến và thiếu quy tắc |
| Tổng | 21 | 21 đạt ngày 13/12/2026 (3.876 s) |

Các test dùng database tạm; nhóm lỗi điểm đến đọc database gốc để tạo bản sao. Không xóa database gốc để chạy test.

## 2. Kịch bản nghiệm thu

| Mã | Tình huống | Kết quả mong đợi |
|---|---|---|
| T01 | QR hợp lệ | Đúng cửa, lưu sau complete |
| T02 | Không đọc được QR | Báo lỗi, không tăng thành công |
| T03 | Mã sai định dạng | Báo mã không hợp lệ |
| T04 | Mã không tồn tại | Báo không tìm thấy |
| T05 | Thiếu điểm đến | Báo thiếu dữ liệu |
| T06 | Không có quy tắc | Báo chưa cấu hình |
| T07 | Quét lại kiện cùng phiên | Không tăng thành công |
| T08 | Backend mất kết nối | Không tự xác nhận hoàn tất |
| T09 | Gửi lại request ID | Không nhân đôi lịch sử |
| T10 | Đóng phiên đang chờ | Từ chối đóng |
| T11 | Xử lý vào phiên đóng | Từ chối yêu cầu mới |

Đây là danh sách tiêu chí; không đồng nhất 11 tình huống với 21 test tự động. Xem [Define](project-description.md) và [Implementation](implementation-status.md) để phân biệt phạm vi đã kiểm chứng.

## 3. Kiểm tra sau refactor

```powershell
python -m compileall -q scripts preprocessing experiments tests
python -m preprocessing.kiem_tra_du_lieu
python -m experiments.xuat_va_doi_chieu --help
python -m experiments.do_phan_loai_thu_cong --help
python -m experiments.tong_hop_danh_gia --help
python -m unittest discover -v
```

Kiểm tra cú pháp/import không thay thế kiểm thử hành vi. Cần chạy khởi tạo mới trên bản sao độc lập và demo trình duyệt đầy đủ trước khi nghiệm thu bản refactor.
