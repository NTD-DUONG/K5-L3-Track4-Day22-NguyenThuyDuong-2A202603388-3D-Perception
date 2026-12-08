# Báo cáo Day 22 · Nhánh AV · Nguyen Thuy Duong · 2A202603388

Môi trường: Python 3.13.2, NumPy 2.5.5, CPU Intel x86-64. Lệnh đã chạy: `python run_all.py all`, `python run_all.py select`.

## 1. Giai đoạn gây nhiều lỗi nhất

Tổng hợp seed 0–4 từ `results.json`:

| Mức | FN ground | FN cluster | FN size_filter | FN box_or_merge | FP near_object | FP clutter |
|---|---:|---:|---:|---:|---:|---:|
| easy | 0 | 2 | 0 | 40 | 105 | 2710 |
| hard | 0 | 4 | 20 | 125 | 215 | 4351 |

`box_or_merge` gây nhiều FN nhất; `clutter` gây hầu hết FP vì cột, tường và cây không có nhãn. Recall cao nhưng precision thấp do hệ thống phát hiện nhiều cụm ngoài các vật được gán nhãn.

## 2. Ngưỡng mặt đường và khoảng cách gom cụm

Các hàng từ `results/sweep.csv` (trung bình seed 0–4, easy):

| Cluster | Khoảng cách | Ngưỡng ground | P | R | mean IoU |
|---|---:|---:|---:|---:|---:|
| DBSCAN | 0.3 m | 0.15 m | 0.0449 | 0.8517 | 0.4151 |
| DBSCAN | 0.8 m | 0.15 m | 0.0874 | 0.7909 | 0.8232 |
| DBSCAN | 0.8 m | 0.08 m | 0.0868 | 0.7835 | 0.8236 |
| DBSCAN | 0.8 m | 0.30 m | 0.0872 | 0.7909 | 0.8227 |

Trong các giá trị đã quét, khoảng cách gom cụm ảnh hưởng rõ hơn: eps nhỏ tách vật thành nhiều box, làm IoU và precision giảm; eps lớn có thể gộp vật gần nhau nhưng tăng IoU ở các hàng này. Ngưỡng ground từ 0.08 đến 0.30 m thay đổi kết quả ít hơn trong cấu hình eps 0.8 m. Cần xem đồng thời recall và IoU vì tăng eps làm recall giảm.

## 3. Grid và DBSCAN

So sánh cấu hình gần nhau, trung bình seed 0–4, ground 0.15 m:

| Mức | Thuật toán | Khoảng cách | P | R | mean IoU | ms/frame |
|---|---|---:|---:|---:|---:|---:|
| easy | grid | 0.3 m | 0.0691 | 0.8303 | 0.6281 | 177.77 |
| easy | DBSCAN | 0.5 m | 0.0751 | 0.8229 | 0.6737 | 188.15 |
| hard | grid | 0.3 m | 0.0732 | 0.7081 | 0.4853 | 269.60 |
| hard | DBSCAN | 0.5 m | 0.0754 | 0.6986 | 0.5249 | 295.45 |

Ở đây grid nhanh hơn khoảng 10–26 ms/frame và recall nhỉnh hơn; DBSCAN có precision và IoU cao hơn một chút. Các tham số khoảng cách của hai thuật toán không tương đương hoàn toàn.

## 4. L-shape và hộp thẳng trục (AABB)

| Mức | mean IoU L-shape | mean IoU AABB |
|---|---:|---:|
| easy | 0.6295 | 0.6075 |
| hard | 0.4838 | 0.4839 |

L-shape cải thiện nhẹ ở easy, nhưng gần như không giúp ở hard: điểm thưa/nhiễu khiến hướng và cạnh chữ L khó xác định ổn định.

## 5. Lỗi cảm biến

Theo `results.json["faults"]`, recall không lỗi là 0.8333. Mất 75% điểm làm recall giảm mạnh nhất, còn 0.4246 (giảm 0.4087). Mất cung 90° còn 0.6071; nhiễu 20 cm còn 0.6230. Khi thiếu điểm, cụm xe dễ bị chia nhỏ hoặc rớt qua bộ lọc kích thước.

## 6. Đề xuất cấu hình và rủi ro còn lại

- Tiêu chí: F1 cao nhất trên dev seed 0–2, chọn độc lập theo easy và hard.
- Cấu hình chọn: easy DBSCAN eps 0.8 m, ground 0.15 m; hard grid cell 0.5 m, ground 0.30 m.
- Held-out seed 3–4: easy P 0.094, R 0.815, F1 0.169, mean IoU 0.822; hard P 0.071, R 0.500, F1 0.125, mean IoU 0.681.
- Rủi ro: dữ liệu tổng hợp không bao quát đầy đủ hình dạng, mật độ điểm, thời tiết và vật cản của đường thật; cấu hình có thể không tổng quát.

## 7. Lệch ngoại tham số camera

Kết quả tính tay (m): 1.05

Số đo thực nghiệm: easy (0.1 m, 2°): lệch 39.87 px, IoU 0.4392, recall 0.5285, precision 0.7831; (0.2 m, 5°): lệch 97.08 px, IoU 0.1650, recall 0.2683, precision 0.4177.

Tính tay theo `30·tan(2°)`: khoảng 1.05 m lệch ngang.

Sai số góc làm hướng nhìn lệch theo khoảng cách, vì vậy vị trí chiếu của vật xa trượt nhiều trên ảnh; tịnh tiến 0.1–0.2 m tạo sai khác nhỏ hơn so với quay 2–5° trong hai cấu hình đo này.

## 8. Hợp nhất camera và LiDAR

Trong tầm nhìn camera, mức easy: precision tăng từ 0.0872 lên 0.9231; recall giảm từ 0.8455 xuống 0.7805. Camera mô phỏng tạo box từ nhãn thật có nhiễu và tỉ lệ bỏ sót, không mô phỏng false positive của detector thật; do đó precision sau fusion lạc quan.

Độ trễ theo `results.json["latency"]` (ms/frame):

| Mức | Grid p50 / p95 | DBSCAN p50 / p95 |
|---|---:|---:|
| easy | 196.70 / 239.89 | 208.44 / 259.56 |
| hard | 283.37 / 333.78 | 301.00 / 333.13 |

## Ghi nhận hỗ trợ

Đã dùng AI để giải thích các TODO, hỗ trợ viết/kiểm tra mã và đọc số liệu cho báo cáo. Tôi đã chạy test và cần có thể giải thích các hàm đã nộp.
