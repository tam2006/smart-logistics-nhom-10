# EVALUATION — Thực nghiệm và đánh giá

Số liệu dưới đây lấy từ kết quả đã lưu ngày 28–29/11/2026, trước refactor. Nguồn đối chiếu: `bang_tong_hop.csv`, `ket_qua_tong_hop.json`, `summary.json`, `manual_summary.json` và hai JSON batch throughput của FINAL_TEST_RUN_01/02 do nhóm cung cấp. Đây là tên tệp minh chứng, không khẳng định các tệp có trên GitHub (reports là dữ liệu cục bộ).

## 1. Độ chính xác

| Phép đo | Demo | Final test |
|---|---:|---:|
| Giải mã QR độc lập | 30/30 (100%) | 30/30 (100%) |
| Phân loại đúng lần đầu (lần được chọn) | 30/30 (100%) | 30/30 (100%) |

Độ đúng QR = số ảnh đọc đúng mã / tổng ảnh QR hợp lệ thử × 100%. Độ đúng định tuyến = số kiện hoàn tất đúng cửa / tổng kiện hợp lệ thử × 100%. Hai phép đo độc lập; 60 ảnh chuẩn không đại diện mọi điều kiện thực tế.

## 2. So sánh thời gian xác định cửa

| Phương pháp | Mẫu | Đúng | Trung bình (ms) | Trung vị (ms) | P95 (ms) | Max (ms) |
|---|---:|---:|---:|---:|---:|---:|
| Tự động demo | 30 | 30 | 61.577 | 56.4 | 98.4 | 111.9 |
| Tự động final_test | 30 | 30 | 67.117 | 68.9 | 98.5 | 108.5 |
| Thủ công final_test | 30 | 30 | 5720.095 | 4894.941 | 12342.946 | 15287.331 |

Tự động đo từ đọc QR đến nhận cửa từ prepare, không gồm hoạt ảnh. Thủ công đo từ hiện mã và bảng tra đến bấm chọn cửa; một người, seed 20261129, không gián đoạn. Hai cách có đầu vào và thao tác khác nhau, không tính tỷ số tăng tốc. P95 dùng nearest-rank. Backend decision_ms là một phần bên trong prepare, không cộng thêm vào pipeline_ms.

## 3. Năng suất mô phỏng

| Lần chạy | Thành công | Thời lượng (s) | Kiện/phút |
|---|---:|---:|---:|
| Demo | 30 | 78.337 | 22.98 |
| Final Run 01 | 30 | 77.485 | 23.23 |
| Final Run 02 | 30 | 76.948 | 23.39 |

Năng suất = số kiện thành công / thời lượng lô tính bằng phút. Cấu hình 1800 ms hoạt ảnh và 600 ms nghỉ giữa ảnh; không nghỉ sau ảnh cuối. Run 02 là lần lặp trên cùng bộ final, không phải 30 kiện mới. Không suy ra năng suất vật lý hoặc quy mô hàng nghìn kiện. Phiên Run 01 tại thời điểm xuất summary còn mở; đây là snapshot lịch sử đủ 30 kiện, không khẳng định phiên đã đóng.

## 4. Công cụ thực nghiệm

```powershell
python -m experiments.xuat_va_doi_chieu --help
python -m experiments.do_phan_loai_thu_cong --help
python -m experiments.tong_hop_danh_gia --help
```

Dùng tham số thực tế theo help. Xuất lịch sử theo session ID, đối chiếu expected_answers.csv, nhập JSON QR và JSON năng suất đúng phiên; tổng hợp với baseline cùng subset. Không dùng lần chạy thiếu ảnh hoặc gián đoạn để kết luận chính thức. Sau refactor mới kiểm tra import/help, chưa tái chạy đầy đủ quá trình đo và xuất báo cáo.

## 5. Hạn chế

Một trạm, ba cửa, hai bộ cố định 30 kiện; QR ảnh chuẩn; baseline một người; localhost; chưa kiểm chứng thiết bị vật lý, tải lớn, camera và môi trường sản xuất. Cần thử thêm người, thứ tự ngẫu nhiên, ảnh chất lượng khác nhau và quy mô lớn.
