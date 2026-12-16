# Smart Logistics QR — Nhóm 10

**Đồ án Công nghệ Logistics thông minh | UTH**

Ứng dụng web mô phỏng trạm phân loại kiện hàng bằng mã QR: một băng chuyền, ba cửa xuất. Hệ thống tự động đọc mã, tra cứu điểm đến, xác định cửa và ghi nhận kết quả theo phiên.

`Python` · `Flask` · `SQLite` · `JavaScript` · `jsQR` · `HTML/CSS`

![Giao diện trạm phân loại](docs/assets/dashboard.png)

## 1. Define — Bài toán và mục tiêu

Giảm thao tác tra cứu thủ công và hỗ trợ phân loại nhất quán theo điểm đến. Hệ thống dùng quy tắc xác định, không huấn luyện AI. Phạm vi là mô phỏng phần mềm tại một trạm, không điều khiển băng chuyền thật.

- Đọc QR từ ảnh hoặc nhập mã bằng tay; chạy từng kiện hoặc theo lô.
- Tra cứu, xác định cửa, quản lý phiên và chống xử lý trùng.
- Mô phỏng chuyển kiện, lưu lịch sử, thống kê và đánh giá kết quả.

## 2. Design — Kiến trúc và luồng xử lý

```mermaid
flowchart LR
 U[Nhân viên] --> F[Frontend HTML CSS JS]
 F --> Q[jsQR]
 Q --> F
 F <-->|HTTP JSON| B[Flask API]
 B <-->|Tra cứu và giao dịch| D[(SQLite)]
```

Frontend giải mã QR và mô phỏng; backend quyết định cửa và quản lý trạng thái. SQLite lưu sáu bảng: parcels, routing_rules, sessions, processing_requests, history, qr_measurements.

```mermaid
flowchart TD
 A[Đọc QR hoặc nhập mã] --> B[Prepare]
 B --> C{Kết quả}
 C -->|Sẵn sàng| D[Mô phỏng đến cửa]
 C -->|Lỗi nghiệp vụ đã chuẩn bị| E[Hiện lỗi]
 D --> F[Complete]
 E --> F
 F --> G[Lịch sử và thống kê]
 C -->|Đã hoàn tất| G
 C -->|Bị từ chối| H[Thông báo]
```

Cùng request_id và nội dung hợp lệ khi gửi lại không tạo thêm lịch sử. Lỗi mất phản hồi cần xác minh/thử lại, không tự kết luận thành công.

## 3. Dữ liệu

Nguồn tham chiếu: [Olist Brazilian E-Commerce](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce). Mã kiện, QR và quy tắc cửa do nhóm thiết lập cho mô phỏng.

| Bộ | Mã | Số kiện |
|---|---|---:|
| Demo | KH001–KH030 | 30 |
| Final test | KH031–KH060 | 30 |

| Điểm đến | Bang | Cửa |
|---|---|---:|
| São Paulo | SP | 1 |
| Rio de Janeiro | RJ | 2 |
| Belo Horizonte | MG | 3 |

Mỗi bộ có 10 kiện mỗi cửa; không trùng mã kiện/mã đơn nguồn. Đáp án dùng để đánh giá độc lập.

## 4. Cấu trúc mã nguồn

```text
SmartLogisticsQR_Project/
├── data/                      # raw, processed, reference
├── docs/                      # Tài liệu kỹ thuật
├── experiments/               # Thực nghiệm và báo cáo
│   ├── do_phan_loai_thu_cong.py
│   ├── doi_chieu_du_lieu.py
│   ├── nhap_so_do.py
│   ├── tong_hop_danh_gia.py
│   └── xuat_va_doi_chieu.py
├── instance/                  # SQLite (cục bộ)
├── preprocessing/             # Chuẩn bị và kiểm tra dữ liệu
│   ├── lam_sach_du_lieu.py
│   ├── kiem_tra_du_lieu.py
│   └── chuan_bi_du_lieu_ung_dung.py
├── reports/                   # Kết quả thực nghiệm cục bộ
├── scripts/                   # Khởi tạo và nâng cấp SQLite
│   ├── khoi_tao_project.py
│   ├── init_db.py
│   ├── init_tracking.py
│   └── nang_cap_xu_ly.py
├── static/                    # JS, CSS, jsQR, trang đánh giá QR
├── templates/index.html       # Giao diện chính
├── tests/                     # 21 bài kiểm thử
│   ├── test_completion_flow.py
│   ├── test_concurrent_requests.py
│   └── test_destination_errors.py
├── app.py                     # Điểm chạy Flask, API tra cứu
├── history_routes.py          # Prepare, complete, lịch sử
├── session_routes.py          # Quản lý phiên
├── requirements.txt
├── README.md
└── .gitignore
```

Các file `__init__.py`, cache và tệp sinh ra được lược bỏ khỏi cây. Xem [Design](docs/system-design.md) để biết trách nhiệm từng module.

## 5. Cài đặt và chạy (Windows PowerShell)

Yêu cầu Python, pip và bộ dữ liệu reference đầy đủ. Mở Terminal tại thư mục gốc project.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe app.py
```

Mở http://127.0.0.1:5000. Kiểm tra http://127.0.0.1:5000/api/health. Dừng bằng Ctrl+C.

`app.py` kiểm tra database hiện có hoặc gọi khởi tạo khi chưa có. Có thể khởi tạo riêng trên môi trường mới bằng `python -m scripts.khoi_tao_project` (sau khi kích hoạt venv). Không chạy lệnh này để ghi đè database đang dùng. Luồng khởi tạo mới cần kiểm chứng lại trên bản sao sau refactor; web với database có sẵn đã chạy được.

## 6. API chính

| Method | Endpoint | Vai trò |
|---|---|---|
| GET | `/api/health` | Kiểm tra kết nối |
| GET | `/api/parcels` | Danh sách kiện |
| GET | `/api/parcels/<code>` | Tra cứu cửa, chưa xử lý |
| GET / POST | `/api/sessions` | Liệt kê / tạo phiên |
| POST | `/api/sessions/<session_id>/close` | Đóng phiên |
| GET | `/api/sessions/<session_id>/pending` | Phục hồi lượt chờ |
| POST | `/api/history/prepare` | Chuẩn bị kết quả |
| POST | `/api/history/<request_id>/complete` | Xác nhận hoàn tất |
| GET | `/api/history` | Lịch sử theo phiên |
| GET | `/api/history/<request_id>/measurement` | Số đo QR |

## 7. Kiểm thử

Sau khi kích hoạt venv, chạy từ thư mục gốc:

```powershell
python -m preprocessing.kiem_tra_du_lieu
python -m unittest discover -v
```

Kết quả ngày 13/12/2026 trên nhánh refactor: **21/21 test đạt**, dữ liệu 60 kiện hợp lệ. Các công cụ thực nghiệm đã kiểm tra cú pháp và import/help; chưa chạy lại đầy đủ phép đo hoặc luồng khởi tạo mới sau refactor.

## 8. Kết quả thực nghiệm

Số liệu đã lưu trước refactor (28–29/11/2026):

| Chỉ số | Demo | Final test |
|---|---:|---:|
| Đọc QR chuẩn | 30/30 | 30/30 |
| Phân loại đúng lần đầu | 30/30 | 30/30 |
| Thời gian QR → cửa trung bình | 61.577 ms | 67.117 ms |
| Năng suất mô phỏng (lần chọn) | 22.98 kiện/phút | 23.23 kiện/phút |

Baseline thủ công trên final_test: 30/30 đúng; trung bình 5720.095 ms, một người thử. Phạm vi thao tác khác nhau, không suy ra tỷ số tăng tốc. Năng suất gồm hoạt ảnh và nghỉ giữa kiện; không phải năng suất băng chuyền thật. Xem [Evaluation](docs/evaluation.md) để biết phương pháp và giới hạn.

## 9. Tài liệu chi tiết

| Tài liệu | Nội dung |
|---|---|
| [Define](docs/project-description.md) | Bài toán, F01–F11, tiêu chí nghiệm thu |
| [Design](docs/system-design.md) | Kiến trúc, dữ liệu, API, pipeline |
| [Implementation](docs/implementation-status.md) | Tiến độ, minh chứng và việc chưa xác nhận |
| [Data](docs/data.md) | Nguồn và tiền xử lý |
| [Testing](docs/testing.md) | Kiểm thử và tình huống lỗi |
| [Evaluation](docs/evaluation.md) | Thực nghiệm và baseline |
| [Demo](docs/demo.md) | Hướng dẫn trình diễn |

## 10. Giới hạn và quản lý mã nguồn

Chưa kiểm chứng thiết bị thật, tải lớn, bảo mật/đăng nhập và triển khai production. Ưu tiên kiểm thử trên bản sao và giữ nguyên lịch sử thực nghiệm. Làm việc theo nhánh, rà diff và kiểm thử trước khi merge main. Không đưa `.venv`, database, dữ liệu raw hoặc báo cáo cục bộ lên Git nếu thuộc quy tắc loại trừ của `.gitignore`.
