# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Tổng đài AI đặt vé nhà xe
- Loại: B2B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Tỷ lệ kích hoạt nhà xe đối tác · hiện 7,1% (1/14 trong 14 ngày) · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Tỷ lệ kích hoạt nhà xe đối tác | 1 ÷ 14 = 7,1% trong 14 ngày (tổng 60 ngày: 5/14 = 35,7%) | ≥ 50% / 30%–49% / < 30% | NGÀNH | G1 | ĐỎ |
| BÁO SỚM | L2 | Tỷ lệ hoàn tất đặt vé qua bot | Chưa có trong Khối 2 | ≥ 65% / 45%–64% / < 45% | TỰ TÍNH | G1 | XÁM |
| VẬN HÀNH | O1 | Tỷ lệ chuyển tổng đài viên | 31% (Khối 2; 2 nhà xe phàn nàn bot nói dài) | ≤ 15% / 16%–25% / > 25% | NGÀNH | L2 | ĐỎ |
| VẬN HÀNH | O2 | Chi phí AI mỗi phút đàm thoại | 380đ/phút (đơn giá Khối 1 trên 66.000 phút Khối 2) | ≤ 360đ / 361–420đ / > 420đ | TỰ TÍNH | G2 | VÀNG |
| VẬN HÀNH | O3 | Thời lượng xử lý trung bình mỗi cuộc gọi | Chưa có trong Khối 2 (đang đo 2 chu kỳ) | chưa có mốc | TỰ ĐO | O2 | XÁM |
| KẾT QUẢ | G1 | Tỷ lệ giữ chân nhà xe hoạt động 30 ngày | Chưa tách được nhóm nhà xe tháng T và T+1 từ Khối 2 | ≥ 85% / 70%–84% / < 70% | NGÀNH | — | XÁM |
| KẾT QUẢ | G2 | Tỷ suất lãi gộp sau chia | (600 − 380) ÷ 600 = 36,7% (66.000 phút · lãi gộp 14,52 triệu) | ≥ 40% / 30%–39,9% / < 30% | TỰ TÍNH | — | VÀNG |

## 5 luật (⏹ = luật ngừng)

1. Luật 1 · L1 ⏹: NẾU L1 < 30% TRONG 2 tuần liên tiếp VÀ nền tảng đã giới thiệu ≥ 6 nhà xe trong 2 tuần THÌ dừng nhận nhà xe mới và cử người hỗ trợ cấu hình hotline cho nhóm đang tồn KHÔNG THÌ không ký thêm đối tác mới khi nhóm cũ chưa kích hoạt.
2. Luật 2 · L2 ⏹: NẾU L2 < 45% TRONG 2 tuần liên tiếp VÀ có ≥ 300 cuộc gọi đặt vé/tuần THÌ tạm dừng mở tuyến xe mới và rút gọn kịch bản về 3 trường bắt buộc KHÔNG THÌ không đổi nhà cung cấp TTS hay ẩn tỷ lệ cuộc gọi rớt.
3. Luật 3 · O2 ⏹: NẾU O2 > 420đ/phút TRONG 2 tuần liên tiếp VÀ có ≥ 1.000 phút tính cước/tuần THÌ ngắt LLM nặng ở lượt đơn giản và giới hạn bot hỏi lại tối đa 2 lần KHÔNG THÌ không giảm giá cước 1.200đ/phút hay tăng % chia doanh thu cho nền tảng.
4. Luật 4 · O1: NẾU O1 > 25% TRONG 2 tuần liên tiếp VÀ có ≥ 300 cuộc gọi/tuần THÌ gọi điện nghe lại 20 bản ghi chuyển người và vá 3 nhánh hỏi đáp gây kẹt trước sáng thứ Hai KHÔNG THÌ không tắt nút chuyển tổng đài viên để làm đẹp tỷ lệ.
5. Luật 5 · G2: NẾU G2 < 30% TRONG 1 tháng đối soát VÀ có ≥ 5.000 phút tính cước/tháng THÌ đàm phán lại bậc giá API STT/LLM theo sản lượng và áp mức phút tối thiểu cho nhà xe nhỏ KHÔNG THÌ không trợ giá chạy lỗ cho nhà xe ít cuộc gọi.

- GUARDRAIL: Khi đẩy L1 hoặc tổng số phút đàm thoại lên cao, O1 không được vượt 25% và O2 không được vượt 420đ/phút; vượt một trong hai mức này thì đợt đẩy không tính là thắng.
- LUẬT CHẠY ĐẦU TIÊN: Luật 4, vì O1 đạt 31% (> 25%) xuyên suốt tháng trên tổng 66.000 phút (~5.500 cuộc/tuần >> 300 cuộc/tuần), thỏa cả 3 vế NẾU–TRONG–VÀ; trong khi L1 tuy ĐỎ (7,1% < 30%) nhưng 14 nhà xe trong 60 ngày (~3,5 nhà xe/2 tuần) chưa đủ cỡ mẫu ≥ 6 nhà xe/2 tuần của Luật 1.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | O1 · % cuộc gọi chuyển tổng đài viên | ≤ 25% | File log chuyển cuộc gọi (transfer CSV) 4 tuần từ tổng đài SIP và biên bản nghe 20 cuộc gọi lỗi | FIX: rút gọn kịch bản hội thoại về 3 trường bắt buộc và tách riêng nhánh hỏi giờ xe |
| Ngày 60 | L1 · Tỷ lệ kích hoạt nhà xe đối tác | ≥ 50% | Danh sách đối chiếu nhà xe nền tảng giới thiệu và báo cáo CDR đạt ≥ 20 cuộc gọi thật trong 14 ngày | PIVOT: chuyển từ tự kích hoạt sang gói kỹ sư cấu hình hotline trực tiếp cho từng nhà xe |
| Ngày 90 | G2 · Tỷ suất lãi gộp sau chia | ≥ 40% | Bảng đối soát doanh thu chia 50% với nền tảng và hóa đơn thật tháng 3 của STT/LLM/TTS/SIP | KILL: dừng kênh chia doanh thu 50% hiện tại và chuyển sang bán trực tiếp B2B cho nhà xe lớn |

- KILL CRITERIA: Nếu tới ngày 14/03/2027 (Ngày 90) mà tỷ suất lãi gộp sau chia (G2) vẫn dưới 30% hoặc tỷ lệ kích hoạt nhà xe (L1) vẫn dưới 30% sau khi đã sửa quy trình, thì dừng mô hình phân phối chia 50% qua nền tảng hiện tại.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L2 · Tỷ lệ hoàn tất đặt vé qua bot | Gắn webhook đối chiếu log cuộc gọi bot với API tạo mã đặt chỗ thành công trên phần mềm nhà xe | 28/12/2026 |
| O3 · Thời lượng xử lý trung bình mỗi cuộc gọi | Xuất báo cáo CDR tách riêng cuộc gọi hoàn tất bởi bot (loại bỏ cuộc gọi rớt dưới 10 giây) trong 2 chu kỳ tuần | 28/12/2026 |
| G1 · Tỷ lệ giữ chân nhà xe hoạt động 30 ngày | Gắn mã định danh nhà xe theo tháng kích hoạt (cohort) và đợi kết thúc chu kỳ 30 ngày tiếp theo | 14/01/2027 |
