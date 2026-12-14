# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Nhà xe trả 1.200đ/phút đàm thoại thông qua nền tảng phần mềm bán vé, sau đó nền tảng và chúng tôi chia đôi 50% doanh thu.
- Ai dùng: Hành khách gọi tới hotline nhà xe để đặt vé là người dùng trực tiếp bot thoại, còn nhà xe nhận mã đặt chỗ trên phần mềm bán vé.
- Chạm người dùng cuối: Có bên trung gian là nền tảng phần mềm bán vé (giới thiệu nhà xe và chia 50% doanh thu), nhưng chúng tôi chạm trực tiếp được người dùng cuối qua bề mặt cuộc gọi thoại hotline (giọng nói bot AI và log hội thoại đặt vé).

## Câu chốt loại

- Loại: B2B2C
- Câu chốt: Chúng tôi là B2B2C vì tiền đến từ nhà xe thông qua nền tảng phần mềm bán vé chia đôi 50% doanh thu, người dùng cuối thật sự là hành khách gọi đặt vé của nhà xe, và chúng tôi chạm trực tiếp được họ qua bề mặt cuộc gọi thoại hotline và log hội thoại của bot AI.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Tỷ lệ kích hoạt nhà xe đối tác (Partner activation) | Đo được hôm nay | Log cuộc gọi tổng đài kết hợp danh sách nhà xe mà nền tảng phần mềm đã giới thiệu |
| Tỷ lệ hoàn tất đặt vé qua bot (Bot completion rate) | Đo được hôm nay | Log hội thoại bot AI và log API tạo mã đặt chỗ thành công trên phần mềm nhà xe |
| Tỷ lệ chuyển tổng đài viên (Escalation rate) | Đo được hôm nay | Log sự kiện chuyển cuộc gọi (transfer event) của hệ thống tổng đài SIP/PBX |
| Chi phí AI mỗi phút đàm thoại (AI cost per minute) | Đo được hôm nay | Khối 1 (380đ/phút) và hóa đơn hằng tuần của nhà cung cấp STT, LLM, TTS, tổng đài |
| Thời lượng xử lý trung bình mỗi cuộc gọi (AHT) | Đo được hôm nay | Báo cáo chi tiết cuộc gọi (CDR) của hệ thống tổng đài theo ngày/tuần |
| Tỷ suất lãi gộp sau chia (Net gross margin after rev-share) | Đo được hôm nay | Khối 1 (giá 1.200đ/phút, chia 50%, chi phí AI 380đ/phút) và bảng đối soát cước tháng |
| Tỷ lệ giữ chân nhà xe hoạt động 30 ngày (Partner retention) | Chưa đo được, làm được trong 2 tuần | Cần chạy đủ chu kỳ 30 ngày thứ hai để đếm số nhà xe còn duy trì lưu lượng gọi tối thiểu |
| Tỷ lệ hành khách gọi lại lần 2 qua bot (End-user repeat rate) | Chưa đo được, làm được trong 2 tuần | Cần gắn mã hóa số điện thoại người gọi (hashed caller ID) trong log để đếm lượt gọi lặp lại |
| Mức độ hài lòng hành khách sau cuộc gọi (End-user CSAT) | Chưa biết cách đo | Chưa có luồng khảo sát bấm phím cuối cuộc gọi và hành khách thường cúp máy ngay sau khi chốt vé nên chưa rõ cách đo ít nhiễu |
