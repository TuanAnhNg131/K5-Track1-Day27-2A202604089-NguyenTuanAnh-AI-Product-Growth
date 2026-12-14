# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

- Chọn 5 chỉ số quan trọng nhất, ưu tiên chỉ số báo sớm; mỗi chỉ số một luật. Ghi `id` ở tiêu đề luật.
- Ngưỡng trong NẾU lấy từ `3-thresholds.md`.
- Luật ngừng (vế THÌ bảo bạn dừng một việc đang làm): thêm `⏹` cuối tiêu đề. **Ít nhất 2 luật ⏹.**
- Vế THÌ không dùng: xem xét, cân nhắc, đánh giá lại, theo dõi thêm.
- Vế KHÔNG THÌ: phản xạ đầu tiên của bạn khi đèn này đỏ, viết thành điều cấm.
- Dòng `VÀ` tuỳ chọn: không cần thì xoá dòng đó.

## Luật 1 · L1 ⏹
- NẾU: L1 < 30%
- TRONG: 2 tuần liên tiếp
- VÀ: nền tảng đã giới thiệu tối thiểu 6 nhà xe trong 2 tuần đó
- THÌ: Dừng nhận thêm nhà xe mới từ nền tảng và cử người trực tiếp hỗ trợ cấu hình hotline cùng tài khoản mẫu cho các nhà xe đang tồn
- KHÔNG THÌ: Không ký thêm đối tác hay chạy chiến dịch mở rộng nhà xe mới khi nhóm cũ chưa kích hoạt

## Luật 2 · L2 ⏹
- NẾU: L2 < 45%
- TRONG: 2 tuần liên tiếp
- VÀ: tổng số cuộc gọi khách có ý định đặt vé đạt tối thiểu 300 cuộc/tuần
- THÌ: Tạm dừng mở rộng bot cho tuyến xe mới và rút gọn kịch bản hỏi đáp về đúng 3 trường bắt buộc (tuyến, giờ, số lượng vé)
- KHÔNG THÌ: Không đổ lỗi cho chất lượng giọng đọc để đổi nhà cung cấp TTS hay ẩn tỷ lệ cuộc gọi rớt

## Luật 3 · O2 ⏹
- NẾU: O2 > 420đ/phút
- TRONG: 2 tuần liên tiếp
- VÀ: tổng lưu lượng đàm thoại tính cước đạt tối thiểu 1.000 phút/tuần
- THÌ: Ngắt mô hình LLM nặng ở các lượt chào hỏi và xác nhận đơn giản để chuyển sang mô hình nhỏ hơn, đồng thời giới hạn số lượt bot hỏi lại tối đa 2 lần
- KHÔNG THÌ: Không tự ý giảm giá cước 1.200đ/phút cho nhà xe hay tăng % chia doanh thu cho nền tảng để lấy thêm phút gọi

## Luật 4 · O1
- NẾU: O1 > 25%
- TRONG: 2 tuần liên tiếp
- VÀ: mỗi tuần có tối thiểu 300 cuộc gọi bot AI tiếp nhận
- THÌ: Gọi điện nghe lại 20 bản ghi cuộc gọi bị chuyển người nhiều nhất, vá ngay 3 nhánh hỏi đáp gây kẹt hàng đầu trước sáng thứ Hai
- KHÔNG THÌ: Không tắt tùy chọn bấm phím chuyển sang tổng đài viên hoặc nâng độ khó để làm đẹp tỷ lệ chuyển

## Luật 5 · G2
- NẾU: G2 < 30%
- TRONG: 1 tháng đối soát tài chính
- VÀ: tổng thời lượng đàm thoại tính cước trong tháng đạt tối thiểu 5.000 phút
- THÌ: Đàm phán lại bậc giá API với nhà cung cấp STT/LLM theo cam kết sản lượng và áp mức phút tối thiểu mỗi tháng cho từng nhà xe nhỏ
- KHÔNG THÌ: Không tiếp tục trợ giá chạy lỗ cho các nhà xe ít cuộc gọi với hy vọng tự nhiên có lãi khi quy mô lớn

## Guardrail

- Khi đẩy L1 (tỷ lệ kích hoạt nhà xe) hoặc tổng số phút đàm thoại hằng tuần lên cao, O1 (tỷ lệ chuyển tổng đài viên) không được vượt quá 25% và O2 (chi phí AI mỗi phút) không được vượt quá 420đ/phút; vượt một trong hai mức này thì đợt đẩy kích hoạt đó không tính là thắng.
