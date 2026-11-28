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
| Gốc (`score_thr=0.1, min_points=0`) | 8 | 0 | 0 | 2.4 |
| `best_config.json` (`score_thr=0.1, min_points=0`) | 8 | 0 | 0 | 2.4 |

- Tham số đã đổi trong `best_config.json`: Giữ nguyên cấu hình tối ưu baseline (`score_thr=0.1, min_points=0`). Khi quét lưới 15 cấu hình, việc tăng `score_thr` lên 0.2, 0.3, 0.4, 0.5 hay tăng `min_points` lên 5, 10 làm mô hình bắt đầu bỏ sót các xe thật ở xa / ít điểm LiDAR. Vì trọng số thêm hộp bị sót là 1.0 (gấp hơn 3 lần chi phí xóa hộp thừa 0.3), việc bỏ sót chỉ 1–2 hộp đã làm tổng chi phí tăng vọt (từ 2.4 lên 3.4 với score_thr=0.2 và 9.8 với score_thr=0.3).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
```text
Leave-one-out (chọn trên các frame còn lại, chấm trên frame bỏ ra):
  s02f33: cấu hình chọn {'score_thr': '0.1', 'min_points': '0'} → 2.4 (tốt nhất có thể 2.4)
  s04f00: cấu hình chọn {'score_thr': '0.1', 'min_points': '0'} → 0.0 (tốt nhất có thể 0.0)
  s05f31: cấu hình chọn {'score_thr': '0.1', 'min_points': '0'} → 0.0 (tốt nhất có thể 0.0)
```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Cấu hình cực kỳ ổn định trên cả 3 frame (100% các lần cross-validation đều chọn `score_thr=0.1, min_points=0` với chi phí đạt mức tối ưu tuyệt đối trên từng frame). Do đó tôi quyết định chọn cấu hình này làm `best_config.json` để áp dụng sang tập B.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603261/compare/s02f33.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) 0% công sửa trên tập A (chi phí gốc 2.4, chi phí tuned 2.4).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Dự đoán ở mục 1 là chưa chính xác. Lúc đầu tôi dự đoán việc tăng `score_thr` sẽ lọc bớt 8 box thừa ở s02f33 mà không ảnh hưởng box đúng. Tuy nhiên kết quả sweep cho thấy ngay khi tăng `score_thr` lên 0.2, mô hình lập tức làm mất 1 box hợp lệ (số box thêm tăng từ 0 lên 1) làm chi phí tăng từ 2.4 lên 3.4. Trọng số phạt thêm box bị sót (1.0) đắt hơn nhiều so với xóa box thừa (0.3), nên giữ ngưỡng thấp 0.1 để thà xóa nhầm còn hơn bỏ sót là tối ưu nhất.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603261/frames_B.txt --config d14_2A202603261/best_config.json --gt d14_2A202603261/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 47 | 3 | 1 | 17.6 |

- Loại box tốn công sửa nhất ở tập B: Box xóa (False Positive) chiếm số lượng lớn nhất (47 box xóa, đóng góp 47 × 0.3 = 14.1 điểm / tổng 17.6 điểm chi phí). Các box thừa này chủ yếu do phản xạ nhiễu ở rìa quét 360° và các vật thể tĩnh ven đường bị nhận nhầm thành phương tiện.

## 5. Giới hạn

- **Tập dữ liệu tune quá nhỏ (chỉ 3 frame):** Việc chọn tham số tối ưu chỉ dựa trên 3 frame của tập A rất dễ gặp hiện tượng thiên lệch phân phối mẫu (distribution shift) khi đưa sang tập B (12 frame đa dạng hơn).
- **Mô hình KITTI chưa được huấn luyện trên lớp Truck / Bus:** Trọng số PointPillars gốc từ KITTI chỉ phân biệt Car, Pedestrian, Cyclist; các phương tiện kích thước lớn đặc trưng của dữ liệu VF phải dựa vào thuật toán kích thước hình học heuristcs nên dễ bị gán nhãn nhầm hoặc sai bounding box.
- **Hàm chi phí là công thức quy ước:** Công thức tính `0.3 × xóa + 1.0 × thêm + 0.5 × sửa` là ước lượng đại diện, chưa phản ánh đầy đủ thời gian thao tác thực tế của người gán nhãn trên giao diện 3D (ví dụ thao tác căn chỉnh kích thước, xoay yaw trong 3 khung nhìn Top/Side/Front thường tốn nhiều thời gian hơn việc xóa một hộp thừa).
