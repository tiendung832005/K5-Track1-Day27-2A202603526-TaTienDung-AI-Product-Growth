# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Tỷ lệ kích hoạt biên bản đầu trong 7 ngày | ≥ 36,7% | 18,0% – 36,6% | < 18,0% | TỰ TÍNH + NGÀNH: suy ngược từ tứ phân vị trên chuyển đổi Freemium 5,5% của RevenueCat State of Subscription Apps · kiểm tra 14/12/2026; xem phép tính L1 | Với tối đa 15% người đã kích hoạt chịu nâng cấp lên gói 99.000đ, đầu phễu kích hoạt phải đạt từ 36,7% trở lên mới kéo được chuyển đổi toàn phễu chạm ngưỡng 5,5%. |
| L2 | Giữ chân hoạt động tuần 2 theo nhịp họp | ≥ 54,0% | 40,0% – 53,9% | < 40,0% | NGÀNH: RevenueCat State of Subscription Apps (Productivity 1st-month retention: trung vị 54%, tứ phân vị dưới 40%) · kiểm tra 14/12/2026 | Nhịp họp tự nhiên là hằng tuần nên nếu dưới 40% người đã thử biên bản tuần 1 quay lại ở tuần 2 thì sản phẩm rơi vào tứ phân vị dưới của nhóm Productivity ngay trước khi hết tháng đầu. |
| L3 | Tỷ trọng thuê bao trả phí dùng nặng AI | ≤ 11,6% | 11,7% – 21,0% | > 21,0% | TỰ TÍNH: xem phép tính L3 | Mỗi người dùng nặng tốn 85.000đ AI/tháng nên chỉ cần nhóm này vượt 11,6% tổng thuê bao trả phí là chi phí AI bình quân vượt trần 29.000đ/tháng của mục tiêu hoàn vốn 6 tháng. |
| O1 | Tỷ lệ chuyển đổi đăng ký mới sang trả phí 30 ngày | ≥ 5,5% | 2,1% – 5,4% | < 2,1% | NGÀNH + TỰ TÍNH: RevenueCat State of Subscription Apps (Freemium download-to-paid D35: trung vị 2,1%, tứ phân vị trên 5,5%) · kiểm tra 14/12/2026; xem phép tính O1 | Chuyển đổi dưới trung vị Freemium 2,1% khiến mỗi thuê bao trả phí phải gánh quá nhiều người dùng miễn phí tốn 2.500đ AI/tháng, còn từ 5,5% trở lên mới giữ được lãi gộp toàn cục trên 56,6%. |
| O2 | Chi phí AI bình quân mỗi thuê bao trả phí | ≤ 29.000đ/tháng | 29.001đ – 35.000đ/tháng | > 35.000đ/tháng | TỰ TÍNH: xem phép tính O2 | Với giá gói 99.000đ và CAC 420.000đ, chi phí AI trực tiếp vượt 29.000đ/tháng làm lãi gộp mỗi thuê bao tụt xuống dưới 70.000đ/tháng và phá vỡ mục tiêu hoàn vốn CAC trong 6 tháng. |
| O3 | Tỷ lệ biên bản họp dùng được ngay không sửa nặng | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 28/12/2026, dự kiến có mốc ngày 11/01/2027 | Ngành không có benchmark chuẩn cho tỷ lệ sửa ký tự biên bản họp tiếng Việt và app cần 2 tuần gắn log sự kiện trước khi đo 2 chu kỳ tuần để chốt mốc nền thật. |
| G1 | Tỷ lệ rời bỏ trả phí hằng tháng | ≤ 5,6%/tháng | 5,7% – 8,5%/tháng | > 8,5%/tháng | TỰ TÍNH: xem phép tính G1 | Với lãi gộp trực tiếp 71.000đ/tháng và CAC 420.000đ, khách phải ở lại trung bình ít nhất 17,75 tháng (tức rời bỏ không quá 5,6%/tháng) thì công ty mới đạt mục tiêu LTV/CAC ≥ 3. |
| G2 | Tỷ suất lãi gộp sau toàn bộ chi phí AI | ≥ 56,6% | 47,8% – 56,5% | < 47,8% | TỰ TÍNH: xem phép tính G2 | Lãi gộp sau khi gánh cả người dùng miễn phí phải đạt tối thiểu 56,6% (56.000đ/thuê bao) để hoàn vốn CAC trong 7,5 tháng, và nếu tụt dưới 47,8% thì LTV/CAC rơi xuống dưới 2 ngay cả khi khách ở lại 17,75 tháng. |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Suy ngược từ Khối 1 của bài bạn chọn (bài D: file Day 24), ghi từng bước có số, có phép toán, có dấu `=` hoặc `≈`. Tự bấm máy tính lại mọi phép tính AI đưa ra.

### G1

- Dữ liệu Khối 1: Giá gói = `99.000đ/tháng`; Chi phí AI trung bình người trả tiền = `28.000đ/tháng`; CAC = `420.000đ`; Mục tiêu `LTV/CAC ≥ 3`.
- Lãi gộp trực tiếp mỗi thuê bao trả phí mỗi tháng = `99.000 − 28.000 = 71.000đ/tháng`.
- LTV tối thiểu để đạt mục tiêu `LTV/CAC ≥ 3` = `3 × 420.000 = 1.260.000đ`.
- Số tháng gắn bó trung bình tối thiểu (mức Xanh) = `1.260.000 ÷ 71.000 ≈ 17,75 tháng`.
- Tỷ lệ rời bỏ trả phí hằng tháng tối đa (mức Xanh) = `1 ÷ 17,75 ≈ 0,0563 = 5,6%/tháng` (tương đương giữ chân sau 12 tháng `(1 − 0,0563)^12 ≈ 49,9%`, giải thích vì sao không thể lấy trung vị ngành AI app `21,1%/năm` của RevenueCat làm đích Xanh).
- Ngưỡng ranh giới Vàng / Đỏ đặt tại `LTV/CAC = 2`: `LTV = 2 × 420.000 = 840.000đ` → Số tháng gắn bó = `840.000 ÷ 71.000 ≈ 11,83 tháng` → Churn = `1 ÷ 11,83 ≈ 0,0845 = 8,5%/tháng`.

### O2

- Dữ liệu Khối 1: Giá gói = `99.000đ/tháng`; CAC = `420.000đ`; Mục tiêu `hoàn vốn CAC ≤ 6 tháng`.
- Lãi gộp trực tiếp tối thiểu mỗi tháng để hoàn vốn CAC trong 6 tháng = `420.000 ÷ 6 = 70.000đ/tháng`.
- Chi phí AI bình quân tối đa mỗi thuê bao trả phí (mức Xanh) = `99.000 − 70.000 = 29.000đ/tháng` (quy đổi theo tuần = `29.000 × 7 ÷ 30 ≈ 6.767đ/tuần`).
- Ranh giới Vàng / Đỏ: nếu chấp nhận thời gian hoàn vốn trượt tối đa thêm 10% lên `6,56 tháng`, lãi gộp tối thiểu = `420.000 ÷ 6,56 ≈ 64.000đ/tháng` → Chi phí AI trần Đỏ = `99.000 − 64.000 = 35.000đ/tháng` (tương ứng nhóm dùng nặng phình lên `21,0%`, xem `L3`).

### L3

- Dữ liệu Khối 1: Chi phí AI bình quân toàn tập trả phí = `28.000đ/tháng`; nhóm `10%` dùng nặng nhất tốn `85.000đ/tháng/người`.
- Chi phí AI bình quân của `90%` người trả phí thông thường = `(28.000 − 0,10 × 85.000) ÷ 0,90 = 19.500 ÷ 0,90 ≈ 21.667đ/tháng`.
- Gọi `p` là tỷ trọng thuê bao trả phí dùng nặng (`85.000đ/tháng`). Để chi phí AI bình quân không vượt mức Xanh `29.000đ/tháng` của `O2`: `85.000 × p + 21.667 × (1 − p) ≤ 29.000` → `63.333 × p ≤ 7.333` → `p ≤ 7.333 ÷ 63.333 ≈ 11,58% ≈ 11,6%`.
- Để chi phí AI bình quân không vượt mức Đỏ `35.000đ/tháng` của `O2`: `21.667 + 63.333 × p ≤ 35.000` → `p ≤ 13.333 ÷ 63.333 ≈ 21,05% ≈ 21,0%` (ngưỡng cắt từng cá nhân theo tuần đặt ở `70.000 × 7 ÷ 30 ≈ 16.200đ/tuần` để bắt sớm nhóm tiến sát mức `85.000đ/tháng`).

### G2

- Dữ liệu Khối 1: Giá gói = `99.000đ/tháng`; Chi phí AI người trả phí = `28.000đ/tháng`; Chi phí AI mỗi người miễn phí = `2.500đ/tháng`; CAC = `420.000đ`.
- Lãi gộp trực tiếp trước khi gánh gói miễn phí = `99.000 − 28.000 = 71.000đ/thuê bao` (`71.000 ÷ 99.000 ≈ 71,7%`).
- Mức Xanh: giới hạn phần chi phí AI gánh người dùng miễn phí tối đa `15.000đ` trên mỗi thuê bao trả phí (tương đương gánh `15.000 ÷ 2.500 = 6` người dùng miễn phí phát sinh chi phí/tháng) để thời gian hoàn vốn thực tế không quá `7,5 tháng` (`420.000 ÷ 7,5 = 56.000đ/thuê bao`) → Tỷ suất lãi gộp Xanh = `56.000 ÷ 99.000 ≈ 56,57% ≈ 56,6%`.
- Mức Đỏ: nếu người trả phí ở lại đủ `17,75 tháng` (mục tiêu `G1`), để `LTV/CAC` thực tế sau khi gánh gói miễn phí không rơi xuống dưới `2` (`LTV = 2 × 420.000 = 840.000đ`), lãi gộp ròng mỗi tháng cần đạt tối thiểu `840.000 ÷ 17,75 ≈ 47.324đ/thuê bao` → Tỷ suất lãi gộp Đỏ = `47.324 ÷ 99.000 ≈ 47,8%`.

### O1

- Dữ liệu Khối 1: Chi phí AI mỗi người miễn phí phát sinh sử dụng = `2.500đ/tháng`; phần dư lãi gộp tối đa mỗi thuê bao trả phí dùng để gánh gói miễn phí ở mức Xanh (xem `G2`) = `71.000 − 56.000 = 15.000đ/tháng`, tức tối đa `15.000 ÷ 2.500 = 6` người miễn phí dùng AI trên `1` người trả phí.
- Nếu khoảng `38,5%` tài khoản đăng ký mới thực sự kích hoạt và phát sinh chi phí AI trong tháng, với tỷ lệ chuyển đổi toàn phễu `c = 5,5%` (đúng bằng tứ phân vị trên Freemium của RevenueCat): trên `100` người đăng ký có `5,5` người trả phí và `38,5 − 5,5 = 33,0` người miễn phí tốn tiền AI → tỷ lệ gánh = `33,0 ÷ 5,5 = 6,0` người miễn phí/1 người trả phí (`6,0 × 2.500 = 15.000đ`), khớp mức Xanh `G2 ≥ 56,6%`.
- Nếu `c` tụt xuống dưới trung vị ngành RevenueCat `2,1%`: trên `100` người đăng ký chỉ có `2,1` người trả phí phải gánh ít nhất `38,5 − 2,1 = 36,4` người miễn phí dùng AI → chi phí gánh = `(36,4 ÷ 2,1) × 2.500 ≈ 43.333đ/thuê bao`, kéo lãi gộp ròng xuống `(71.000 − 43.333) ÷ 99.000 ≈ 27,9% < 47,8%` (Đỏ).

### L1

- Suy ngược từ mục tiêu chuyển đổi toàn phễu `O1`: trong mô hình Freemium giới hạn 3 cuộc họp/tháng, chỉ những người hoàn thành ít nhất 1 biên bản họp thật ở tuần đầu (`L1`) mới có cơ hội chạm trần 3 cuộc họp và mua gói `99.000đ`.
- Với tỷ lệ nâng cấp thực tế kỳ vọng trên tập người đã kích hoạt là `15,0%` (cứ khoảng `6,7` người đã dùng thành công biên bản thật thì `1` người mua gói trả phí): để đạt mức Xanh `O1 ≥ 5,5%`, tỷ lệ kích hoạt tuần đầu tối thiểu phải đạt `L1 = 5,5% ÷ 0,15 ≈ 36,67% ≈ 36,7%`.
- Ranh giới Vàng / Đỏ: để `O1` không rơi xuống vùng làm lãi gộp thủng đáy Đỏ `47,8%` (tức mỗi thuê bao trả phí gánh tối đa `(71.000 − 47.324) ÷ 2.500 ≈ 9,47` người miễn phí đã kích hoạt → tỷ lệ nâng cấp trên tổng đăng ký khi đi kèm đường giữ chân trung bình cần tối thiểu `2,7%`), đầu phễu kích hoạt không được thấp hơn `2,7% ÷ 0,15 = 18,0%`.
