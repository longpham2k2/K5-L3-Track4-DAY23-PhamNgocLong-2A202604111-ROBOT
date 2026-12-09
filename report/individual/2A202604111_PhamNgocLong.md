# Day 23 · Báo cáo · nhánh ROBOT

- Họ tên: Phạm Ngọc Long
- MSSV: 2A202604111
- Nhánh chính: ROBOT
- Dùng AI thế nào (nếu có): Dùng AI để lập trình và viết báo cáo

## 1. TODO

Kết quả `python -m pytest -q tests` (dán dòng cuối): `27 passed in 0.50s`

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

**Dự đoán ban đầu** (chép nguyên văn `predictions.B.text`): Tôi đoán trên cả tập normal và dense, bậc + CMC và + ReID + CMC sẽ tăng HOTA và IDF1 nhiều nhất vì khi robot quay toàn bộ ảnh trượt ngang làm rớt cổng IoU hàng loạt, CMC khôi phục vị trí box dự đoán còn ReID giải quyết lúc hai người cắt nhau; Hungarian chỉ hơn greedy rất ít do sau gate IoU mỗi hàng ít ứng viên, và trên dense tác dụng của ByteTrack + ReID sẽ rõ hơn.

| bậc | HOTA eval normal | IDF1 | IDSW | HOTA eval dense |
|---|---:|---:|---:|---:|
| IoU · greedy · 1 tầng | 0.3001 | 0.3586 | 110.00 | 0.2610 |
| IoU · Hungarian · 1 tầng | 0.3001 | 0.3572 | 108.25 | 0.2617 |
| + ByteTrack 2 tầng | 0.3068 | 0.3615 | 109.50 | 0.2821 |
| + ngoại hình (ReID) | 0.3108 | 0.3673 | 102.50 | 0.2838 |
| + bù chuyển động camera | 0.3472 | 0.3863 | 97.75 | 0.3134 |
| + ReID + CMC | 0.3535 | 0.3973 | 88.25 | 0.3180 |

- Bậc tăng HOTA nhiều nhất và cơ chế: **Bù chuyển động camera (CMC)** là bậc tăng HOTA nhiều nhất (trên `eval, normal, trung bình 4 seed`, từ `+ ByteTrack 2 tầng` 0.3068 lên `+ bù chuyển động camera` 0.3472, tăng **+0.0404**; và khi kết hợp `+ ReID + CMC` đạt **0.3535**, tăng +0.0427 so với `+ ngoại hình (ReID)`). Cơ chế: khi robot quay, toàn bộ ảnh trượt ngang khiến box dự đoán bởi KF lệch khỏi người thật và rớt cổng `IoU >= 0.2` hàng loạt; `cmc_warp` dời tâm box theo homography `Hmat`, giữ lại được các cặp ghép đúng nên cả `DetA` (0.4671 → 0.5425) và `AssA` (0.2024 → 0.2235) đều tăng mạnh.
- Hungarian so với greedy: chênh bao nhiêu, và vì sao chỉ chừng đó (gợi ý: sau gate, mỗi hàng còn bao nhiêu ứng viên?): Trên `eval, normal`, HOTA của Hungarian và greedy bằng nhau (`0.3001` vs `0.3001`, IDSW giảm nhẹ `108.25` vs `110.00`); trên `eval, dense`, Hungarian chỉ hơn **+0.0007** (`0.2617` vs `0.2610`, IDSW `182.00` vs `186.25`). Nguyên nhân: sau cổng `IoU >= 0.2`, phần lớn mỗi hàng chỉ còn 0 hoặc 1 ứng viên hợp lệ, ít xảy ra xung đột nhiều-nhiều nên ghép toàn cục (Hungarian) và tham lam (greedy) cho kết quả gần như giống nhau.
- `dense` có đổi kết luận không: **Không đổi kết luận chính** — `+ ReID + CMC` vẫn đạt HOTA cao nhất (`0.3180`, IDF1 `0.3689`, IDSW `136.75` trên `eval, dense`) và **CMC** vẫn là bậc tăng mạnh nhất (+0.0313 HOTA từ 0.2821 lên 0.3134). Điểm khác biệt đúng như dự đoán là trên `dense`, **+ ByteTrack 2 tầng** đóng góp rõ rệt hơn hẳn (`+0.0204` HOTA từ 0.2617 lên 0.2821, so với chỉ `+0.0067` trên `normal`) do đông người gây che khuất một phần nhiều hơn, tạo nhiều detection điểm thấp có ích ở tầng hai.

## 4. Vòng đời · thí nghiệm C

**Dự đoán ban đầu** (chép nguyên văn `predictions.C.text`): Tôi đoán trên tập normal, cấu hình tối ưu HOTA sẽ có max_age dài (30 hoặc 60) và n_init vừa hoặc nhỏ (1 hoặc 3) vì max_age dài giúp giữ ID qua các quãng bị cột/người che (giảm IDSW, tăng IDF1) trong khi max_age=5 sẽ xóa track quá sớm; n_init=1 giảm FN đầu đoạn nhưng làm tăng FP do nhiễu thoáng qua.

- Cấu hình chọn, FP và IDSW so với mặc định (eval): Cấu hình chọn trên tuning là `n_init 1 · max_age 30` (HOTA tuning `0.3979` vs mặc định `0.3833`). Trên `eval, normal, trung bình 4 seed`: cấu hình chọn đạt `HOTA` = 0.3696, `FP` = 18.0, `IDSW` = 98.5 (`FN` = 1544.25, `IDF1` = 0.4013, `MOTA` = 0.6543), so với mặc định `n_init 3 · max_age 30` có `HOTA` = 0.3535, `FP` = 3.5, `IDSW` = 88.25 (`FN` = 1763.75). Như vậy `FP` tăng (+14.5) và `IDSW` tăng (+10.25), nhưng `FN` giảm mạnh (−219.5) nên `HOTA` vẫn tăng +0.0161 (đúng với dự đoán).
- Đánh đổi bạn thấy (n_init nhỏ thì ..., max_age dài thì ...): `n_init` nhỏ (`1` so với `3` hoặc `5`) xác nhận track ngay ở khung đầu nên giảm mạnh `FN` đầu quỹ đạo, nhưng làm `FP` tăng (3.5 → 18.0 trên eval) và `IDSW` tăng nhẹ vì detection nhiễu/chớp nhoáng cũng thành track confirmed. `max_age` dài (`30` so với `5` trên tuning ở `n_init=1`) giữ được track qua các quãng bị che nên giảm `IDSW` (102.25 → 91.75) và tăng `IDF1` (0.4010 → 0.4196); nhưng kéo dài lên `60` thì `HOTA` hơi giảm (0.3979 → 0.3944) do track mất dấu quá lâu dễ bị trôi và ghép nhầm.

## 5. Lỗi còn lại · diagnose và trình xem

Bảng `diagnose` (tổng 4 seed tuning, các cột swap_0gap / gap_2_29 / reentry_30plus / while_turning / lookalike):

| seed | id_changes | swap_0gap | gap_2_29 | reentry_30plus | while_turning | lookalike |
|---|---:|---:|---:|---:|---:|---:|
| 585445 | 133 | 9 | 69 | 55 | 75 | 20 |
| 243975 | 89 | 8 | 46 | 35 | 51 | 8 |
| 779871 | 69 | 4 | 39 | 26 | 36 | 2 |
| 654282 | 93 | 6 | 43 | 44 | 58 | 10 |
| **Tổng (4 seed)** | **384** | **27** | **197** | **160** | **220** | **40** |

- Loại đổi ID nhiều nhất và giải thích: Nhóm khoảng mất dấu nhiều nhất là **`gap_2_29`** (**197 / 384** lần, chiếm 51.3%), theo sau là **`reentry_30plus`** (**160 / 384** lần, 41.7%), còn `swap_0gap` chỉ có 27 lần (7.0%). Cờ ngữ cảnh đi kèm nhiều nhất là **`while_turning`** (**220 / 384** lần, 57.3%), còn `lookalike` là 40 lần (10.4%). Giải thích: khi người bị cột/người khác che trong 0.2–2.9 s (`gap_2_29`) hoặc robot quay nhanh (`while_turning`), vận tốc dự đoán của KF và xấp xỉ chỉ dời tâm của `cmc_warp` vẫn tạo sai lệch vị trí đủ để rớt cổng `IoU >= 0.2`; còn với `reentry_30plus`, người ra khỏi khung hình quá `max_age = 30` khung (3 s) thì track cũ bị xóa nên khi quay lại bị cấp ID mới.
- Một ví dụ cụ thể (seed, giây, ID cũ → ID mới) xem trong trình xem, kèm ảnh nếu có: `seed = 585445`, giây **`t = 8.9 s`** (cảnh `normal`), người `person = 11` đổi từ **ID `2` → ID `31`** sau khoảng mất dấu `gap_frames = 15` khung trong lúc robot đang quay (`turning = True`, `lookalike = False`).
- Tracker cần thêm thông tin gì để sửa lỗi này (không cần cài đặt): (1) Với `reentry_30plus`, cần **bộ nhớ ngoại hình dài hạn (Re-ID gallery)** để giữ đặc trưng của các track `confirmed` đã xóa và nhận lại ID cũ khi người đó quay vào khung hình; (2) Với `gap_2_29` khi `while_turning`, cần **CMC đầy đủ hơn** (cập nhật cả kích thước box và ma trận hiệp phương sai $P$, hoặc kết hợp Re-ID khi IoU bị trôi do quay).

## 6. Thí nghiệm D (mở)

- Giả thuyết (chép `predictions.D.text`): Giả thuyết: trên cả normal và dense, bật reid_memory=100 (reid_dist=0.15) sẽ giảm IDSW và tăng IDF1, HOTA so với C-chosen vì diagnose cho thấy 160/384 lần đổi ID thuộc nhóm reentry_30plus (ra khỏi khung >3s khi robot quay rồi quay lại); tuy nhiên có thể gây nhầm ID nhẹ ở các cặp lookalike (người mặc giống nhau).
- Các lần thử trên tuning (nhãn, thay đổi, HOTA tuning) và vì sao chọn nhãn đã `--final`:
  - `reid-100` (`configs/D.json`: `reid_memory=100, reid_dist=0.15`): `HOTA` = 0.4443 (`normal`), 0.3732 (`dense`). *(Lượt `coast-2` đầu tiên chạy nhầm bằng `configs/D.json` nên trùng kết quả `reid-100`.)*
  - `coast-2-fix` (`configs/D-coast.json`: `output_coast=2`): `HOTA` = 0.4146 (`normal`), 0.3604 (`dense`).
  - `q-12` (`configs/D-q12.json`: `q=1.2`): `HOTA` = 0.4290 (`normal`), 0.3673 (`dense`).
  - Chọn **`reid-100`** để `--final` vì đạt `HOTA` (và `IDF1`: 0.5084 `normal`, 0.4237 `dense`) cao nhất trên cả hai mật độ, đánh trúng nhóm lỗi `reentry_30plus` (160/384) từ `diagnose`, và giữ đúng 1 thay đổi chính khớp với giả thuyết ban đầu.
- Thay đổi (nội dung tệp JSON `configs/D.json`): `{"reid_dist": 0.15, "reid_memory": 100}`

| | HOTA tuning normal | HOTA tuning dense | HOTA eval normal | HOTA eval dense | IDSW eval normal |
|---|---:|---:|---:|---:|---:|
| C-chosen | 0.3979 | 0.3418 | 0.3696 | 0.3332 | 98.50 |
| của bạn (`reid-100`) | 0.4443 | 0.3732 | 0.4124 | 0.3828 | 79.00 |

- Kết luận và cơ chế (kể cả khi không cải thiện): Giả thuyết **đúng hoàn toàn** trên cả tập `eval`: `reid-100` giúp `HOTA` tăng **+0.0428** trên `normal` (0.3696 → 0.4124) và **+0.0496** trên `dense` (0.3332 → 0.3828); `IDF1` tăng mạnh (0.4013 → 0.4787 trên `normal`, 0.3701 → 0.4588 trên `dense`); `IDSW` giảm từ 98.50 xuống 79.00 (`normal`) và từ 158.50 xuống 134.00 (`dense`), đồng thời `n_tracks` giảm từ 106.75 xuống 71.00 (`normal`). Cơ chế: việc lưu đặc trưng EMA của track `confirmed` đã xóa tối đa 100 khung giúp nối lại đúng ID cũ khi người đi ra khỏi khung lúc robot quay rồi quay lại (`reentry_30plus`).

## 7. Metric

Một chỗ trong số của bạn mà MOTA và IDF1 (hoặc HOTA) kể hai câu chuyện khác nhau, và vì sao: Ở thí nghiệm D (`reid-100` so với `C-chosen` trên `eval, normal, trung bình 4 seed`), **`MOTA` gần như đứng yên** (chỉ tăng +0.0041, từ 0.6543 lên 0.6584), trong khi **`IDF1` tăng vọt +0.0774** (0.4013 → 0.4787) và **`HOTA` tăng +0.0428** (0.3696 → 0.4124, nhờ `AssA` tăng 0.2370 → 0.2952). Nguyên nhân: `MOTA = 1 - (FN + FP + IDSW) / GT` bị chi phối bởi `FN` (1544.25) và `FP` (18.0) không đổi, mỗi lần nối lại được một quỹ đạo chỉ bớt 1 đơn vị `IDSW` (98.5 → 79.0) trên tổng `GT = 4788.25`; ngược lại, `IDF1` và `AssA`/`HOTA` đánh giá việc **giữ xuyên suốt một ID cho cả quỹ đạo** trước và sau quãng mất dấu dài nên phản ánh rõ lợi ích của Re-ID. (Tương tự trên `tuning, normal`, `coast-2-fix` đạt `MOTA` cao nhất 0.6967 nhờ giảm `FN` xuống 1122.75, nhưng `HOTA` chỉ 0.4146 — thấp hơn `reid-100` 0.4443 — do `FP` tăng gấp 20 lần từ 8.25 lên 164.75.)

## 8. Bonus (không bắt buộc) · Re-ID dài hạn (reid_lookup)

- Hàm `reid_lookup` đã qua kiểm thử `pytest` (27/27 passed). Khi bật `reid_memory = 100` (`reid_dist = 0.15`) trong D trên tập `eval`:
  - `normal`: `IDSW` giảm 98.50 → 79.00, `IDF1` tăng 0.4013 → 0.4787, `HOTA` tăng 0.3696 → 0.4124.
  - `dense`: `IDSW` giảm 158.50 → 134.00, `IDF1` tăng 0.3701 → 0.4588, `HOTA` tăng 0.3332 → 0.3828.
- Tác dụng phụ với trường hợp hai người mặc giống nhau (`lookalike`, chiếm 40/384 lỗi ở `diagnose`): khi hai người mặc giống nhau, vector đặc trưng ngoại hình có khoảng cách $1 - \cos$ nhỏ hơn ngưỡng `reid_dist = 0.15`, dẫn đến track mới của người này có thể nhận nhầm ID cũ của người kia trong gallery. Điều này thể hiện qua việc `AssPr` (độ chính xác liên kết) giảm nhẹ từ 0.8130 xuống 0.7679 trên `eval, normal` (và 0.8150 → 0.7909 trên `eval, dense`), dù `AssRe` tăng mạnh (0.2471 → 0.3201 trên `normal`) giúp tổng thể `HOTA` và `IDF1` vẫn tăng rõ rệt.
