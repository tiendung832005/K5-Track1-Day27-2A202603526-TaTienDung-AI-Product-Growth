# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Cá nhân người đi làm tự cài ứng dụng và tự bấm thanh toán gói thuê bao `99.000đ/tháng` bằng tiền cá nhân qua kho ứng dụng hoặc cổng thanh toán.
- Ai dùng: Chính cá nhân người đăng ký (gói miễn phí 3 cuộc họp/tháng hoặc gói trả phí `99.000đ/tháng`) trực tiếp mở Keeply hằng tuần để ghi âm cuộc họp và đọc biên bản do AI viết.
- Chạm người dùng cuối: Không có trung gian vì Keeply phân phối ứng dụng trực tiếp tới người dùng cuối, sở hữu toàn bộ bề mặt tương tác trong app, dữ liệu sự kiện hành vi và kênh thu tiền trực tiếp.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Chúng tôi là B2C vì tiền đến trực tiếp từ cá nhân người dùng tự trả gói 99.000đ/tháng, người trả tiền cũng chính là người mở app ghi biên bản họp hằng tuần, và chúng tôi chạm trực tiếp người dùng cuối qua ứng dụng Keeply mà không qua doanh nghiệp hay nền tảng trung gian nào.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Tỷ lệ kích hoạt tuần đầu (W1 Activation) | Đo được hôm nay | Bảng sự kiện sản phẩm (`user_registered` kết hợp `meeting_summary_completed` với bản ghi âm ≥ 5 phút trong 7 ngày đầu). |
| Giữ chân theo nhịp tự nhiên hằng tuần (W2 / W4 Cohort Retention) | Đo được hôm nay | Báo cáo cohort theo tuần đăng ký trên bảng sự kiện `meeting_summary_completed` của ứng dụng. |
| Tỷ lệ chạm trần 3 cuộc họp miễn phí (Free Quota Hit Rate) | Đo được hôm nay | Bảng đếm hạn mức tháng `user_monthly_quota` (`plan = free` và `meetings_used = 3`). |
| Tỷ lệ chuyển đổi miễn phí sang trả phí 30 ngày (Free-to-Paid Conversion) | Đo được hôm nay | Đối soát bảng người dùng mới với webhook giao dịch thành công lần đầu từ App Store / Google Play / Stripe. |
| Chi phí thu hút mỗi khách trả phí (Paid CAC) | Đo được hôm nay | Khối 1 (`420.000đ/người trả tiền`) và báo cáo chi tiêu quảng cáo chia cho số thuê bao trả phí mới từ kênh quảng cáo. |
| Chi phí AI bình quân mỗi thuê bao trả phí | Đo được hôm nay | Khối 1 (`28.000đ/tháng`) và bảng log gọi API ASR + token LLM gắn theo `user_id` của tập `plan = paid`. |
| Tỷ trọng và chi phí AI nhóm trả phí dùng nặng (P90 Heavy Users) | Đo được hôm nay | Khối 1 (`10%` nhóm nặng nhất tốn `85.000đ/người/tháng`) và truy vấn phân vị chi phí API ASR + LLM theo tuần trên từng `user_id`. |
| Chi phí AI mỗi người dùng miễn phí | Đo được hôm nay | Khối 1 (`2.500đ/tháng`) và log tiêu thụ API ASR + LLM của tập tài khoản `plan = free`. |
| Tỷ suất lãi gộp sau toàn bộ chi phí AI (AI Gross Margin) | Đo được hôm nay | Khối 1 và báo cáo đối soát doanh thu thực thu gói `99.000đ` trừ tổng hoá đơn API ASR + LLM của cả gói trả phí và miễn phí. |
| Tỷ lệ biên bản họp dùng được ngay không phải sửa nặng | Chưa đo được, làm được trong 2 tuần | Hiện mới log sự kiện tạo xong biên bản; cần gắn thêm sự kiện `summary_copied`/`summary_exported` và đo tỷ lệ ký tự sửa tay (`edit_distance_ratio`) trong trình soạn thảo. |
| Tỷ lệ rời bỏ trả phí hằng tháng (Monthly Paid Churn) | Chưa đo được, làm được trong 2 tuần | Nếu sản phẩm mới chạy tháng đầu thì các thuê bao kỳ 1 chưa hết chu kỳ 30 ngày để chốt tỷ lệ huỷ gia hạn thực tế; cần chờ kỳ thu tiền tháng 2 trên cổng thanh toán. |
| LTV thực tế và tỷ số LTV/CAC | Chưa đo được, làm được trong 2 tuần | Khối 1 mới có mục tiêu `LTV/CAC ≥ 3`; cần dữ liệu gia hạn thực của ít nhất 2–3 kỳ thanh toán để ước lượng đường cong giữ chân trả phí thay vì đoán. |
| Tỷ lệ biên bản Keeply thực sự giúp ra quyết định ngoài ứng dụng | Chưa biết cách đo | Khi người dùng chỉ đọc biên bản trên màn hình điện thoại hoặc chụp màn hình gửi vào nhóm chat riêng ngoài Keeply, hệ thống không thể quan sát hành vi sử dụng ngoài app mà không xâm phạm quyền riêng tư. |
