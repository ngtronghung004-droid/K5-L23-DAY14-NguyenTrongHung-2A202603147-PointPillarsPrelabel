# Báo cáo Day 14 — Nguyễn Trọng Hùng — 2A202603147

- Mã học viên dùng với `--student`: `2A202603147`
- `seed_tag` trong `frames_A.txt`: `de199dbccc`

## 1. Dự đoán trước sweep (bước 5b)

Tôi chưa lưu được dự đoán trước sweep bằng commit có dấu thời gian làm bằng chứng, vì vậy không thể xác nhận dự đoán này được ghi trước khi chạy sweep. Tôi không hồi tố nội dung dự đoán.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc (`score_thr=0.1`, `min_points=0`) | 49 | 0 | 3 | 16.2 |
| `best_config.json` (`score_thr=0.3`, `min_points=0`) | 27 | 3 | 3 | 12.6 |

- Tham số đã đổi trong `best_config.json`: `score_thr` từ 0.1 lên 0.3; `min_points` giữ ở 0.
- Kết quả leave-one-out:
  - `s02f34`: cấu hình chọn `score_thr=0.3`, `min_points=0`; chi phí 5.1; tốt nhất có thể 4.7.
  - `s03f40`: cấu hình chọn `score_thr=0.1`, `min_points=0`; chi phí 9.3; tốt nhất có thể 3.0.
  - `s04f04`: cấu hình chọn `score_thr=0.3`, `min_points=10`; chi phí 3.2; tốt nhất có thể 2.2.
- Cấu hình không ổn định hoàn toàn trên từng frame. Frame `s03f40` có chênh lệch lớn giữa chi phí LOO và mức tốt nhất có thể. Tôi vẫn chọn `score_thr=0.3`, `min_points=0` vì đây là cấu hình có tổng chi phí thấp nhất trên cả 3 frame A trong các cấu hình đã thử, đạt 12.6.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603147/compare/s03f40.jpg)

- `scripts/pp_compare.py` báo giảm khoảng 22.2% công sửa trên tập A, từ 16.2 xuống 12.6.
- Cấu hình tuned giảm tổng số box phải xóa từ 49 xuống 27, nhưng tăng số box cần thêm từ 0 lên 3; số box cần sửa giữ ở 3. Tổng chi phí giảm 3.6.
- Trên frame `s03f40`, chi phí giảm từ 9.3 xuống 5.3. Frame `s02f34` tăng từ 4.7 lên 5.1; frame `s04f04` giữ ở 2.2. Kết quả cải thiện tổng thể nhưng không cải thiện đồng đều ở mọi frame.
- Phần dự đoán trước sweep ở mục 1 không có bằng chứng commit trước sweep nên không thể kết luận đúng hoặc sai.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py` trên 12 frame B với `best_config.json` và `ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 171 | 4 | 5 | 57.8 |

- Tập B có 12 frame, 154 box GT, 321 box dự đoán ban đầu và 150 box khớp.
- Chi phí sửa là 57.8 theo công thức 0.3 × xóa + 1.0 × thêm + 0.5 × sửa.
- Chưa có thống kê chi phí theo từng lớp riêng biệt, nên không kết luận lớp nào tốn công sửa nhất chỉ dựa trên số liệu tổng.

## 5. Giới hạn

- Tập A chỉ có 3 frame để tune, nên cấu hình có thể chưa đại diện cho các cảnh khác. Kết quả leave-one-out cho thấy chi phí thay đổi đáng kể tùy frame.
- PointPillars được sử dụng với mô hình pretrained KITTI, nên sự khác biệt giữa dữ liệu huấn luyện và dữ liệu VF có thể ảnh hưởng chất lượng dự đoán.
- Chi phí sửa là chỉ số mô phỏng theo trọng số xóa, thêm và sửa box, không phải thời gian chỉnh annotation thực tế.
- Kết quả trên tập B gồm 12 frame trong bộ dữ liệu được chọn, chưa đủ để khẳng định hiệu quả tổng quát trên toàn bộ dữ liệu.
