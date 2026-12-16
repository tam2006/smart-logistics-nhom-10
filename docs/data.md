# DATA — Dữ liệu và tiền xử lý

Nguồn: [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce). Nhóm sử dụng dữ liệu tham chiếu được giảng viên đồng ý theo Define; mã kiện, ảnh QR và quy tắc cửa là dữ liệu mô phỏng do nhóm thiết lập.

## 1. Pipeline

```mermaid
flowchart LR
 A[Olist orders và customers] --> B[Ghép customer_id]
 B --> C[Chuẩn hóa thành phố và bang]
 C --> D[Chọn dữ liệu tham chiếu]
 D --> E[Demo và Final Test]
 E --> F[Chuẩn bị CSV ứng dụng]
 F --> G[SQLite]
```

`lam_sach_du_lieu.py` kiểm tra khóa trống/trùng, ghép đơn với khách qua customer_id; chuẩn hóa tên thành phố bằng NFKD, bỏ dấu, chữ thường và gộp khoảng trắng; bang viết hoa. Đầu ra `data/processed/orders_with_destinations.csv`. Việc chọn 60 kiện và chuẩn bị QR/đáp án là bước xây dựng bộ tham chiếu, không phải chức năng tự sinh QR của script chuẩn bị ứng dụng.

| Bộ | Mã | Số kiện | Phân bổ |
|---|---|---:|---|
| demo | KH001–KH030 | 30 | 10/cửa |
| final_test | KH031–KH060 | 30 | 10/cửa |

| Điểm đến | Bang | Cửa |
|---|---|---:|
| São Paulo | SP | 1 |
| Rio de Janeiro | RJ | 2 |
| Belo Horizonte | MG | 3 |

## 2. Tệp dữ liệu

- `data/raw/`: Olist gốc, gồm orders và customers.
- `data/reference/<subset>/`: parcels.csv, expected_answers.csv, qr_payloads.csv và ảnh QR. QR chứa mã kiện, không chứa quyết định cửa.
- `data/processed/`: parcels.csv và routing_rules.csv do script chuẩn bị tạo ra.
- `instance/smartlogistics.db`: dữ liệu tra cứu và theo dõi xử lý.

Đáp án được chốt độc lập với đầu ra hệ thống. Hai bộ không trùng mã kiện hoặc mã đơn.

## 3. Các lệnh từ thư mục gốc

```powershell
python -m preprocessing.kiem_tra_du_lieu
```

Kiểm tra thêm dữ liệu thô nếu có: `python -m preprocessing.kiem_tra_du_lieu --raw`. Kết quả 13/12: đạt 60 kiện, 30 ảnh/bộ và 10 kiện/cửa/bộ. Không đo độ chính xác QR bằng lệnh này.

Các lệnh làm sạch và chuẩn bị (`python -m preprocessing.lam_sach_du_lieu`, `python -m preprocessing.chuan_bi_du_lieu_ung_dung`) có thể ghi tệp processed; chỉ chạy khi cần, ưu tiên trên bản sao. Không cần dữ liệu raw để chạy ứng dụng nếu bộ reference đầy đủ.
