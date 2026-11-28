# Báo cáo Day 14 — Trần Trọng Hoàng Vũ — 2A202603261

- Mã học viên dùng với `--student`: `2A202603261`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr` (tăng từ 0.1 lên khoảng 0.2 – 0.3) hoặc `nms_iou_thr`.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Nhìn vào ảnh BEV và kết quả đánh giá ban đầu trên tập A, mô hình dự đoán 79 box trong khi nhãn tham chiếu GT là 71 box. Đa số các lỗi đến từ việc phát hiện dư thừa các box nhiễu ở xa hoặc các box có độ tin cậy thấp (phải xóa 8 box ở frame s02f33, hoàn toàn không bị sót box nào: xóa 8, thêm 0, sửa 0). Do chi phí xóa là 0.3/box và hầu như không bị sót box, việc tăng nhẹ `score_thr` sẽ giúp tự động lọc bỏ các false positive (box thừa) này mà không làm tăng số box bị bỏ sót, từ đó giảm đáng kể công xóa và hạ thấp tổng chi phí sửa.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603261/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603261/frames_B.txt --config d14_2A202603261/best_config.json --gt d14_2A202603261/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
