# Báo cáo nghiên cứu tiền khả thi GeoSonar

**Ngày lập:** 10/12/2026 · **Loại báo cáo:** Sơ bộ để lựa chọn thí điểm, không phải báo cáo nghiên cứu khả thi đầu tư được phê duyệt.

## I. Sự cần thiết và vấn đề đặt ra

Việc giám sát chất lượng nước bằng IoT giúp đo nhiệt độ, oxy hòa tan (DO), pH, độ dẫn, lưu lượng, nhưng không trực tiếp đo đầy đủ phản ứng hành vi của đàn vật nuôi. Hydrophone thu tín hiệu âm học; kết hợp xử lý tín hiệu số (DSP), AI và các biến môi trường có thể hỗ trợ phát hiện bất thường hành vi, đánh giá nhu cầu ăn đối với những loài có dấu hiệu âm học phù hợp. **Đây là giả thuyết cần kiểm chứng cho từng loài và điều kiện nuôi**.

Với thủy sản Việt Nam, đặt trọng tâm vào cá tra, tôm thẻ, tôm sú và hệ nuôi tuần hoàn/Aquaponics. Không nhầm Aquaponics (kết hợp nuôi thủy sản với trồng cây không đất theo dòng dinh dưỡng) với ao thâm canh, RAS hay Biofloc thông thường.

## II. Mục tiêu và sản phẩm dự kiến

**Mục tiêu 1:** tái lập pipeline XAV-arrays từ dữ liệu WAV đến phát hiện sự kiện và định vị với sai số đo được. **Mục tiêu 2:** xây dựng tối thiểu một bộ ghi âm dưới nước thụ động có hồ sơ hiệu chuẩn. **Mục tiêu 3:** thu dữ liệu đối chứng tại bể/ao nuôi có thông tin môi trường, thời điểm cho ăn, hình ảnh và nhật ký vận hành. **Mục tiêu 4:** so sánh mô hình nền không dùng thủy âm với mô hình kết hợp thủy âm để xác định giá trị thông tin tăng thêm.

Sản phẩm: (a) hồ sơ nguyên lý và BOM; (b) bộ dữ liệu có giấy phép và quản trị truy cập rõ ràng; (c) pipeline phân tích có kiểm định; (d) dashboard thử nghiệm; (e) báo cáo hiệu quả và quyết định dừng/mở rộng.

## III. Cơ sở kế thừa và giới hạn chứng cứ

Bài báo gốc của Mouy và cộng sự gắn với kho này đã trình bày ba mảng audio-video và quy trình định vị tiếng cá tại hiện trường. Kết quả được ghi nhận trong điều kiện khảo sát của bài báo, không chứng minh đo sức khỏe cá tra hay hiệu suất cho ăn của tôm. Công cụ pypam hữu ích để tính chỉ số PAM, không cung cấp mặc định mô hình phát hiện bệnh. Dữ liệu hydrophone DIY thiếu hiệu chuẩn **không phù hợp để công bố SPL tuyệt đối** như một số đo truy xuất chuẩn.

## IV. Các phương án và lựa chọn sơ bộ

| Phương án | Cấu hình | Ưu thế | Hạn chế | Quyết định đề xuất |
|---|---|---|---|---|
| A – tối thiểu | 1 hydrophone thụ động + máy ghi + nhật ký ăn/DO | Rẻ, dễ vận hành, đo thay đổi âm tương đối | Không định vị 3D; khó tách nguồn | Khởi động đầu tiên |
| B – đối chứng đa cảm biến | 2–4 hydrophone đồng bộ + camera + IoT | Kiểm tra vùng âm và giảm nhầm nhiễu | Đồng bộ, phản xạ, chi phí | Thí điểm sau khi A đạt |
| C – mở rộng | Sonar chủ động hoặc telemetry bổ trợ | Theo dõi phân bố/chuyển động trực tiếp | Can thiệp, năng lượng, giấy phép/chi phí | Chỉ nghiên cứu khi có yêu cầu |
| D – không thủy âm | DO/pH/nhiệt độ + camera + nhật ký | Nhóm chuẩn để đo giá trị tăng thêm | Bỏ sót sự kiện âm | Bắt buộc làm nhóm đối chứng |

**Khuyến nghị:** A + D cho thử nghiệm kỹ thuật; B khi có chứng cứ âm học từ chính loài nghiên cứu. Không cam kết C hoặc hệ AI dự báo bệnh trong giai đoạn đầu.

## V. Khoảng trống nghiên cứu (GAP)

| GAP | Hậu quả | Phương pháp kiểm tra |
|---|---|---|
| Tiếng ăn của cá tra chưa có nhãn/chuẩn tại ao mục tiêu | Sai suy luận hành vi | Ghi âm đồng bộ video và nhật ký, gán nhãn mù |
| Thiếu chuẩn hiệu chuẩn hydrophone và gain | SPL/đặc trưng không so sánh được | So đầu dò tham chiếu, ghi độ nhạy và bất định |
| Nhiễu bơm, sục khí, tàu, mưa | Báo động giả | Ghi trạng thái thiết bị, tách tập theo môi trường |
| Phản xạ thành bể, đa đường, đồng bộ lệch | Định vị sai | Đặt nguồn âm kiểm chuẩn tại điểm biết tọa độ |
| Dữ liệu nhỏ, trùng ngày/ao ở train và test | Rò rỉ, độ chính xác ảo | Tách theo ao, ngày, chu kỳ nuôi và cơ sở |
| Thiếu nhóm đối chứng IoT không thủy âm | Không đo được ích lợi tăng thêm | So sánh mô hình với/không có đầu vào âm |
| Không có xác nhận bệnh học | Nhầm bất thường với bệnh | Xét nghiệm chuyên môn và thiết kế tiến cứu |
| Thiếu bằng chứng tiết kiệm thức ăn, bảo trì | Không biết ROI | Theo dõi FCR, chi phí lao động và thời gian ngừng |
| Aquaponics có cân bằng N và vi sinh | Cho ăn theo âm có thể quá tải lọc | Áp giới hạn TAN/nitrite, DO, khả năng lọc và cây |

## VI. Các điều kiện tiên quyết

Phải có người phụ trách trang trại; quy trình an toàn điện dưới nước; cơ chế ngắt khi thiết bị lỗi; dữ liệu nền đủ dài; giấy phép sử dụng thiết kế; quy trình sửa lỗi cảm biến; thủ tục phòng bệnh và phúc lợi vật nuôi. Không dùng mô hình AI làm căn cứ duy nhất để thay đổi thức ăn hoặc chẩn đoán bệnh.

## VII. Đánh giá tiền khả thi

**Kỹ thuật:** có đường kế thừa đáng tin cậy ở cấp ghi âm, phân tích phổ và định vị; sự chuyển sang loài nuôi/ao Việt Nam **chưa được xác minh**. **Vận hành:** mô hình trong nhà/nhà màng dễ ghi nhãn nhưng phản xạ bể lớn; ao ngoài trời phức tạp hơn. **Môi trường:** cần kiểm soát nước thải, nguồn điện và tác động thao tác thí nghiệm. **Kinh tế:** chỉ chấp nhận quyết định mở rộng sau so sánh chi phí theo vụ và chỉ số sản xuất với đối chứng. **Pháp lý:** rà soát quy định áp dụng của địa phương và yêu cầu thu thập dữ liệu trước khi triển khai; báo cáo này không khẳng định một giấy phép cụ thể được miễn.

## VIII. Quyết định sơ bộ

Đề xuất **thực hiện thí điểm giới hạn, có điều kiện** thay vì triển khai diện rộng. Tập trung hai ca: (1) tôm thâm canh phục vụ nghiên cứu hành vi ăn, (2) cá tra trong bể kiểm soát phục vụ xây dựng tập dữ liệu và cảnh báo bất thường. Chỉ mở rộng Aquaponics sau khi có kiểm chứng về tải dinh dưỡng, chất lượng nước và khả năng điều khiển an toàn.

Xem [thiết kế thí điểm và kinh phí](05-thi-diem-kinh-phi.md), [nguồn mở](02-du-an-ma-nguon-mo.md) và [danh mục chứng cứ](06-tai-lieu-tham-khao.md).
