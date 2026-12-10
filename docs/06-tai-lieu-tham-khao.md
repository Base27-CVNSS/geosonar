# Tài liệu tham khảo, thuật ngữ và truy xuất chứng cứ

## 1. Nguồn tài liệu có thể đối chiếu trực tiếp

1. Mouy, X., Black, M., Cox, K., Qualley, J., Dosso, S., & Juanes, F. (2023). *Identification of fish sounds in the wild using a set of portable audio-video arrays*. **Methods in Ecology and Evolution**. https://doi.org/10.1111/2041-210X.14095 — [Mã nguồn XAV](https://github.com/xaviermouy/XAV-arrays), [OSF](https://osf.io/q8dz4). **Bằng chứng:** mảng audio-video 3 cấu hình, định vị 3D và đối chiếu video với một số loài ngoài tự nhiên.
2. LifeWatch. (không xác định năm trong metadata truy xuất). *pypam: Python Passive Acoustic Analysis tool for Passive Acoustic Monitoring* [Phần mềm]. https://github.com/lifewatch/pypam. **Bằng chứng:** phần mềm phân tích PAM; không chứng minh khả năng chẩn đoán bệnh.
3. UCNL. (không xác định năm). *DIY lab: Disk hydrophone and preamplifier*. https://diy.unavlab.com/projects/disk_hydrophone/ và https://diy.unavlab.com/projects/preamplifier_for_hydrophone/. **Bằng chứng:** hướng dẫn thực hành phần cứng, không thay thế hiệu chuẩn.
4. Le, N. T., và cộng sự. (2026). *An affordable open-source hydrophone for low-frequency underwater acoustic measurements for educational and small-laboratory applications*. **HardwareX**. https://doi.org/10.1016/j.ohx.2026.e00798. **Thiết kế:** https://doi.org/10.17632/42mksnzmw2.2 (bản v2); phiên bản tài liệu dữ liệu có thể được cập nhật. **Bằng chứng:** mẫu hydrophone thấp tần; không xác nhận thu tốt tín hiệu tôm kHz.
5. Bohnenstiehl, D. (2023). *PerchPicker classifier model v7: A catalog of American silver perch (Bairdiella chrysoura) calls for machine learning* [Bộ dữ liệu]. Dryad. https://doi.org/10.5061/dryad.4qrfj6qf0. Xem [GitHub](https://github.com/drbohnen/PerchPicker). **Bằng chứng:** trường hợp phát hiện tiếng silver perch; không trực tiếp chuyển sang loài khác.
6. National Centers for Environmental Information (NOAA). (n.d.). *Passive acoustic data*. https://www.ncei.noaa.gov/products/passive-acoustic-data. **Bằng chứng:** tham khảo quản trị và đánh giá chất lượng dữ liệu PAM.

## 2. Nguồn cần kiểm tra sâu trước khi dùng làm luận cứ định lượng

Các đường dẫn [FishSound Finder](https://gitlab.com/warplab/fish_call_detection), [marine-acoustic-monitor](https://github.com/kiruthick-699/marine-acoustic-monitor), [HydroModem](https://github.com/waynepiekarski/hydro-modem), [Oizys](https://github.com/maximvoven/Hydrophone-Amplifier-Oizys), các khái niệm Raspi²USBL, blue-pebble, seaEchoTSCalculator và Hydroacoustic Catalog Processing Toolkit được nêu trong đề xuất ban đầu, **chưa được kiểm định chức năng, dữ liệu thí nghiệm và giấy phép trong lần rà soát này**. Không sao chép các thông số như “0,1°”, “1,3 km”, “0,028 W” thành thông số hệ thống GeoSonar mà không đọc công trình gốc và điều kiện đo.

Báo cáo nền do người dùng cung cấp còn nhắc tới NeXOS (Toma và cộng sự, 2018), Aus4Innovation cá tra, Jescovitch và cộng sự (2018), các nghiên cứu cá/tôm châu Á và Aquaponics. Muốn dùng số liệu đó cho đề xuất tài trợ, phải lấy bài báo gốc, xác nhận DOI, bảng số liệu và phương pháp trước khi gắn chú thích APA chính thức. Không mặc nhiên xem các tên nghiên cứu chưa có thư mục đầy đủ là đã xác minh.

## 3. Bảng thuật ngữ Anh – Việt

| Viết tắt | Tiếng Việt |
|---|---|
| Hydrophone | Đầu thu âm dưới nước |
| Hydroacoustics | Thủy âm học |
| PAM | Quan trắc/giám sát âm học thụ động |
| Sonar | Hệ thống đo dò bằng sóng âm chủ động/thụ động tùy cấu hình |
| TDOA | Chênh lệch thời gian tín hiệu đến |
| STFT | Biến đổi Fourier thời gian ngắn |
| FFT | Biến đổi Fourier nhanh |
| SPL | Mức áp suất âm |
| SNR | Tỷ số tín hiệu trên nhiễu |
| ADC | Bộ chuyển đổi tương tự–số |
| DSP | Xử lý tín hiệu số |
| AIoT | Trí tuệ nhân tạo kết hợp Internet vạn vật |
| RAS | Hệ thống nuôi thủy sản tuần hoàn |
| Aquaponics | Hệ nuôi thủy sản kết hợp trồng cây không đất |
| FCR | Hệ số chuyển đổi thức ăn |
| TAN | Tổng nitơ amoniac |
| DO | Oxy hòa tan |
| Edge computing | Điện toán biên |
| Ground truth | Dữ liệu nhãn/xác nhận thực tế |
| Simulated annealing | Thuật toán mô phỏng tôi luyện |
| Linearized inversion | Nghịch đảo tuyến tính hóa |
| Fully nonlinear inversion | Nghịch đảo phi tuyến toàn phần |

## 4. Quy tắc trích dẫn và quản lý bằng chứng

- Mỗi tuyên bố định lượng cần ghi: nghiên cứu, năm, loài, hệ nuôi, cỡ mẫu, kết quả, giới hạn và DOI hoặc URL gốc.
- Phân biệt `đã công bố`, `đã chạy lại`, `đã kiểm định tại Việt Nam`, `giả thuyết` và `dự toán`.
- Không sử dụng ảnh, dữ liệu hoặc tài liệu không rõ quyền cấp phép vào sản phẩm thương mại.
- Giữ nguyên tên tác giả, LICENSE và DOI của nghiên cứu gốc.

## 5. Đầu mối nghiên cứu can thiệp và chẩn đoán
Xem [chuyên đề 07](07-phan-loai-thuy-am.md). Các tuyên bố thương mại, bằng sáng chế và nghiên cứu được người dùng cung cấp chưa được xác minh độc lập.
