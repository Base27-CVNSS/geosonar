# Phân loại thủy âm học và ba nhánh ứng dụng thủy sản

## 1. Ba tầng thuật ngữ
- Hiện tượng vật lý: sóng âm dưới nước (underwater acoustic wave), dao động cơ học lan truyền trong nước.
- Ngành khoa học: thủy âm học (underwater acoustics / hydroacoustics), nghiên cứu lan truyền, suy hao, phản xạ, khúc xạ, tán xạ và tương tác sinh vật, đáy, mặt nước.
- Công nghệ: thiết bị và phương pháp sử dụng sóng âm theo mục đích. Sonar không phải tên sóng; LRAD là thiết bị phát âm định hướng trong không khí, ngoài phạm vi GeoSonar.

| Tên sóng | Tần số quy ước theo thính giác người |
|---|---|
| Hạ âm | dưới 20 Hz |
| Dải nghe được | 20 Hz đến 20 kHz |
| Siêu âm | trên 20 kHz |

Ranh giới này không mô tả thính giác cá/tôm. Dải khảo sát tôm 15–70 kHz cắt qua ranh giới siêu âm; dải cá 10–2.000 Hz chỉ là ví dụ khảo sát, không phải phổ chung mọi loài.

## 2. Cây phân cấp
```mermaid
flowchart TD
 W["Sóng âm dưới nước: hiện tượng vật lý"] --> S["Thủy âm học: ngành khoa học"]
 S --> A["Quan trắc và đo lường"]
 S --> B["Can thiệp vật lý và sinh học"]
 S --> C["Chẩn đoán hình ảnh"]
 S --> D["Các lĩnh vực khác: truyền thông, hải dương học, địa vật lý"]
 A --> P["PAM / âm sinh học"]
 A --> Q["Sonar chủ động / thụ động"]
 A --> T["Telemetry"]
 B --> U["Siêu âm công suất / xử lý nước"]
 B --> V["Kích thích sinh học / sonoporation"]
 C --> X["Siêu âm chẩn đoán"]
```
Đây là phân loại theo mục đích của chương trình thủy sản, không phải phân loại loại trừ lẫn nhau của toàn ngành.

## 3. Nhánh I — Quan trắc
PAM dùng hydrophone thu âm môi trường, phân tích phổ, sự kiện và hành vi. Sonar chủ động phát xung và thu tiếng vọng để phát hiện, đo khoảng cách hoặc lập ảnh; máy dò cá và sonar quét đáy là ví dụ. Sonar thụ động nghe để phát hiện/định vị mục tiêu. PAM và sonar thụ động có thể giao nhau về kỹ thuật, đặc biệt khi PAM định vị nguồn như XAV; không đồng nhất hai thuật ngữ. Telemetry theo dõi thẻ phát âm; modem âm học truyền dữ liệu. Âm sinh học nghiên cứu phát âm và cảm nhận âm của sinh vật. XAV là nền tảng PAM định vị, không phải máy phát sonar.

## 4. Nhánh II — Can thiệp
Siêu âm công suất có thể gây xâm thực, vi dòng, lực cắt, gia nhiệt và phản ứng hóa học; tác dụng phụ thuộc trường âm, môi trường, khí hòa tan, liều và cấu hình. Xâm thực không có ranh giới cường độ phổ quát. Siêu âm cường độ thấp được nghiên cứu về mechanotransduction, kích thích sinh học và tính thấm màng; không mặc định không xâm thực hoặc tăng miễn dịch. Sonoporation có thể liên quan đến vi bọt và xâm thực, không đồng nghĩa với một chế độ luôn an toàn.

| Hướng | Mục tiêu | Trạng thái chứng cứ trong hồ sơ này |
|---|---|---|
| Xử lý nước | Vi khuẩn, sinh vật dạng nấm, màng sinh học | Cần xác minh nghiên cứu và hiệu quả trong nước thực |
| Kiểm soát tảo | Ức chế một số nhóm tảo | Phụ thuộc loài và thiết bị; không mặc định cần xâm thực |
| Ký sinh trùng | Nghiên cứu loại bỏ rận biển | Bằng sáng chế không chứng minh hiệu quả hoặc an toàn |
| Kích thích sinh học | Tăng trưởng, sinh sản, miễn dịch | Giả thuyết theo loài, cần đối chứng |
| Sonoporation | Hỗ trợ vận chuyển chất qua màng | Hướng nghiên cứu, chưa xác nhận đưa thuốc qua mang cá |

Ưu tiên khảo sát xử lý nước ngoài bể nuôi, đánh giá ảnh hưởng đến vi sinh lọc, chất lượng nước và phúc lợi. Không đưa thông số phát âm hoặc liều điều trị vào hệ điều khiển tự động khi chưa kiểm định chuyên môn. Không suy diễn hiệu quả bất hoạt trong phòng thí nghiệm thành khả năng chữa bệnh trong ao.

## 5. Nhánh III — Chẩn đoán
Siêu âm hình ảnh sử dụng phản xạ âm, thường ở MHz, để quan sát cấu trúc nội tạng; cần đầu dò, ghép âm, người có chuyên môn và xác nhận bệnh học. Các hướng tham khảo gồm bệnh bọt khí ở cá hồi, đánh giá tuyến sinh dục cá tầm, phân loại giới tính và kiểm tra nội tạng. Đây không phải PAM và không phải máy dò đàn cá, dù có chung vật lý phản xạ. Không thay thế xét nghiệm thú y.

## 6. Ma trận ứng dụng và dải tần minh họa
| Phương pháp | Dải ví dụ, không phải thông số thiết kế | Thiết bị |
|---|---|---|
| PAM cá/tôm | 10–2.000 Hz / 15–70 kHz (cần khảo sát từng loài) | Hydrophone, ADC |
| Echosounder | 38–200 kHz thường gặp, có ngoại lệ | Đầu phát-thu, xử lý echo |
| Xử lý nước bằng siêu âm | khoảng 20 kHz đến hàng trăm kHz hoặc cao hơn | Thiết bị xử lý chuyên dụng |
| Kiểm soát tảo | 20–200 kHz là dải tham khảo | Đầu phát chuyên dụng |
| Sonoporation | phụ thuộc mô hình, không có dải tối ưu chung | Hệ siêu âm nghiên cứu |
| Chẩn đoán hình ảnh | MHz | Máy siêu âm chuyên dụng |

## 7. Danh mục chứng cứ cần xác minh
Tài liệu đề xuất của người dùng nêu Ultramins, LG Sonic, AcuLice, Greenfox Marine; bằng sáng chế [US12185701B2](https://patents.google.com/patent/US12185701B2/en), [CN122277049A](https://patents.google.com/patent/CN122277049A/en); nghiên cứu Vibrio kết hợp siêu âm/vi bọt/H₂O₂, RAS, cá trê phi và bệnh bọt khí. Các mục này là đầu mối nghiên cứu **chưa được đối chiếu độc lập trong lần cập nhật**. Không sử dụng số liệu hiệu suất, tuyên bố thương mại, hoặc liều phơi nhiễm làm kết quả GeoSonar. Cần DOI, tác giả, cỡ mẫu, đối chứng, điều kiện đo, an toàn và chi phí trước khi kết luận. Vibrio parahaemolyticus chỉ gây AHPND khi mang yếu tố độc lực phù hợp; không đồng nhất mọi Vibrio với AHPND.

## 8. Quyết định tiền khả thi
Nhánh I là ưu tiên hiện tại vì có mã XAV và dữ liệu mẫu. Nhánh II và III là chương trình nghiên cứu độc lập, chưa có phần cứng hay phần mềm tương ứng trong kho. Với Aquaponics, đặc biệt bảo vệ vi sinh lọc và cân bằng dinh dưỡng; không áp dụng xử lý âm trực tiếp lên vật nuôi khi chưa đánh giá an toàn. AI/IoT là lớp hỗ trợ xuyên suốt, không phải loại sóng.
