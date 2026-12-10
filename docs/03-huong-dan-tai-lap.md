# Quy trình DIY và tái lập GeoSonar

## 1. Bảo vệ dữ liệu gốc

Không ghi đè WAV mẫu, notebook và biểu mẫu của XAV. Tạo bản sao dữ liệu vào thư mục làm việc bên ngoài repository; ghi mã băm SHA-256, thời gian UTC, thông tin thiết bị, tần số lấy mẫu, số kênh, độ nhạy, gain, tọa độ/hình học đầu dò và điều kiện nước. Không chỉnh tên khóa `AUDIO`, `SPECTROGRAM`, `TDOA`, `ENVIRONMENT` trong YAML vì mã Python sử dụng trực tiếp.

## 2. Cấu trúc quan trọng

- `localization/large-array/data/`: 6 tệp WAV ngắn, cấu hình và nhật ký mảng lớn.
- `localization/mobile-array/data/`: ví dụ WAV của mảng di động.
- `localization/Localization_linearized_inversion.ipynb`: quy trình nghịch đảo tuyến tính hóa.
- `localization/Localization_non-linear_inversion.ipynb`: quy trình giải phi tuyến.
- `localization/Optimization_of_hydrophone_placement.ipynb`: simulated annealing.
- `localization/detection.py`: tính spectrogram, lọc nhiễu median, detector và metadata dựa trên ecosound.
- `localization/batch_processing.py`: chạy theo lô; **đang có đường dẫn Windows cố định của tác giả**, cần chỉnh trước khi chạy.
- `logsheets/` và `MEE3_14095_Supporting_Information.pdf`: phiếu khảo sát và hướng dẫn lắp ghép gốc.

## 3. Chuẩn bị Python

```bash
git clone https://github.com/Base27-CVNSS/geosonar.git
cd geosonar
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
# Linux/macOS: source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install jupyterlab numpy scipy pandas matplotlib pyyaml soundfile xarray
python -m jupyter lab
```

**Lưu ý:** lệnh trên chỉ tạo môi trường **cơ bản**, không khẳng định chạy toàn bộ notebook gốc. `ecosound` là một phụ thuộc cần cài từ nguồn đáng tin cậy và kiểm tra phiên bản tương thích; notebook có thể còn yêu cầu thư viện/phiên bản khác. Không tự động chạy một dòng `pip install` không kiểm soát từ nguồn chưa kiểm toán. Ghi lại `pip freeze` sau khi môi trường đã chạy thành công.

## 4. Trình tự xử lý khoa học

1. Kiểm tra WAV: dạng PCM, số kênh, sample rate, clipping, thời gian ghi và bản ghi tương ứng.
2. Đọc `deployment_info.csv` và `hydrophones_config_*.csv`; kiểm tra tọa độ theo mét, cùng hệ quy chiếu.
3. Thử phổ STFT và quan sát tần số nhiễu nền.
4. Chạy phát hiện tiếng cá theo YAML mẫu; so với đánh dấu thủ công.
5. Với sự kiện tồn tại ở nhiều kênh, ước lượng TDOA và chất lượng tương quan.
6. Giải vị trí bằng nghịch đảo hoặc grid search; báo cáo bất định và các nghiệm không hợp lý.
7. Tối ưu hình học đầu dò rồi thử lại trên điểm nguồn âm đã biết.
8. Tách tập train/test theo đợt, trang trại và bể/ao; **không tách ngẫu nhiên các cửa sổ gần nhau**.
9. Báo cáo sensitivity/recall, precision, F1, false alarms per hour, sai số định vị trung vị và P90, chi phí và độ trễ.

## 5. Giải thích các tham số cấu hình gốc

Trong ví dụ `localization/large-array/detection_config_large_array.yaml`, bộ phát hiện dùng `fmax_hz: 1000`, `frame_sec: 0.0625`, `step_sec: 0.01`, thuật toán `BlobDetector`, threshold 20. **Đây là tham số phát hiện cho mẫu của tác giả, không phải bộ lọc phổ quát cho âm thanh tôm**.

Trong `localization_config_large_array.yaml`, `sound_speed_mps: 1484`, `ref_channel: 3`, `min_corr_val: 0.8`; dùng kiểm tra trên dữ liệu mẫu, không bê nguyên sang ao có nhiệt độ/độ mặn khác. Nếu lấy mẫu 96 kS/s thì dải Nyquist lý thuyết đến 48 kHz, cần lọc chống aliasing và đầu dò phù hợp.

## 6. Kịch bản DIY ngoài thực tế

**Mức 1 – thụ động một kênh:** hydrophone → tiền khuếch đại trở kháng cao → bộ lọc chống aliasing → ADC/recorder → WAV + nhật ký. Kiểm tra chống nước và cách ly nguồn trước khi ngâm.

**Mức 2 – hai đến bốn kênh:** đồng hồ chung/đồng bộ được kiểm chứng; đo vị trí đầu dò; phát thử nguồn chuẩn tại vài tọa độ, không đưa sai số định vị trong biển của XAV vào bể nông.

**Mức 3 – phân tích trang trại:** bổ sung DO, nhiệt độ, pH, thời gian cho ăn, trạng thái bơm và sục khí, video cùng giờ; gán nhãn độc lập; so với hệ thống không có thủy âm.

## 7. Tiêu chí nghiệm thu sơ bộ

- File mẫu đọc được, trích xuất đặc trưng và xuất kết quả nhất quán giữa hai lượt chạy.
- Không mất dữ liệu âm quan trọng mà không báo lỗi.
- Sự kiện được đối chiếu thủ công; công bố cả âm giả, âm bỏ sót và khoảng tin cậy.
- Sai số định vị được đo bằng nguồn âm kiểm chuẩn tại điểm biết tọa độ.
- Tính toán không coi độ chính xác gán nhãn của một loài là độ chính xác cho loài khác.
- Có nhật ký môi trường và bản sao dữ liệu an toàn.

**Cảnh báo:** Thiết kế tín hiệu 5 Hz, 1 kHz và 20 kHz là ba yêu cầu khác nhau về đầu dò, front-end, tín hiệu tham chiếu và bộ lấy mẫu. Không xem một thiết kế hydrophone là “đa năng” trước thử nghiệm đáp tuyến.
