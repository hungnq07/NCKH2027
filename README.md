# 🐕 Thiết kế và Tối ưu chi phí Robot chó phục vụ Học tập, Nghiên cứu cho Sinh viên

> Đề tài Nghiên cứu khoa học sinh viên (NCKH 2027) — Kỹ thuật Robot K66

![Platform](https://img.shields.io/badge/Platform-ESP32--S3%20%7C%20STM32F103%20(Blue%20Pill)-orange)
![Servo](https://img.shields.io/badge/Servo-12-blue)
![Sensor](https://img.shields.io/badge/Sensor-IMU-green)
![Status](https://img.shields.io/badge/Status-In%20Development-yellow)

---

## 1. Giới thiệu Đề tài & Thành viên

Robot chó là robot đi bằng bốn chân giống một chú chó. Đề tài tự thiết kế, chế tạo và lập trình một **robot chó cỡ nhỏ** có khả năng **đứng, đi, quay và giữ thăng bằng**, điều khiển từ xa qua Wi-Fi/Bluetooth.

- 🎯 **Mục tiêu:** làm hoàn chỉnh một con robot chạy ổn định, tự giữ thăng bằng, chi phí thấp để sinh viên có thể làm theo; có thể tích hợp thêm một số chức năng AI.
- 🎓 **Ứng dụng:** học tập về robot, làm nền tảng nghiên cứu thị giác máy tính, AI và các ứng dụng cứu hộ.
- 👨‍🏫 **Giảng viên hướng dẫn:** _(chưa có)_

### Thành viên nhóm

| STT | Họ và tên | Mã sinh viên | Lớp | Nhiệm vụ |
|:---:|---|:---:|---|---|
| 1 | Nguyễn Quốc Hưng | 253331471 | Kỹ thuật Robot K66 | _(điền sau)_ |
| 2 | Trần Đức Nghiêm | 253321480 | Kỹ thuật Robot K66 | _(điền sau)_ |
| 3 | Đàm Viết Tân | 253311488 | Kỹ thuật Robot K66 | _(điền sau)_ |
| 4 | Nguyễn Phúc Minh | 253331478 | Kỹ thuật Robot K66 | _(điền sau)_ |
| 5 | Đào Mạnh Thành | 253331492 | Kỹ thuật Robot K66 |STM32F103 (Blue Pill) |

---

## 2. Tổng quan Dự án

### 🇻🇳 Các dự án trong nước

- Nhóm học sinh làm robot bốn chân cứu hộ và đạt giải khoa học kỹ thuật cấp thành phố.
- Một số trường đại học cho sinh viên lập trình chó robot.
- Chó robot do Việt Nam tự chế tạo được giới thiệu công khai.

**Điểm mạnh:** có ý nghĩa thực tế, dễ học.
**Điểm yếu:** phần lớn là mô hình nhỏ, ít tài liệu kỹ thuật công khai, một số dựa vào thiết bị có sẵn nên khó tùy chỉnh.

### 🌍 Các dự án ngoài nước

- **Boston Dynamics, Unitree, Xiaomi:** chó robot bán thương mại, chạy rất ổn định.
- **KAIST (Hàn Quốc):** robot dùng AI tự đổi giữa đi, chạy và nhảy.
- **Stanford Pupper:** mẫu mã nguồn mở dành cho nghiên cứu và học tập.

**Điểm mạnh:** ổn định, nhiều tính năng, tài liệu tốt.
**Điểm yếu:** robot thương mại giá cao; robot dùng AI cần máy mạnh và huấn luyện phức tạp; mẫu mã nguồn mở thì sức mạnh hạn chế.

### 🕳️ Khoảng trống nghiên cứu

Robot xịn thì **đắt**, robot sinh viên thì **đơn giản**. Đề tài hướng tới một mẫu **giá rẻ, tự làm được và dễ nâng cấp AI** về sau.

---

## 3. Thiết kế Hệ thống

### 3.1. Phân khối Kiến trúc & Công nghệ

| Khối hệ thống | Phần cứng / Công nghệ | Vai trò & Chức năng |
|---|---|---|
| **Điều phối & Giao tiếp** | ESP32-S3 | Nhận lệnh từ người dùng qua Wi-Fi/Bluetooth, gửi lệnh xuống khối điều khiển; về sau mở rộng camera/AI. |
| **Điều khiển thời gian thực** | Blue Pill (STM32F103) | Đọc IMU, chạy thuật toán dáng đi và cân bằng, phát tín hiệu điều khiển 12 servo. |
| **Cảm biến** | IMU | Đo độ nghiêng của thân robot. |
| **Truyền động** | 12 servo | Mỗi chân 3 servo (hông, đùi, gối). |
| **Nguồn** | Pin + mạch hạ áp | Cấp nguồn ổn định cho vi điều khiển và servo. |
| **Cơ khí** | Khung in 3D | Khung và chân nhẹ, bền, dễ chế tạo. |

### 3.2. Luồng dữ liệu

```mermaid
flowchart LR
    U["📱 Người dùng<br/>Wi-Fi / Bluetooth"] --> E["ESP32-S3<br/>Giao tiếp, điều phối"]
    E -- "UART" --> B["Blue Pill<br/>Điều khiển thời gian thực"]
    I["IMU<br/>Cảm biến nghiêng"] --> B
    B -- "PWM" --> S["12 servo"]
    S --> L["🐕 4 chân"]
```

1. Người dùng gửi lệnh qua Wi-Fi/Bluetooth tới **ESP32-S3**.
2. ESP32-S3 xử lý lệnh và chuyển xuống **Blue Pill**.
3. **IMU** đo độ nghiêng thân robot, gửi về vi điều khiển.
4. Blue Pill tính toán bước chân và bù thăng bằng, rồi điều khiển **12 servo**.
5. Servo làm chân chuyển động.

### 3.3. Thuật toán

- **Động học ngược:** tính góc quay của từng khớp từ vị trí bàn chân muốn đặt.
- **Dáng đi (gait):** lập trình thứ tự nhấc và đặt bốn chân để robot bước đi.
- **Cân bằng:** đọc và lọc dữ liệu IMU, dùng bộ điều khiển **PID** chỉnh chân theo độ nghiêng để robot không ngã.

### 3.4. Cơ khí

- Khung và chân **in 3D**, kích thước khoảng **25–30 cm**.
- Bốn chân, mỗi chân **3 khớp** (hông, đùi, gối) nên cần **12 servo**.
- Bàn chân bọc cao su chống trượt.
- Đặt pin gần giữa thân để cân bằng trọng tâm.

### 3.5. Hướng phát triển

Hoàn thiện một con robot chạy ổn định trước, sau đó tích hợp thêm:

- 📷 **Camera + AI** nhận diện người, vật cản để robot tự đi theo người hoặc né vật cản.
- 🧬 **Học tăng cường:** cho AI học cách đi trong mô phỏng rồi đưa vào robot thật để đi vững trên địa hình khó.
- 🗺️ **LiDAR** để tự tạo bản đồ và tự tìm đường.
- 🎙️ Điều khiển bằng **giọng nói** và **ứng dụng điện thoại**.
- 🚒 Về lâu dài: camera nhiệt, cảm biến khí phục vụ cứu hộ.

---

## 4. Cấu trúc Thư mục Repository

```
NCKH2027/
├── docs/          # Tài liệu đề tài, báo cáo, sơ đồ kiến trúc
├── firmware/      # Mã nguồn nhúng (ESP32-S3, Blue Pill)
├── mechanical/    # Bản vẽ và file thiết kế 3D (khung, chân)
├── hardware/      # Sơ đồ nguyên lý, mạch điện
└── README.md
```

---

## 5. Quy trình Làm việc & Phân nhánh Git

Nhánh `main` được bảo vệ: mọi thay đổi phải qua **Pull Request** và được trưởng nhóm duyệt.

| Nhánh | Thành viên | Phụ trách |
|---|---|---|
| `main` | Nguyễn Quốc Hưng | Trưởng nhóm — duyệt và tích hợp |
| `nghiem` | Trần Đức Nghiêm | _(điền sau)_ |
| `tan` | Đàm Viết Tân | _(điền sau)_ |
| `minh` | Nguyễn Phúc Minh | _(điền sau)_ |
| `thanh` | Đào Mạnh Thành | STM32F103 (Blue Pill) |

Cách đóng góp:

1. Tạo nhánh riêng: `git checkout -b ten-nhanh`
2. Commit và push: `git push origin ten-nhanh`
3. Tạo **Pull Request** vào `main` và chờ duyệt.

---

_Dự án được thực hiện trong khuôn khổ Nghiên cứu khoa học sinh viên năm 2027._
