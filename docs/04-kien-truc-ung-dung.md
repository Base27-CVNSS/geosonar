# Kiến trúc Hydroacoustic AIoT và ứng dụng nuôi trồng thủy sản

## 1. Kiến trúc tham chiếu sáu lớp

```mermaid
flowchart TD
 A["1. Đầu đo: Hydrophone / DO / pH / nhiệt độ / camera"] --> B["2. Thu nhận: tiền khuếch đại / ADC / đồng bộ / timestamp"]
 B --> C["3. Biên: lọc, STFT, QC, phát hiện tiếng"]
 C --> D["4. Truyền: Ethernet / Wi-Fi / 4G (sự kiện qua MQTT)"]
 D --> E["5. Dữ liệu và AI: WAV, metadata, phân loại, hợp nhất"]
 E --> F["6. Ứng dụng: dashboard, nhật ký, cảnh báo hỗ trợ quyết định"]
 F -. "Phê duyệt con người + điều kiện an toàn" .-> G["Máy cho ăn / điều khiển nước"]
```

### Phân biệt chủ động và thụ động

**PAM:** chỉ nghe; có thể dùng để khảo sát tiếng ăn/sự kiện có âm. **Sonar:** phát tín hiệu rồi thu tiếng vọng để ước lượng phân bố hoặc cấu trúc. **Telemetry:** nhận tín hiệu từ thẻ gắn cá, quan sát cá thể. Ba hệ không thay thế lẫn nhau; phát hiện âm bất thường không phải chẩn đoán tác nhân bệnh.

### Thủy âm so với IoT

IoT định nghĩa lớp kết nối/truyền và quản lý thiết bị; hydrophone là lớp cảm biến. AIoT có thể dùng hydrophone như một đầu đo cùng DO, pH, nhiệt độ. Giá trị của GeoSonar chỉ được chứng minh khi mô hình có thủy âm vượt baseline không thủy âm trên cùng tập thử nghiệm độc lập.

## 2. Xử lý tín hiệu

Âm dưới nước truyền với vận tốc `c` phụ thuộc điều kiện môi trường, sơ bộ khoảng 1.500 m/s. Bước sóng `λ=c/f`. TDOA giữa hai hydrophone là `Δt=(d₁−d₂)/c`. SPL tham chiếu nước `1 µPa` và `20 log10(p_rms/1 µPa)`; nếu không hiệu chuẩn đầu đo, không được ghi kết quả là SPL tuyệt đối.

Pipeline: WAV → kiểm tra clipping / mất mẫu → STFT → tách nhiễu thiết bị → phát hiện xung/sự kiện → trích xuất đặc trưng (năng lượng theo băng, centroid, entropy, khoảng cách xung) → phân loại → hợp nhất dữ liệu môi trường → xác suất/bất định → báo cáo. Sử dụng baseline quy tắc trước khi xét CNN/Transformer.

## 3. Ma trận ứng dụng

| Đối tượng | Phương án đề nghị | Mức ưu tiên | Giả thuyết cần kiểm tra |
|---|---|---|---|
| **Tôm thẻ chân trắng** | PAM + lịch cho ăn + DO + video | Rất cao | Sự kiện click có bổ sung giá trị cho ước lượng ăn tại ao khảo sát? |
| **Tôm sú** | PAM + đối chứng thức ăn | Cao | Có giảm dư thừa thức ăn trong điều kiện vận hành cụ thể? |
| **Cá tra** | PAM đa thời điểm + DO, pH, TAN, nitrite | Cao cho R&D | Có mô hình phát hiện bất thường hành vi vượt baseline? |
| **Tôm càng xanh** | PAM khảo sát xung ăn + video | Trung bình | Dấu hiệu âm học đủ mạnh tại mật độ nuôi thực tế? |
| **Cá rô phi, cá chép** | Khảo sát phổ trước khi phát triển classifier | Thăm dò | Loài/điều kiện nuôi có âm đặc trưng nào hữu ích? |
| **Hàu/nghêu/sò** | Ưu tiên valvometry + chất lượng nước | Thấp cho PAM ăn | Cảm biến đóng mở vỏ có hiệu quả hơn hydrophone? |

## 4. Đặc thù môi trường

- **Bể thâm canh nhà kín/RAS:** dễ ghi nhãn, nhưng đa đường phản xạ, bơm và bọt khí gây nhiễu.
- **Nhà màng/Aquaponics:** thuận lợi cho điều khiển có đối chứng; âm mưa, quạt, đường ống, bơm tuần hoàn phải được log.
- **Biofloc:** nước đục hạn chế camera; sục khí mạnh có thể che khuất tín hiệu ăn.
- **Ao cá tra/tôm thâm canh:** có giá trị quy mô nhưng môi trường âm không đồng nhất, cần nhiều điểm thu và phân tầng ca.
- **Quảng canh/lồng biển:** tốt cho sinh thái/quan trắc dài hạn, khó quy lợi ích cho việc điều khiển thức ăn.

## 5. Aquaponics không chỉ là tối đa hóa ăn

Nếu `F_demand` là nhu cầu ăn ước lượng, lệnh cho ăn phải bị chặn bởi tải nước và lọc sinh học:
```
F_command = min(F_demand, F_water_safety, F_biofilter_capacity, F_operator_limit)
```
Đây là biểu thức quản trị rủi ro, các giới hạn phải được đo và hiệu chuẩn theo hệ nuôi. Theo dõi DO, pH, TAN, nitrite, lưu lượng và trạng thái điện/bơm; khi mất cảm biến hoặc vượt ngưỡng phải dừng điều khiển tự động, chuyển sang quy trình vận hành an toàn. Aquaponics tách vòng có thể phù hợp khi nhu cầu pH/dinh dưỡng cho cá, vi sinh và cây khác nhau; cần thử nghiệm cân bằng nitơ dài hạn.

## 6. Dung lượng dữ liệu mẫu

PCM 4 kênh × 96.000 mẫu/giây × 24 bit = 9.216.000 bit/giây (9,216 Mbps) = 99,5328 GB/ngày theo đơn vị thập phân; 30 ngày ≈ 2,986 TB chưa có overhead. LoRaWAN chỉ phù hợp truyền chỉ số/sự kiện nhỏ, không phù hợp âm thanh thô liên tục; dùng lưu biên và chính sách giữ lại clip theo sự kiện.

## 7. Cấp cảnh báo

1. Báo chất lượng dữ liệu thấp (không dùng để suy diễn).
2. Biến động âm học ngoài mức nền (cần kiểm tra vận hành).
3. Nghi vấn thay đổi hành vi ăn (đối chiếu video/nhật ký).
4. Rủi ro môi trường (hợp nhất DO, pH, nitrite...).
5. Nghi ngờ nguy cơ bệnh (chỉ là hỗ trợ; cần xét nghiệm để chẩn đoán).

**Không tuyên bố mô hình phát hiện chính xác mầm bệnh từ âm thanh khi chưa có thử nghiệm độc lập.**

## 8. Phạm vi ba nhánh
Kiến trúc trên chỉ áp dụng cho quan trắc. Can thiệp và chẩn đoán cần thiết kế và kiểm định riêng. Xem [phân loại](07-phan-loai-thuy-am.md).
