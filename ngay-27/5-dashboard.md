# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Keeply (App AI nghe cuộc họp và viết biên bản cho cá nhân)
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L2 · Giữ chân hoạt động tuần 2 theo nhịp họp · hiện 49,0% ở Đợt 3 (tụt từ 58% Đợt 1 và 55% Đợt 2; đến W6 rớt còn 13%) · VÀNG

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Tỷ lệ kích hoạt biên bản đầu trong 7 ngày | 34,0% (4.080 ÷ 12.000 ghi ngày đầu) | ≥ 36,7% / 18,0%–36,6% / < 18,0% | TỰ TÍNH + NGÀNH | O1 · trễ 2–3 tuần | VÀNG |
| BÁO SỚM | L2 | Giữ chân hoạt động tuần 2 theo nhịp họp | 49,0% ở Đợt 3 (W1/W0 = 49÷100; Đợt 1: 58%, Đợt 2: 55%) | ≥ 54,0% / 40,0%–53,9% / < 40,0% | NGÀNH | G1 · trễ 3–5 tuần | VÀNG |
| BÁO SỚM | L3 | Tỷ trọng thuê bao trả phí dùng nặng AI | 10,0% (Khối 1: nhóm 10% tốn 85.000đ/tháng) | ≤ 11,6% / 11,7%–21,0% / > 21,0% | TỰ TÍNH | O2 · trễ 1–2 tuần | XANH |
| VẬN HÀNH | O1 | Tỷ lệ chuyển đổi đăng ký mới sang trả phí 30 ngày | 5,1% (610 ÷ 12.000 ≈ 5,08%) | ≥ 5,5% / 2,1%–5,4% / < 2,1% | NGÀNH + TỰ TÍNH | G2 · trễ 2–4 tuần | VÀNG |
| VẬN HÀNH | O2 | Chi phí AI bình quân mỗi thuê bao trả phí | 28.000đ/tháng (17,08tr ÷ 610 thuê bao) | ≤ 29.000đ / 29.001đ–35.000đ / > 35.000đ | TỰ TÍNH | G2 · trễ 3–4 tuần | XANH |
| VẬN HÀNH | O3 | Tỷ lệ biên bản họp dùng được ngay không sửa nặng | Chưa có số (chưa gắn log sửa ký tự) | chưa có mốc / chưa có mốc / chưa có mốc | TỰ ĐO | G1 · trễ 4–6 tuần | XÁM |
| KẾT QUẢ | G1 | Tỷ lệ rời bỏ trả phí hằng tháng | Chưa có số (chưa qua kỳ gia hạn tháng 2) | ≤ 5,6% / 5,7%–8,5% / > 8,5% | TỰ TÍNH | — | XÁM |
| KẾT QUẢ | G2 | Tỷ suất lãi gộp sau toàn bộ chi phí AI | 34,5% ((60,39tr − 17,08tr − 22,50tr) ÷ 60,39tr) | ≥ 56,6% / 47,8%–56,5% / < 47,8% | TỰ TÍNH | — | ĐỎ |

## 5 luật (⏹ = luật ngừng)

1. [L2 ⏹] NẾU L2 < 40,0% TRONG 2 cohort tuần liên tiếp VÀ mỗi cohort ≥ 100 người kích hoạt THÌ đóng băng 100% quảng cáo trả phí, gọi 15 người bỏ tuần 2 và sửa lỗi biên bản tiếng Việt KHÔNG THÌ tuyệt đối không đổ thêm tiền quảng cáo hay bắn thông báo ép mở app mỗi ngày.
2. [L1] NẾU L1 < 18,0% TRONG 2 tuần liên tiếp VÀ mỗi tuần ≥ 200 đăng ký mới THÌ gỡ khảo sát phụ ở luồng đăng ký để đưa thẳng vào ghi âm họp thật trong 60 giây đầu KHÔNG THÌ cấm đếm lượt xem biên bản mẫu hay bản ghi dưới 5 phút vào L1.
3. [L3 ⏹] NẾU L3 > 21,0% TRONG 2 tuần liên tiếp VÀ ≥ 50 thuê bao trả phí hoạt động THÌ ngắt quyền không giới hạn của gói 99.000đ cho khách mới (áp trần 25 giờ/tháng) và tách gói 249.000đ KHÔNG THÌ tuyệt đối không âm thầm hạ mô hình tóm tắt của khách đang trả phí.
4. [G2 ⏹] NẾU G2 < 47,8% TRONG 1 kỳ chốt sổ tháng (30 ngày) VÀ hệ thống có ≥ 500 thuê bao trả phí hoặc ≥ 5.000 người dùng miễn phí THÌ dừng cấp lại miễn phí 3 cuộc họp mỗi tháng (đổi sang 3 cuộc trọn đời) và cắt chiến dịch quảng cáo mở rộng bơm người dùng miễn phí giữ chân kém KHÔNG THÌ tuyệt đối không đổ thêm quảng cáo chạy theo tổng lượt đăng ký hay giảm giá gói 99.000đ.
5. [O2] NẾU O2 > 35.000đ/tháng TRONG 2 tuần đo liên tiếp VÀ ≥ 50 thuê bao trả phí hoạt động THÌ bật lọc khoảng lặng VAD trước ASR và chuyển bước trích xuất đầu việc đơn giản sang mô hình nhỏ KHÔNG THÌ cấm cắt bớt quá 20% ngữ cảnh transcript gốc gửi vào mô hình tóm tắt.

- GUARDRAIL: Khi giảm chi phí AI (O2), áp trần nhóm nặng (L3) hoặc đổi hạn mức dùng thử cứu lãi gộp (G2), giữ chân tuần 2 (L2) không được giảm quá 3 điểm % (không dưới 49,0%) và rời bỏ trả phí tháng kế tiếp (G1) không được vượt 5,6%/tháng; vi phạm phải hoàn tác trong 48 giờ.
- LUẬT CHẠY ĐẦU TIÊN: Luật 4 (⏹ trên G2), vì trong kỳ chốt sổ 30 ngày đầu với 610 thuê bao trả phí và 9.000 người dùng miễn phí, chi phí AI nuôi nhóm miễn phí ngốn 22,50 triệu đồng (cao hơn cả 17,08 triệu đồng của khách trả phí), kéo lãi gộp G2 sập xuống 34,5% < ngưỡng đỏ 47,8% (trong khi L2 ở Đợt 3 mới chớm tụt xuống 49,0% vùng cảnh báo trước khi rơi sâu xuống 13% ở W6).

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L2 (Giữ chân tuần 2 theo nhịp họp) | ≥ 54,0% trên 2 cohort tuần liên tiếp sau khi cắt tệp quảng cáo loãng | File xuất truy vấn cohort sự kiện `meeting_summary_completed` và biên bản phỏng vấn 15 người bỏ tuần 2 | FIX: tinh chỉnh từ điển ASR tiếng Việt và mẫu biên bản theo nhóm nghề giữ chân cao như Đợt 1 (chỉ FIX 1 lần) |
| Ngày 60 | G2 (Tỷ suất lãi gộp sau toàn bộ chi phí AI) | ≥ 56,6% trong kỳ đối soát tháng thứ 2 | Bảng đối soát webhook thanh toán thực thu với hoá đơn API ASR + LLM đã tách riêng trả phí và miễn phí | PIVOT: bỏ mô hình Freemium B2C miễn phí, chuyển sang Hard Paywall dùng thử 14 ngày gắn thẻ hoặc bán gói nhóm B2B |
| Ngày 90 | G1 (Tỷ lệ rời bỏ trả phí hằng tháng) | ≤ 5,6%/tháng trên toàn bộ thuê bao đến hạn gia hạn kỳ 2–3 | Báo cáo đối soát giao dịch gia hạn thành công và huỷ gói sau 3 ngày ân hạn xuất từ cổng thanh toán | KILL: đóng mảng app B2C cá nhân, dừng toàn bộ kênh thu hút người dùng và hoàn trả phần phí chu kỳ còn dư |

- KILL CRITERIA: Đến ngày 14/03/2027 (Cổng Ngày 90), nếu tỷ lệ rời bỏ trả phí hằng tháng G1 vẫn vượt 8,5%/tháng hoặc tỷ suất lãi gộp sau chi phí AI G2 vẫn dưới 47,8% dù đã đổi sang dùng thử 3 cuộc họp trọn đời, Keeply sẽ ngừng hoàn toàn sản phẩm B2C cá nhân.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| O3 · Tỷ lệ biên bản họp dùng được ngay không sửa nặng | Gắn sự kiện `summary_copied`/`summary_exported` và log tỷ lệ ký tự sửa tay (`edit_distance_ratio`) trong trình soạn thảo của app (2 tuần kỹ thuật + 2 tuần đo mốc nền) | 11/01/2027 |
| G1 · Tỷ lệ rời bỏ trả phí hằng tháng | Chờ tập 610 thuê bao trả phí của tháng đầu đi qua đủ kỳ hạn thanh toán 30 ngày kế tiếp cộng 3 ngày ân hạn trên cổng thanh toán | 14/01/2027 |
