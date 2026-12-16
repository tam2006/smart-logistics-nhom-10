# DEMO — Hướng dẫn trình diễn

## 1. Chuẩn bị

Từ thư mục gốc, cài đặt theo [README](../README.md). Chạy `python app.py`, mở http://127.0.0.1:5000 và kiểm tra http://127.0.0.1:5000/api/health. Database hợp lệ có 60 kiện và 3 quy tắc. Không xóa database đã có lịch sử.

## 2. Kịch bản

1. Giới thiệu dashboard và quy tắc ba cửa.
2. Tạo phiên riêng, ví dụ `DEMO_BAO_CAO`, chọn phiên đó.
3. Chọn một ảnh QR từ demo; đọc mã và thực hiện phân loại theo nút trên giao diện. Quan sát cửa và lịch sử sau complete.
4. Nhập tay một mã khác, kiểm tra nguồn manual trong lịch sử.
5. Thử lại kiện đã thành công trong cùng phiên; số thành công không được tăng.
6. Thử mã sai hoặc không tồn tại; kiểm tra lý do lỗi.
7. Tạo phiên mới để chạy lô 30 ảnh demo, không trộn lượt thử lỗi/nhập tay. Đối chiếu từng cửa và tổng số (kỳ vọng 10/cửa, 30 thành công).
8. Kiểm tra lịch sử, bộ lọc và xuất CSV nếu chức năng sẵn có; đối chiếu phạm vi phiên, không chỉ trang hiện tại.
9. Đóng phiên sau khi không còn yêu cầu đang chờ. Trình bày [kết quả đã lưu](evaluation.md).

## 3. Giải thích khi trình bày

QR chỉ chứa mã kiện. jsQR giải mã trên trình duyệt. Flask xác định cửa bằng quy tắc trong SQLite. Prepare lưu quyết định dự kiến, complete xác nhận và lưu lịch sử. Gửi lại cùng request_id không tạo lượt hoàn tất thứ hai.

## 4. Xử lý sự cố

- Backend mất kết nối: kiểm tra terminal và health, giữ nguyên request ID nếu đang chờ; không tự coi là đã hoàn tất.
- Không đọc được ảnh: kiểm tra đúng loại tệp, nội dung QR, thử ảnh chuẩn; nhập tay là nguồn riêng.
- Không tìm thấy module: chạy từ thư mục gốc bằng `python -m` cho package.
- Database không hợp lệ: kiểm tra lỗi, sao lưu, không tự xóa hoặc chạy nâng cấp tùy tiện.
- Dừng Flask bằng Ctrl+C.
