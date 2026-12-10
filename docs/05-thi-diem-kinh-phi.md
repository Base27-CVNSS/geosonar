# Đề cương thí điểm, kinh phí sơ bộ và tiêu chí quyết định

> **Tất cả chi phí là giả định lập kế hoạch**, không phải báo giá nhà cung cấp, dự toán phê duyệt hay chi phí đã được kiểm tra tại ngày lập báo cáo. Tiền Việt Nam (VNĐ), chưa bao gồm VAT và chi phí chủ đầu tư.

## 1. Thời gian và cổng quyết định

| Giai đoạn | Thời gian dự kiến | Đầu ra bắt buộc | Quyết định |
|---|---|---|---|
| 0. Chuẩn bị | 0–1 tháng | Điều kiện nuôi, tài liệu quyền sử dụng, thiết kế lấy mẫu, baseline | Đủ dữ liệu để thiết kế? |
| 1. Phòng thí nghiệm | 2–3 tháng | Hydrophone có kiểm tra đáp tuyến, bộ ghi, WAV có timestamp | Tiếng cần nghe vượt nền nhiễu? |
| 2. Bể/ao thử nghiệm | 4–6 tháng | Âm, video, IoT, nhật ký và dữ liệu nhãn | Có tín hiệu hữu ích và ổn định? |
| 3. Kiểm định đối chứng | 7–9 tháng | So sánh PAM + IoT với IoT-only, test ngoài mẫu | Có cải thiện đáng tin? |
| 4. Mở rộng có điều kiện | 10–12 tháng | Chi phí/vụ, bảo trì, FCR, đánh giá rủi ro | Đầu tư, tinh chỉnh hoặc dừng |

## 2. Phạm vi thử nghiệm

**Tuyến A:** bể cá tra được kiểm soát; mục tiêu tạo dữ liệu căn cứ và nhận diện bất thường, **không nghiên cứu gây bệnh chủ động**. **Tuyến B:** ao/bể tôm thẻ hoặc tôm sú có nhật ký cho ăn, cân đối nước. Nhóm đối chứng trong cùng điều kiện chỉ dùng chỉ số IoT/truyền thống. Gán nhãn bằng video/người quan sát độc lập, hạn chế nhiễu do lịch ăn, mật độ, thời tiết, sục khí.

## 3. Dự toán khung (tham khảo)

| Khoản mục | Phương án tối thiểu | Phương án có đối chứng nhiều kênh |
|---|---:|---:|
| Hydrophone và/hoặc linh kiện DIY, phụ kiện chống nước | 3–15 triệu | 15–60 triệu |
| Ghi âm, ADC, tiền khuếch đại, nguồn cách ly | 6–20 triệu | 20–80 triệu |
| Cảm biến môi trường & kiểm tra hiệu chuẩn | 8–25 triệu | 20–60 triệu |
| Máy biên, lưu trữ và mạng | 5–20 triệu | 15–50 triệu |
| Camera, gắn lắp, bảo vệ hiện trường | 5–15 triệu | 15–40 triệu |
| Nhân công, thu dữ liệu, gán nhãn, kiểm định | 30–90 triệu | 100–300 triệu |
| **Tổng trước dự phòng** | **57–190 triệu** | **185–575 triệu** |
| **Dự phòng giả định 15%** | **8,55–28,5 triệu** | **27,75–86,25 triệu** |
| **Tổng sơ bộ** | **65,55–218,5 triệu** | **212,75–661,25 triệu** |

Đây là khoảng chi phí quy mô thí điểm R&D, **không bao gồm** xây ao/bể mới, cấp điện lớn, thuê đất, tổn thất sản xuất, thiết bị sonar thương mại hoặc triển khai nhiều trang trại. Cần lấy báo giá, tính bảo trì, dự phòng thời tiết và chi phí hiệu chuẩn trước khi phê duyệt.

## 4. KPI đề xuất (ngưỡng chỉ là mục tiêu thí điểm)

| Nhóm | Chỉ số | Mục tiêu đề xuất / cách kiểm chứng |
|---|---|---|
| Thu thập | Thời gian dữ liệu hợp lệ | ≥ 95% trong cửa sổ đo dự kiến, tính theo log độc lập |
| Dữ liệu | Tỷ lệ thiếu metadata/timestamp | ≤ 2% sau kiểm tra QA |
| Phát hiện | Precision, Recall, F1; báo động giả/giờ | Báo cáo đầy đủ theo ao và ngày, không chỉ accuracy |
| Định vị | Sai số trung vị và P90 | Đo theo nguồn thử tại tọa độ đã biết; chưa ấn định mét trước khảo sát |
| AI | Giá trị tăng thêm so baseline IoT | So sánh trên test phân nhóm độc lập kèm khoảng tin cậy |
| Nuôi | FCR, thức ăn dư, chất lượng nước | Thử nghiệm đối chứng, kiểm tra tải lọc và tăng trưởng |
| Vận hành | Chi phí/vụ, thời gian bảo trì, sự cố | Nhật ký chi phí và lỗi, kiểm định trước mở rộng |

Không đặt sẵn đích giảm FCR 10–20% hay dự báo bệnh trước 24 giờ như một kết quả chắc chắn. Nếu tín hiệu âm không vượt nhiễu đủ ổn định, chấm dứt mở rộng mảng đắt tiền, dùng lại cảm biến/giải pháp không âm học.

## 5. Rủi ro và biện pháp

| Rủi ro | Mức độ | Giải pháp |
|---|---|---|
| Rò điện / nước vào thiết bị | Cao | Nguồn cách ly, bảo vệ, kiểm định chống nước và người phụ trách |
| Nhiễu sục khí, bơm, mưa | Cao | Nhật ký vận hành, tối ưu lắp đặt, tách thử nghiệm |
| Sai nhãn và dữ liệu rò rỉ | Cao | Gán nhãn mù, tách train/test theo ao và vụ |
| Suy diễn âm thanh thành bệnh | Cao | Cấp cảnh báo minh bạch, chỉ chẩn đoán qua xét nghiệm |
| Quy mô lưu âm vượt hạ tầng | Trung bình | Ghi theo sự kiện, nén/lưu trữ vòng, sao lưu |
| Phụ thuộc nguồn mở | Trung bình | Kiểm tra giấy phép, khóa phiên bản, thử nghiệm tái lập |
| Không thu hồi chi phí | Cao | So sánh đối chứng trước quyết định đầu tư |

## 6. Quy tắc Go/No-Go

Chỉ **Go** khi (a) an toàn và chất lượng dữ liệu đạt; (b) người nghiên cứu chứng minh tín hiệu liên hệ với mục tiêu bằng nhãn độc lập; (c) lợi ích vượt baseline có khoảng tin cậy hợp lý; (d) chi phí toàn bộ chu kỳ sử dụng có thể chấp nhận; (e) không làm xấu DO/TAN/nitrite và phúc lợi vật nuôi. Nếu một trong các điều kiện quan trọng không đạt: **No-Go hoặc thiết kế lại**.

Báo cáo này chưa thay thế hồ sơ thiết kế, dự toán và đánh giá môi trường/pháp lý tại cơ sở thực tế.
