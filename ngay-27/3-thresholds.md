# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Tỷ lệ kích hoạt nhà xe đối tác | ≥ 50% | 30%–49% | < 30% | NGÀNH: Bộ chỉ số B2B2C trong deck Day 27 (Partner activation) · kiểm tra 14/12/2026 | Mức ngành B2B2C yêu cầu ít nhất một nửa đối tác giới thiệu phải phát sinh lưu lượng thật mới tạo đủ quy mô phút gọi bù chi phí triển khai. |
| L2 | Tỷ lệ hoàn tất đặt vé qua bot | ≥ 65% | 45%–64% | < 45% | TỰ TÍNH: xem phép tính L2 | Dưới 45% thì số lượt gọi thất bại khiến chi phí AI mỗi vé vượt quá doanh thu giữ lại của một cuộc gọi thành công. |
| O1 | Tỷ lệ chuyển tổng đài viên | ≤ 15% | 16%–25% | > 25% | NGÀNH: Bộ chỉ số B2B2C / Voice AI trong deck Day 27 · kiểm tra 14/12/2026 | Chuyển người quá 25% làm nhà xe vẫn phải trực tổng đài nhiều như cũ và mất lý do duy trì bot. |
| O2 | Chi phí AI mỗi phút đàm thoại | ≤ 360đ/phút | 361–420đ/phút | > 420đ/phút | TỰ TÍNH: xem phép tính O2 | Muốn giữ lãi gộp sau chia đạt mục tiêu tối thiểu 40% trên mức thu 600đ/phút thì chi phí AI không được vượt quá 360đ/phút. |
| O3 | Thời lượng xử lý trung bình mỗi cuộc gọi | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 28/12/2026 | Chưa có số liệu lịch sử chuẩn về độ dài hội thoại đặt vé theo từng tuyến xe nên cần đo đủ 2 tuần đầu trước khi chốt ngưỡng. |
| G1 | Tỷ lệ giữ chân nhà xe hoạt động 30 ngày | ≥ 85% | 70%–84% | < 70% | NGÀNH: Bộ chỉ số B2B2C trong deck Day 27 (Partner retention) · kiểm tra 14/12/2026 | Giữ chân dưới 70% sau 30 ngày đồng nghĩa phễu đối tác bị rò rỉ nghiêm trọng và tăng trưởng phút gọi sẽ chững lại. |
| G2 | Tỷ suất lãi gộp sau chia | ≥ 40% | 30%–39,9% | < 30% | TỰ TÍNH: xem phép tính G2 | Mục tiêu Khối 1 đòi hỏi lãi gộp sau chia đạt tối thiểu 40% và dưới 30% thì biên lãi mỏng không đủ nuôi chi phí vận hành. |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Suy ngược từ Khối 1 của bài bạn chọn (bài D: file Day 24), ghi từng bước có số, có phép toán, có dấu `=` hoặc `≈`. Tự bấm máy tính lại mọi phép tính AI đưa ra.

### L2

- Khối 1: Doanh thu nhà xe trả = 1.200đ/phút, chia nền tảng 50% → Doanh thu thực nhận = 1.200 × (1 − 0,5) = 600đ/phút.
- Khối 1: Chi phí AI = 380đ/phút. Với 1 cuộc gọi đặt vé thành công dài 3 phút, doanh thu giữ lại = 600 × 3 = 1.800đ và chi phí AI = 380 × 3 = 1.140đ.
- Nếu tỷ lệ hoàn tất là L2, trung bình cần (1 ÷ L2) cuộc gọi để tạo 1 vé; ở ngưỡng Đỏ L2 = 45% thì cần 1 ÷ 0,45 ≈ 2,22 lượt gọi.
- Khi đó tổng chi phí AI cho 1 vé (tính trên độ dài trung bình 3 phút) = 1.140 × 2,22 ≈ 2.531đ > 1.800đ (vượt doanh thu giữ lại của cuộc gọi tạo vé).
- Ở ngưỡng Xanh L2 = 65% (tương ứng 100% − 15% chuyển người − 20% khách cúp máy hỏi giờ), số lượt gọi/vé = 1 ÷ 0,65 ≈ 1,54 và chi phí AI/vé = 1.140 × 1,54 ≈ 1.756đ < 1.800đ.

### O2

- Khối 1: Nhà xe trả 1.200đ/phút, chia 50% cho nền tảng → Doanh thu giữ lại = 1.200 × 50% = 600đ/phút.
- Khối 1: Mục tiêu lãi gộp sau chia ≥ 40% → Lãi gộp tối thiểu mỗi phút = 600 × 40% = 240đ/phút.
- Chi phí AI tối đa mỗi phút để đạt mức Xanh = 600 − 240 = 360đ/phút (thấp hơn mức 380đ/phút hiện tại ở Khối 1 nên cần tối ưu thêm 20đ/phút).
- Ngưỡng Đỏ ứng với mức lãi gộp tối thiểu 30% (600 × 30% = 180đ/phút) → Chi phí AI trần = 600 − 180 = 420đ/phút (vượt 420đ/phút là ĐỎ).

### G2

- Khối 1: Doanh thu giữ lại sau chia 50% = 1.200 × 50% = 600đ/phút.
- Khối 1: Với chi phí AI hiện tại = 380đ/phút → Lãi gộp sau chia hiện tại = 600 − 380 = 220đ/phút.
- Tỷ suất lãi gộp sau chia hiện tại = 220 ÷ 600 ≈ 36,7% (đang nằm ở vùng VÀNG so với mục tiêu công ty ≥ 40%).
- Ngưỡng Xanh theo mục tiêu Khối 1 = ≥ 40% (tương ứng chi phí AI ≤ 360đ/phút).
- Ngưỡng Đỏ khi chi phí AI vượt 420đ/phút → Lãi gộp = 600 − 420 = 180đ/phút → 180 ÷ 600 = 30% (dưới 30% là ĐỎ).
