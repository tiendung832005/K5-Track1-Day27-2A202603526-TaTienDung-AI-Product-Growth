# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

- Chọn 5 chỉ số quan trọng nhất, ưu tiên chỉ số báo sớm; mỗi chỉ số một luật. Ghi `id` ở tiêu đề luật.
- Ngưỡng trong NẾU lấy từ `3-thresholds.md`.
- Luật ngừng (vế THÌ bảo bạn dừng một việc đang làm): thêm `⏹` cuối tiêu đề. **Ít nhất 2 luật ⏹.**
- Vế THÌ không dùng: xem xét, cân nhắc, đánh giá lại, theo dõi thêm.
- Vế KHÔNG THÌ: phản xạ đầu tiên của bạn khi đèn này đỏ, viết thành điều cấm.
- Dòng `VÀ` tuỳ chọn: không cần thì xoá dòng đó.

## Luật 1 · L2 ⏹
- NẾU: L2 (Giữ chân hoạt động tuần 2 theo nhịp họp) < 40,0%
- TRONG: 2 cohort tuần liên tiếp
- VÀ: mỗi cohort tuần có từ 100 tài khoản đã kích hoạt ở tuần 1 trở lên
- THÌ: Đóng băng 100% ngân sách quảng cáo trả phí thu hút người dùng mới vào sáng thứ Hai, đồng thời gọi phỏng vấn trực tiếp 15 người dùng bỏ cuộc ở tuần 2 và đối chiếu 50 biên bản của họ để sửa lỗi tóm tắt hoặc nhận dạng tiếng Việt.
- KHÔNG THÌ: Tuyệt đối không đổ thêm ngân sách quảng cáo để bù lượng người dùng rơi rụng, và cấm bắn thông báo đẩy ép mở app mỗi ngày trái với nhịp họp tự nhiên hằng tuần.

## Luật 2 · L1
- NẾU: L1 (Tỷ lệ kích hoạt biên bản đầu trong 7 ngày) < 18,0%
- TRONG: 2 tuần liên tiếp
- VÀ: mỗi tuần có từ 200 tài khoản đăng ký mới trở lên
- THÌ: Gỡ bỏ toàn bộ màn hình khảo sát phụ trong luồng đăng ký để đưa người dùng thẳng vào nút ghi âm hoặc tải file họp thật trong 60 giây đầu, và sửa ngay bước gây rớt phễu cao nhất trên log sự kiện tuần qua.
- KHÔNG THÌ: Cấm đếm cả lượt xem biên bản mẫu hay bản ghi thử dưới 5 phút vào L1 để làm đẹp báo cáo, và không mua thêm lưu lượng quảng cáo giá rẻ sai tệp người đi làm.

## Luật 3 · L3 ⏹
- NẾU: L3 (Tỷ trọng thuê bao trả phí dùng nặng AI trên 16.200đ/tuần) > 21,0%
- TRONG: 2 tuần liên tiếp
- VÀ: tập thuê bao trả phí đang hoạt động có từ 50 người trở lên
- THÌ: Ngắt quyền ghi âm không giới hạn của gói 99.000đ đối với thuê bao đăng ký mới bằng trần 25 giờ họp/tháng, đồng thời tách gói Pro Heavy 249.000đ/tháng cho nhóm dùng trên 25 giờ từ thứ Hai tới.
- KHÔNG THÌ: Tuyệt đối không âm thầm hạ mô hình tóm tắt của toàn bộ khách đang trả phí xuống mô hình rẻ kém chất lượng khiến biên bản sai ý và kích hoạt làn sóng huỷ gói G1.

## Luật 4 · G2 ⏹
- NẾU: G2 (Tỷ suất lãi gộp sau toàn bộ chi phí AI) < 47,8%
- TRONG: 1 kỳ chốt sổ tháng (30 ngày)
- VÀ: hệ thống có từ 500 thuê bao trả phí hoặc từ 5.000 người dùng miễn phí phát sinh chi phí trở lên
- THÌ: Dừng cơ chế cấp lại miễn phí 3 cuộc họp mỗi tháng (đổi thành tối đa 3 cuộc họp dùng thử trọn đời tài khoản) và cắt ngay chiến dịch quảng cáo mở rộng đang bơm tệp người dùng miễn phí giữ chân kém từ sáng thứ Hai.
- KHÔNG THÌ: Tuyệt đối không đổ thêm ngân sách quảng cáo chạy theo tổng lượt đăng ký mới hay giảm giá gói 99.000đ/tháng khi mỗi thuê bao trả phí đang phải gánh quá nhiều người dùng miễn phí đốt tiền AI.

## Luật 5 · O2
- NẾU: O2 (Chi phí AI bình quân mỗi thuê bao trả phí quy đổi tháng) > 35.000đ/tháng
- TRONG: 2 tuần đo liên tiếp
- VÀ: tập đo có từ 50 thuê bao trả phí hoạt động trở lên sau khi đã loại trừ lượt gọi lại API do lỗi máy chủ
- THÌ: Bật bộ lọc cắt khoảng lặng âm thanh (VAD) trước khi gửi file lên ASR và chuyển các bước trích xuất đầu việc đơn giản sang mô hình ngôn ngữ nhỏ để kéo chi phí suy luận mỗi cuộc họp xuống dưới trần ngay trong tuần tới.
- KHÔNG THÌ: Cấm cắt bớt quá 20% ngữ cảnh transcript gốc gửi vào mô hình tóm tắt làm mất quyết định quan trọng trong biên bản họp của khách hàng.

## Guardrail

- Khi tối ưu giảm chi phí AI bình quân (O2), áp trần giờ họp nhóm dùng nặng (L3) hoặc đổi hạn mức dùng thử để cứu lãi gộp (G2), chỉ số giữ chân hoạt động tuần 2 (L2) không được giảm quá 3 điểm phần trăm và không được tụt dưới 49,0% hiện tại (khi O3 có mốc ngày 11/01/2027 thì O3 không được giảm quá 5 điểm phần trăm); đồng thời khi đẩy tỷ lệ chuyển đổi trả phí (O1), tỷ lệ rời bỏ trả phí tháng kế tiếp (G1) không được vượt 5,6%/tháng. Mọi thay đổi vi phạm guardrail phải được hoàn tác trong vòng 48 giờ.
