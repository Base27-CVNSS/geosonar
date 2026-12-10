# GeoSonar — Nền tảng nghiên cứu thủy âm thông minh cho thủy sản (bản tiếng Việt)

> **Trạng thái:** Nghiên cứu tiền khả thi / mã nguồn tham khảo, **chưa phải** thiết bị y tế thú y, hệ thống phát hiện dịch bệnh đã kiểm định hay giải pháp thương mại sẵn sàng sử dụng.

GeoSonar phát triển trên cơ sở bộ mã **eXperimental Audio–Video (XAV) arrays** của Xavier Mouy và cộng sự, được công bố trong *Methods in Ecology and Evolution*. Kho hiện giữ **nguyên mã nguồn, dữ liệu mẫu, notebook và tài liệu gốc** để bảo toàn tính tái lập; bổ sung hướng dẫn và định hướng nghiên cứu tiếng Việt.

**Nguồn gốc:** [XAV-arrays](https://github.com/xaviermouy/XAV-arrays) · [Bài báo gốc DOI 10.1111/2041-210X.14095](https://doi.org/10.1111/2041-210X.14095) · [Dữ liệu OSF](https://osf.io/q8dz4) · [Giấy phép BSD-3-Clause](LICENSE).

## Phân loại nền tảng

Sóng âm dưới nước là hiện tượng vật lý; thủy âm học là ngành khoa học; sonar và PAM là phương pháp/hệ thống. Ba nhánh nghiên cứu thủy sản: **quan trắc, can thiệp, chẩn đoán**. XAV chỉ triển khai nhánh quan trắc. [Chuyên đề phân loại và giới hạn chứng cứ](docs/07-phan-loai-thuy-am.md).

## 1. GeoSonar làm được gì và chưa làm được gì?

- **Có sẵn trong mã gốc:** ba cấu hình mảng ghi âm–hình ảnh (mảng lớn, mảng nhỏ, mảng di động); phát hiện sự kiện trên phổ âm; định vị nguồn âm 3D theo chênh lệch thời gian đến (TDOA); nghịch đảo tuyến tính hóa hoặc phi tuyến; tối ưu hình học lắp đặt hydrophone bằng simulated annealing; dữ liệu WAV và tệp cấu hình ví dụ.
- **Được bài báo gốc kiểm chứng:** liên kết một số tiếng cá ghi ngoài tự nhiên với vị trí cá xuất hiện trong video; không nên suy rộng trực tiếp sang cá tra, tôm, bể RAS hoặc dự báo bệnh.
- **Chưa có sẵn trong kho:** giao diện điều hành trang trại, tích hợp DO/pH/TAN, mô hình nhận diện tiếng ăn tôm hoặc cá tra đã hiệu chuẩn, API IoT sản xuất, cảm biến phần cứng mới, bộ cài một chạm, hay hệ thống cảnh báo bệnh được xác thực.

## 2. Đọc bộ tài liệu nghiên cứu tiền khả thi

1. [Báo cáo tiền khả thi — mục tiêu, phương án và phân tích GAP](docs/01-bao-cao-tien-kha-thi.md).
2. [Danh mục dự án nguồn mở và bằng chứng](docs/02-du-an-ma-nguon-mo.md).
3. [Hướng dẫn DIY, thuật toán và tái lập XAV](docs/03-huong-dan-tai-lap.md).
4. [Kiến trúc AIoT, ứng dụng cá tra, tôm, Aquaponics](docs/04-kien-truc-ung-dung.md).
5. [Thí điểm, ngân sách, chỉ tiêu nghiệm thu và rủi ro](docs/05-thi-diem-kinh-phi.md).
6. [Tài liệu tham khảo, thuật ngữ và mức độ xác minh](docs/06-tai-lieu-tham-khao.md).
7. [Trang nghiên cứu tiếng Việt](index.html) — sử dụng được qua GitHub Pages sau khi kích hoạt xuất bản từ nhánh `main`, thư mục gốc.

## 3. Khởi đầu với dữ liệu thật

| Thành phần | Công dụng | Đường dẫn |
| --- | --- | --- |
| Notebook nghịch đảo tuyến tính | Ước lượng vị trí nguồn bằng mô hình tuyến tính hóa | [Mở](localization/Localization_linearized_inversion.ipynb) |
| Notebook nghịch đảo phi tuyến | Tối ưu vị trí nguồn không tuyến tính | [Mở](localization/Localization_non-linear_inversion.ipynb) |
| Notebook tối ưu đầu dò | Tối ưu bố trí hydrophone bằng simulated annealing | [Mở](localization/Optimization_of_hydrophone_placement.ipynb) |
| Dữ liệu mảng lớn | WAV đa kênh, cấu hình ghi âm–định vị | [Mở](localization/large-array/) |
| Dữ liệu mảng di động | WAV và cấu hình một cấu hình di động | [Mở](localization/mobile-array/) |
| Nhật ký và checklist | Biểu mẫu hoạt động ngoài thực địa | [Mở](logsheets/) |
| Hướng dẫn chế tạo gốc | Bản bổ sung khoa học, tiếng Anh | [Mở](MEE3_14095_Supporting_Information.pdf) |

**Cảnh báo tái lập:** `localization/batch_processing.py` của tác giả chứa đường dẫn tuyệt đối `C:\Users\xavier.mouy\...`. Cần sửa đường dẫn dữ liệu đầu vào/đầu ra khi chạy trên máy khác. Các notebook phụ thuộc môi trường Python và thư viện ngoài, ví dụ `ecosound`; chưa có tệp khóa phiên bản hoặc CI xác nhận một môi trường tái lập độc lập. Xem [hướng dẫn kiểm định](docs/03-huong-dan-tai-lap.md).

## 4. Ưu tiên nghiên cứu thủy sản Việt Nam

| Đối tượng/hệ nuôi | Mục tiêu thí điểm khả thi | Lưu ý |
| --- | --- | --- |
| Tôm thẻ / tôm sú thâm canh | Nhận diện hoạt động ăn, hỗ trợ quyết định cho ăn | Phải phân biệt tiếng ăn với sục khí, máy cho ăn, loại thức ăn |
| Cá tra ao thâm canh | Chỉ số bất thường hoạt động và hành vi theo thời gian | Không đồng nhất âm bất thường với bệnh cụ thể |
| Cá nước ngọt trong RAS/Aquaponics | Theo dõi hành vi bổ sung thông tin DO, pH, nhiệt độ và tải lọc | Nhiễu bơm và phản xạ thành bể cần hiệu chuẩn |
| Hệ quảng canh, sông, biển | Âm học sinh thái và định vị một số nguồn âm | Giá thành/công tác triển khai lớn, khó đối chứng |

## 5. Nguyên lý, quy chuẩn phân tích

- **PAM / giám sát âm học thụ động**: thu âm, không phát xung; khác với **sonar chủ động** (phát–thu) và **acoustic telemetry** (gắn thẻ phát).
- **TDOA**: khi biết hình học đầu dò và vận tốc âm trong nước, dùng chênh lệch thời gian đến để giải vị trí 3D. Ở bể nhỏ, phản xạ nhiều đường tạo sai lệch lớn.
- **Tốc độ âm**: thường lấy khoảng 1.500 m/s cho tính sơ bộ; phải đo/hiệu chỉnh theo điều kiện nước thực tế.
- **Không ngầm suy diễn khả năng dự báo dịch bệnh** từ phép định vị hoặc phát hiện tiếng cá.

## 6. Bản quyền và mức độ Việt hóa

Giữ [LICENSE](LICENSE), tác giả và mọi notebook/mã gốc bằng tiếng Anh để tránh phá vỡ API, tên biến, khóa YAML, biểu thức toán học hoặc tính khả kiểm chứng. **Phần tài liệu chính, báo cáo tiền khả thi và giao diện trang được viết bằng tiếng Việt**; chưa thể coi là dịch 100% mọi chú thích trong dữ liệu nhị phân, notebook hay ấn phẩm khoa học gốc. Không sử dụng danh tính tác giả gốc để ngụ ý họ bảo trợ GeoSonar.

**Định hướng:** Thiết kế bộ thí điểm có nhóm đối chứng, bằng chứng định lượng, kiểm định độc lập và điều kiện dừng; chỉ chuyển sang thương mại sau khi đạt tiêu chí kỹ thuật và kinh tế được xác lập trước.

## Chuyên đề 08 — Hàu bản địa Thạnh Hải

[Đề cương nghiên cứu tiền khả thi thủy âm, IoUT, valvometry và GIS](docs/08-hau-ban-dia-thanh-hai.md). Ưu tiên định danh loài bản địa và kiểm chứng thực địa; chưa triển khai phần cứng.
