# Báo cáo Day 14 — Nguyễn Văn Nhất — 2A202603273

- Mã học viên dùng với `--student`: `2A202603273`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.
- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr` (tăng từ 0.1 lên khoảng 0.4–0.5).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Ảnh BEV của cấu hình gốc có **nhiều box thừa** hơn hẳn box sót. Phần lớn là box score thấp nằm ở vùng ít điểm hoặc trên nền/vật tĩnh. Với cấu hình gốc phải xóa 54 box nhưng chỉ cần thêm 5. Mỗi lần xóa rẻ (0.3), nhưng số lượng lớn nên cộng lại thành phần chi phí lớn nhất. Vì vậy nâng ngưỡng score sẽ loại được phần lớn box thừa. Đổi lại có thể mất vài box đúng nhưng score thấp, khiến số box phải thêm tăng lên. `min_points` thì tôi nghĩ ít tác dụng, vì box thừa không chủ yếu là box quá ít điểm.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc (`score_thr=0.1`, `min_points=0`) | 54 | 5 | 4 | 23.2 |
| `best_config.json` (`score_thr=0.5`, `min_points=0`) | 7 | 9 | 2 | 12.1 |

Chi phí = 0.3 × xóa + 1 × thêm + 0.5 × sửa.

- Tham số đã đổi trong `best_config.json`: `score_thr: 0.1 -> 0.5` (`min_points` giữ 0; sweep lưới `score_thr ∈ {0.1..0.5}` × `min_points ∈ {0, 5, 10}`, 15 cấu hình × 3 frame).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):

```
  s01f29: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 2.8 (tốt nhất có thể 1.6)
  s02f28: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 4.2 (tốt nhất có thể 3.6)
  s04f02: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 6.3 (tốt nhất có thể 6.1)
```

- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Tương đối ổn định. Ở 2/3 lần leave-one-out, cấu hình chọn từ 2 frame còn lại trùng với `best_config` (`score_thr=0.5`). Lần bỏ `s01f29` thì chọn `score_thr=0.4`, nhưng 0.4 và 0.5 chỉ cách nhau 0.4 chi phí trên toàn tập (12.5 so với 12.1). Trên frame bị bỏ ra, chi phí của cấu hình chọn chỉ cao hơn mức tốt nhất 0.2–1.2, tức là không bị overfit nặng vào một frame. `min_points` gần như không ảnh hưởng: 0 và 5 cho kết quả giống hệt, còn 10 làm tăng chi phí vì bắt đầu cắt cả box đúng ở xa (số box phải thêm tăng). Tôi chọn `score_thr=0.5, min_points=0` vì chi phí thấp nhất và hướng thay đổi nhất quán qua các lần leave-one-out. Tuy vậy, chỉ có 3 frame nên đây chưa phải bằng chứng mạnh.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603273/compare/s01f29.jpg)

- `scripts/pp_compare.py` báo **giảm 48%** công sửa trên tập A (23.2 → 12.1). Theo từng frame: `s01f29` 9.7 → 1.6, `s02f28` 6.5 → 4.2, `s04f02` 7.0 → 6.3.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Đúng về hướng, nhưng lưu ý mục 1 được viết sau sweep. Khi nâng `score_thr` 0.1 → 0.5, số box phải xóa giảm từ 54 xuống 7 (−47 × 0.3 = −14.1 chi phí). Đổi lại số box phải thêm tăng từ 5 lên 9 (+4 chi phí), vì một số box đúng có score thấp bị cắt mất. Số box phải sửa giảm từ 4 xuống 2 (−1.0). Tổng cộng chi phí giảm 11.1. `min_points` gần như không ảnh hưởng, đúng như dự đoán.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_<ID>/frames_B.txt --config d14_<ID>/best_config.json --gt d14_<ID>/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 42 | 24 | 5 | 39.1 |

12 frame có nhãn: GT 143 box, dự đoán 161 box, khớp 119. Chi phí = 0.3 × 42 + 1 × 24 + 0.5 × 5 = 12.6 + 24 + 2.5 = 39.1.

- Loại box tốn công sửa nhất ở tập B: **box bị sót (phải thêm)**. 24 box thêm chiếm 24/39.1 ≈ 61% chi phí. Số box phải xóa nhiều hơn (42) nhưng mỗi lần xóa chỉ tốn 0.3, nên cộng lại chỉ còn 12.6 (≈ 32%). Box phải sửa chỉ có 5 (2.5, ≈ 6%). Box sót dồn vào vài frame: `s02f11` và `s02f37` mỗi frame thêm 4, `s03f23`, `s04f37` và `s05f43` mỗi frame thêm 3. Box thừa cũng dồn vào vài frame: `s05f02` xóa 10, `s05f19` xóa 7.
- So với tập A: chi phí trung bình mỗi frame là 39.1/12 ≈ 3.3 ở tập B, so với 12.1/3 ≈ 4.0 ở tập A, nên `best_config` không tệ đi trên dữ liệu mới. Tuy vậy, tỉ lệ lỗi khác nhau. Mỗi frame tập B có trung bình 3.5 box phải xóa (tập A là 2.3) và 2.0 box phải thêm (tập A là 3.0). Tức là trên tập B, `score_thr=0.5` vẫn còn để lọt khá nhiều box thừa, và tập A với 3 frame không đại diện hết cho phân bố lỗi.

## 5. Giới hạn

- **Chỉ tune trên 3 frame.** `best_config` được chọn từ 3 frame tập A, và leave-one-out cũng chỉ trên 3 frame đó. Ở tập B, tỉ lệ box thừa/box sót khác với tập A (xem mục 4), nên ngưỡng 0.5 có thể chưa tối ưu. Lưới sweep cũng dừng ở `score_thr=0.5`, nên chưa biết ngưỡng cao hơn có tốt hơn không.
- **Một ngưỡng chung cho mọi lớp.** `score_thr` áp cho cả Car, Pedestrian và Cyclist. Trong khi đó Pedestrian/Cyclist thường có score thấp hơn Car, nên ngưỡng chung dễ cắt mất box đúng của lớp nhỏ, hoặc giữ lại box thừa của lớp lớn.
- **Model huấn luyện trên KITTI chỉ có 3 lớp** (Car, Pedestrian, Cyclist). Nếu dữ liệu có Truck/Bus/Van, model sẽ bỏ sót hoặc gán nhầm thành Car. Đây có thể là một nguồn box phải thêm/sửa mà tune ngưỡng không khắc phục được.
- **Chi phí là công thức, chưa phải thời gian sửa thật.** Các trọng số 0.3/1/0.5 là giả định. Thời gian thực để thêm một box ở vùng ít điểm, hay sửa hướng/kích thước, có thể khác xa. Báo cáo cũng chỉ đếm số box, không đo mức độ lệch của box phải sửa.
- **Nhãn tham chiếu (`ref_A`/`ref_B`) được coi là đúng tuyệt đối.** Nếu nhãn tham chiếu sót box hoặc lệch, một số box "thừa" thực ra lại là box đúng, và chi phí sẽ bị tính sai.

