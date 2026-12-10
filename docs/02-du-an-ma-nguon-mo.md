# Dự án nguồn mở và mức độ phù hợp để tái lập

**Quy ước:** “Đã kiểm chứng tài liệu” nghĩa là liên kết mã/bài báo được xác nhận, không đồng nghĩa đã chạy thử hoặc tái lập thành công trên hệ thống GeoSonar. Không được đánh đồng một bản demo cộng đồng với thiết bị đo đạt chuẩn. Quyền sử dụng phải kiểm tra từ giấy phép của từng dự án.

| Dự án | Vai trò thực tế | Mức ưu tiên | Cần xác minh thêm |
|---|---|---|---|
| [XAV-arrays](https://github.com/xaviermouy/XAV-arrays) | Bộ mảng hydrophone–video, dữ liệu WAV, notebooks định vị 3D và tối ưu bố trí | **Rất cao** | Thích nghi geometry/âm học bể/ao nước ngọt |
| [pypam](https://github.com/lifewatch/pypam) | Python xử lý dữ liệu ghi âm PAM, tính đặc trưng/chuỗi thời gian | **Cao** | Phiên bản phụ thuộc, khả năng xử lý dữ liệu từng ca |
| [PerchPicker](https://github.com/drbohnen/PerchPicker) | Ví dụ nhận diện tiếng cá silver perch Mỹ (*Bairdiella chrysoura*) | Trung bình | Không suy rộng classifier cho cá tra, tôm |
| [FishSound Finder – fish_call_detection](https://gitlab.com/warplab/fish_call_detection) | Ví dụ định hướng CNN phát hiện tiếng cá | Trung bình | Trạng thái repository, license, dữ liệu huấn luyện |
| [UCNL DIY Lab](https://github.com/ucnl/diy.github.io) | Hướng dẫn đĩa áp điện và mạch tiền khuếch đại | **Cao cho DIY** | Tần số, độ nhạy, độ bền và hiệu chuẩn |
| [LUH – hồ sơ thiết kế](https://doi.org/10.17632/42mksnzmw2.2) | Thiết kế hydrophone chi phí thấp, công bố 2026 | **Cao cho chế tạo mẫu** | Độ nhạy, đặc tính thấp tần, không suy rộng băng tần |
| [HydroModem](https://github.com/waynepiekarski/hydro-modem) | Truyền thông/kích hoạt âm học FSK điện năng thấp | Thấp cho PAM, cao cho truyền thông | Không phải bộ nhận diện tiếng ăn; môi trường truyền |
| [Hydrophone-Amplifier-Oizys](https://github.com/maximvoven/Hydrophone-Amplifier-Oizys) | Mạch tiền khuếch đại thủy âm | Trung bình | Thiết kế cho băng 10–60 kHz; không mặc nhiên phù hợp thấp tần |
| [marine-acoustic-monitor](https://github.com/kiruthick-699/marine-acoustic-monitor) | Ý tưởng tích hợp hydrophone, chất lượng nước và edge computing | Tham khảo | Chưa kiểm tra trạng thái vận hành và kết quả thực địa |
| [Raspi²USBL](https://github.com/search?q=Raspi2USBL&type=repositories) | Tham khảo kiến trúc định vị dưới nước nhiều kênh | Tham khảo | Đường dẫn mã nguồn chính xác, thông số và điều kiện thử |
| Hydroacoustic Catalog Processing Toolkit | Trích xuất sự kiện, thời điểm đến và hướng nguồn | Tham khảo | Chưa xác định được repository chuẩn từ thông tin đầu vào |
| blue-pebble | Mô phỏng sonar thụ động và truyền âm | Tham khảo | Cần xác minh license/API và mối liên hệ Stone Soup |
| seaEchoTSCalculator | Mô hình tán xạ/target strength | Tham khảo | Không trực tiếp giải bài toán PAM tiếng ăn |

## 1. Vì sao XAV là dự án lõi

Kho gốc có mã Python `localization/localization.py`, `detection.py`, notebook nghịch đảo tuyến tính/phi tuyến, `simulated_annealing.py` và bản ghi âm thật; đồng thời hướng dẫn chế tạo mảng large/mini/mobile. Theo công bố, các mảng được thử nghiệm ngoài khơi British Columbia để xác định tiếng từ quillback rockfish, copper rockfish và lingcod; **không phải dữ liệu cá tra, cá mú hoặc tôm**. Sai lệch sẽ tăng nếu chuyển thiết kế từ trường biển có hình học riêng sang bể nông phản xạ mạnh.

## 2. Vai trò chính xác của phần cứng tự chế

Hydrophone gồm phần tử biến đổi áp suất âm thành điện áp (thường áp điện), chống nước và bộ tiền khuếch đại trở kháng phù hợp. Chất lượng không chỉ đo bằng “nghe được tiếng”: cần kiểm tra độ nhạy, nhiễu tự thân, băng thông, tuyến tính, độ kín, chống ăn mòn, an toàn điện và độ ổn định dài hạn. Hydrophone DIY tốt để bắt đầu khảo sát **âm tương đối**, nhưng đo SPL tuyệt đối, đo mức nguồn và so sánh liên ao đòi hỏi hiệu chuẩn truy xuất.

Bộ LUH năm 2026 đặt trọng tâm **tín hiệu thấp tần**; không được dựa trên kết quả ở 5 Hz để khẳng định khả năng đo tốt tiếng click tôm ở kHz. Thông tin chi phí dưới 90 USD là trong điều kiện công bố, không phải báo giá mua linh kiện tại Việt Nam.

## 3. Lộ trình kết hợp không nhầm vai trò

**Đo:** UCNL / LUH / hydrophone thương mại có hiệu chuẩn → **Thu:** ADC, lưu WAV và metadata → **Phân tích:** pypam, DSP, phát hiện sự kiện → **Định vị:** XAV khi có mảng đồng bộ và hình học chuẩn → **Nhận diện:** mô hình ML/CNN được huấn luyện bằng dữ liệu loài đích → **Ứng dụng:** dashboard, đối chứng IoT, báo cáo hiệu quả.

Không đưa HydroModem, Raspi²USBL hoặc sonar chủ động vào MVP chỉ vì chúng “liên quan thủy âm”: chúng giải quyết các bài toán khác nhau.

## 4. Cách đánh giá độ chín

Mỗi giải pháp qua 5 cửa: (i) URL/mã/giấy phép có thật; (ii) tài liệu cho phép lắp và chạy; (iii) kết quả được tái lập với dữ liệu mẫu; (iv) hiệu năng được kiểm tra độc lập trong điều kiện nuôi mục tiêu; (v) chứng minh hiệu quả kinh tế theo vụ. Những hạng mục chưa đạt cần ghi **chưa kiểm định** thay vì “đã ứng dụng thành công”.
