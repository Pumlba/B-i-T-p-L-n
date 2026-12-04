# HỆ THỐNG CẢNH BÁO CHÁY VÀ RÒ RỈ KHÍ GAS SỬ DỤNG ESP32

## 1. Giới thiệu
Dự án xây dựng và mô phỏng hệ thống cảnh báo cháy và rò rỉ khí gas sử dụng vi điều khiển ESP32 trên nền tảng Wokwi.

Hệ thống sử dụng cảm biến MQ-2 để phát hiện khí gas và cảm biến NTC để theo dõi nhiệt độ. Khi phát hiện khí gas hoặc nhiệt độ vượt ngưỡng, hệ thống sẽ đưa ra cảnh báo bằng đèn LED, còi buzzer và hiển thị thông tin trên màn hình OLED.

## 2. Chức năng chính
- Phát hiện khí gas thông qua cảm biến MQ-2.
- Giám sát nhiệt độ thông qua cảm biến NTC.
- Phát hiện các trạng thái bất thường: GAS WARNING, HIGH TEMP và CRITICAL.
- Hiển thị thông tin cảm biến và trạng thái hệ thống trên OLED.
- Cảnh báo bằng LED đỏ và còi buzzer.
- Chuyển đổi giữa hai chế độ AUTO và SILENT bằng nút nhấn.
- Gửi dữ liệu giám sát qua Serial Monitor.

## 3. Phần cứng sử dụng
- ESP32 DevKit
- Cảm biến khí gas MQ-2
- Cảm biến nhiệt độ NTC
- Màn hình OLED SSD1306 128x64 giao tiếp I2C
- Còi buzzer
- LED đỏ và LED xanh
- Nút nhấn
- Nền tảng mô phỏng Wokwi

## 4. Kết nối GPIO

| Thiết bị | Chân ESP32 |
|---|---|
| MQ-2 AOUT | GPIO 34 |
| MQ-2 DOUT | GPIO 19 |
| NTC OUT | GPIO 35 |
| Nút nhấn | GPIO 18 |
| LED đỏ | GPIO 26 |
| LED xanh | GPIO 27 |
| Buzzer | GPIO 25 |
| OLED SDA | GPIO 21 |
| OLED SCL | GPIO 22 |

## 5. Nguyên lý hoạt động
Hệ thống đọc dữ liệu từ cảm biến MQ-2 và NTC, sau đó phân tích để xác định trạng thái môi trường:

- SAFE: Môi trường bình thường.
- GAS WARNING: Phát hiện khí gas vượt ngưỡng.
- HIGH TEMP: Nhiệt độ vượt ngưỡng cảnh báo.
- CRITICAL: Đồng thời phát hiện khí gas và nhiệt độ cao.

Ở chế độ AUTO, còi buzzer hoạt động khi có cảnh báo. Ở chế độ SILENT, còi được tắt nhưng đèn LED và thông tin trên OLED vẫn hoạt động.

## 6. Giao tiếp
- UART: Sử dụng Serial Monitor với tốc độ 115200 baud để theo dõi dữ liệu.
- I2C: Sử dụng để giao tiếp giữa ESP32 và màn hình OLED SSD1306.

## 7. Công cụ và thư viện
- Wokwi Simulator
- Arduino IDE / Arduino Framework
- Adafruit GFX Library
- Adafruit SSD1306

## 8. Cách chạy dự án
1. Mở dự án trên Wokwi.
2. Kiểm tra kết nối các linh kiện theo sơ đồ.
3. Chạy mô phỏng.
4. Mở Serial Monitor để theo dõi dữ liệu.
5. Thay đổi giá trị cảm biến để kiểm tra các trạng thái cảnh báo.
6. Nhấn nút để chuyển đổi giữa AUTO và SILENT.

## 9. Giới hạn
Đây là mô hình mô phỏng phục vụ học tập. Cảm biến NTC được sử dụng để mô phỏng việc giám sát nhiệt độ, không phải cảm biến phát hiện ngọn lửa trực tiếp. Các ngưỡng cảnh báo cần được hiệu chỉnh khi triển khai trên phần cứng thực tế.

## 10. Tác giả
- Sinh viên thực hiện: [Điền họ tên]
- Môn học: Hệ thống nhúng
- Đề tài: Thiết kế và mô phỏng hệ thống cảnh báo cháy và rò rỉ khí gas sử dụng ESP32
