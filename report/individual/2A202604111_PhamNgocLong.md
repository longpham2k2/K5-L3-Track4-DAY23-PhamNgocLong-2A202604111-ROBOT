# Day 23 · Báo cáo · nhánh ROBOT

- Họ tên: Phạm Ngọc Long
- MSSV: 2A202604111
- Nhánh chính: ROBOT
- Dùng AI thế nào (nếu có): Dùng AI để lập trình

## 1. TODO

Kết quả `python -m pytest -q tests` (dán dòng cuối): `26 passed, 1 skipped in 0.54s`

Một TODO bạn thấy khó nhất, và lỗi đầu tiên bạn mắc ở đó (1–3 câu): TODO 5 (`lifecycle_step`) và TODO 6 (`two_stage_associate`) là dễ nhầm nhất về chi tiết cài đặt và ánh xạ chỉ số. Lỗi đầu tiên mình mắc ở TODO 5 là `AttributeError: 'dict' object has no attribute 'hits'` vì nhầm `track` là object nên truy cập `track.hits` thay vì khóa từ điển `track["hits"]`.

## 2. Bộ lọc · thí nghiệm A

**Dự đoán ban đầu** (chép nguyên văn `predictions.A.text` trong `results.json`): Tôi đoán trên tập normal (khi chưa bật CMC), HOTA trung bình sẽ cao nhất ở cấu hình có q lớn hơn mặc định (khoảng 1.2 hoặc 2.4) và r nhỏ hơn (0.015 hoặc 0.03) vì q lớn giúp KF thích nghi khi robot quay hoặc người đổi hướng mà không bị rớt cổng IoU, còn NIS_mean ở ô tối ưu có thể chưa bằng 4 do sai lệch từ chuyển động quay.

| | cấu hình | HOTA tuning | HOTA eval | NIS_mean eval |
|---|---|---:|---:|---:|
| mặc định | `q 0.6 · r 0.06` | 0.3023 | 0.2904 | 2.5057 |
| chọn | `q 2.4 · r 0.015` | 0.3377 | 0.3068 | 8.9058 |

- NIS trung bình (các lần update đã ghép) của cấu hình chọn so với 4 (số chiều phép đo): bộ lọc tự tin quá, chưa đủ, hay vừa? **Bộ lọc đang tự tin quá**, vì `NIS_mean` = 8.9058 (eval, normal, trung bình 4 seed) > 4 (`NIS_in95` = 0.7845, thấp hơn mức 0.95). Nghĩa là hiệp phương sai dự đoán và đo $S = HPH^T + R$ nhỏ hơn sai lệch thực tế $y = z - Hx$ (do `r = 0.015` nhỏ và chưa có CMC bù chuyển động quay của robot). Ngoài ra, `NIS_mean` chỉ tính trên các cặp đã qua cổng `IoU >= 0.2` và được ghép, nên các trường hợp lệch quá lớn đã bị gate loại trước đó.
- So hai ô của lưới A có cùng tỉ lệ q / r (hoặc σa / σR): HOTA và NIS có thay đổi không? Giải thích. So các ô có cùng tỉ lệ $q/r = 40$ trên tập `tuning` (normal, trung bình 4 seed): `q 0.6 · r 0.015` cho `HOTA` = 0.3204, `NIS_mean` = 16.395; `q 1.2 · r 0.03` cho `HOTA` = 0.3205, `NIS_mean` = 4.26; `q 2.4 · r 0.06` cho `HOTA` = 0.3204, `NIS_mean` = 1.1315. **HOTA gần như không đổi** (0.3204–0.3205), trong khi **NIS_mean giảm khoảng 4 lần** mỗi khi nhân đôi cả $q$ và $r$. Nguyên nhân: trong Kalman filter tuyến tính, khi nhân cả $\sigma_a$ và $\sigma_R$ với $k$, cả $Q, R, P, S$ đều nhân $k^2$, nên $k^2$ triệt tiêu trong Kalman gain $K = PH^TS^{-1}$, làm quỹ đạo dự đoán và kết quả ghép (`IoU`, `HOTA`) hầu như giữ nguyên; còn $\text{NIS} = y^T S^{-1} y$ tỉ lệ nghịch với $S$ nên giảm theo $1/k^2$.
- Dự đoán đúng hay sai, ở điểm nào, và vì sao? **Dự đoán đúng**: cấu hình tối ưu trên `tuning` là `q 2.4 · r 0.015` (đúng trong vùng dự đoán `q` = 1.2 hoặc 2.4, `r` = 0.015 hoặc 0.03), giúp `HOTA` tăng từ 0.3023 lên 0.3377 (tuning) và từ 0.2904 lên 0.3068 (eval), `IDSW` giảm từ 164.25 xuống 109.5 (eval); đồng thời `NIS_mean` (8.9058 trên eval, 8.3065 trên tuning) đúng là lệch khỏi 4. Cơ chế đúng như dự đoán: khi chưa có CMC, robot quay khiến box trượt nhanh trên ảnh, nên `q` lớn + `r` nhỏ giúp bộ lọc không bị bó chặt bởi mô hình CV và bám sát phép đo mới hơn.

## 3. Liên kết · thí nghiệm B

**Dự đoán ban đầu** (chép nguyên văn `predictions.B.text`): <!-- điền -->

| bậc | HOTA eval normal | IDF1 | IDSW | HOTA eval dense |
|---|---:|---:|---:|---:|
| <!-- điền mọi bậc từ results.json → B.eval_means --> | | | | |

- Bậc tăng HOTA nhiều nhất và cơ chế: <!-- điền -->
- Hungarian so với greedy: chênh bao nhiêu, và vì sao chỉ chừng đó (gợi ý: sau gate, mỗi hàng còn bao nhiêu ứng viên?): <!-- điền -->
- `dense` có đổi kết luận không: <!-- điền -->

## 4. Vòng đời · thí nghiệm C

**Dự đoán ban đầu** (chép nguyên văn `predictions.C.text`): <!-- điền -->

- Cấu hình chọn, FP và IDSW so với mặc định (eval): <!-- điền -->
- Đánh đổi bạn thấy (n_init nhỏ thì ..., max_age dài thì ...): <!-- điền -->

## 5. Lỗi còn lại · diagnose và trình xem

Bảng `diagnose` (tổng 4 seed tuning, các cột swap_0gap / gap_2_29 / reentry_30plus / while_turning / lookalike): <!-- điền -->

- Loại đổi ID nhiều nhất và giải thích: <!-- điền -->
- Một ví dụ cụ thể (seed, giây, ID cũ → ID mới) xem trong trình xem, kèm ảnh nếu có: <!-- điền -->
- Tracker cần thêm thông tin gì để sửa lỗi này (không cần cài đặt): <!-- điền -->

## 6. Thí nghiệm D (mở)

- Giả thuyết (chép `predictions.D.text`): <!-- điền -->
- Các lần thử trên tuning (nhãn, thay đổi, HOTA tuning) và vì sao chọn nhãn đã `--final`: <!-- điền -->
- Thay đổi (nội dung tệp JSON): <!-- điền -->

| | HOTA tuning normal | HOTA tuning dense | HOTA eval normal | HOTA eval dense | IDSW eval normal |
|---|---:|---:|---:|---:|---:|
| C-chosen | | | | | |
| của bạn (nhãn đã `--final`) | | | | | |

- Kết luận và cơ chế (kể cả khi không cải thiện): <!-- điền -->

## 7. Metric

Một chỗ trong số của bạn mà MOTA và IDF1 (hoặc HOTA) kể hai câu chuyện khác nhau, và vì sao: <!-- điền -->

## 8. Bonus (không bắt buộc) · Re-ID dài hạn (reid_lookup)

<!-- xoá mục này nếu không làm -->
