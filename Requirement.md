# Dự án fullstack Quản lý khách sạn
- Mô tả dự án : Dự án hướng tới xây dựng một website cho người dùng cuối là khách hàng có nhu cầu đặt phòng, trải nghiệm các dịch vụ của khách sạn và dành cho quản trị viên khách sạn để quản lý thống kê các tài nguyên của khách sạn nhằm có thể quản lý một cách trực quan nhất.
- Mục đích : Xây dựng trang web hoàn chỉnh từ giao diện cho đến phần backend để cung cấp giao diện một cách trực quan và dễ sử dụng cho người dùng cũng như quản trị viên. Các chức năng dễ sử dụng và được thiết kế đúng theo nghiệp vụ.

# Đặt vấn đề
# Phạm vi dự án
# Đặc tả chức năng & phi chức năng
- Các module:
 + Quản lý phòng và loại phòng
 + Hệ thống đặt phòng
 + Đăng nhập, đăng ký, phân quyền
 + Thống kê báo cáo
 + Thanh toán 
 + Sơ đồ phòng và quản lý trạng thái
# Công nghệ sử dụng
- FrontEnd : React
- Backend : JavaSpring Boot
# Mô tả chi tiết các module


<!-- Hệ thống ngân hàng
- Booking
- cùng mua 1 sản phẩm (xử lý db log) có thể giảm tải cho db không
- Nghiệp vụ bank (Domain service) những logic thuộc về domain chứ không thuộc về class 
- DDD(Domain driven degin) và clean achitechture => Động đến cqrs và event sourcing, cache
- Triển khai ci cd deploy lên vps -->

# 🏨 Hotel Management System – Module Breakdown (Fullstack)

## 📌 Tổng quan

Tài liệu này mô tả việc phân chia module cho dự án **Hệ thống Quản lý Khách sạn**, được thiết kế theo hướng:

* Domain-driven
* Fullstack cho cả 2 thành viên
* Tách biệt rõ ràng giữa Core Logic và Operations

---

# 👤 Người 1: Core Booking System (Backend-Centric)

## 🔹 Module 1: Quản lý Phòng & Giá (Room & Pricing Engine)

### Chức năng:

* CRUD Phòng
* CRUD Loại phòng
* Quản lý thuộc tính phòng:

  * Sức chứa
  * Tiện nghi
* Logic giá:

  * Giá theo ngày
  * Giá theo mùa
  * Giá ngày lễ

### Yêu cầu kỹ thuật:

* Thiết kế bảng:

  * `rooms`
  * `room_types`
  * `pricing_rules`
* Áp dụng rule-based pricing

---

## 🔹 Module 2: Hệ thống Đặt phòng (Booking Engine) 🚨

### Chức năng:

* Tạo booking
* Kiểm tra phòng trống (availability)
* Tính tổng tiền:

  * Số đêm * giá
  * Phụ phí

### Logic quan trọng:

* Tránh double booking:
  * Lock DB (pessimistic/optimistic)
* Transaction consistency

### API ví dụ:

```
GET /api/rooms/available
POST /api/bookings
```

---

## 🔹 Module 3: Xác thực & Phân quyền (Auth/RBAC)

### Chức năng:

* Đăng nhập / đăng ký
* JWT Authentication
* Phân quyền:

  * Manager
  * Staff

### Bảo mật:

* Middleware bảo vệ API
* Role-based access control

---

## 🔹 Frontend (bắt buộc)

### Giao diện:

* Form tạo phòng
* Form đặt phòng
* Trang quản lý booking

---

# 👤 Người 2: Operations & Customer Experience

## 🔹 Module 1: Sơ đồ phòng & Dashboard (Realtime)

### Chức năng:

* Hiển thị trạng thái phòng:

  * Available
  * Occupied
  * Cleaning

### Realtime:

* WebSocket:

  * Update khi booking thay đổi
  * Update khi check-in/check-out

---

## 🔹 Module 2: Check-in / Check-out & POS

### Chức năng:

* Check-in:

  * Gán booking vào phòng
* Check-out:

  * Tính tổng tiền cuối
* POS:

  * Thêm dịch vụ:

    * Giặt là
    * Đồ ăn
    * Nước uống

### API:

```
POST /api/checkin
POST /api/checkout
POST /api/services
```

---

## 🔹 Module 3: Thống kê & Báo cáo

### Chức năng:

* Doanh thu theo:

  * Ngày
  * Tháng
* Tỷ lệ lấp đầy phòng:

```
occupancy_rate = occupied_rooms / total_rooms
```

### Visualization:

* Biểu đồ:

  * Line chart
  * Bar chart

---

## 🔹 Backend (người 2 phụ trách)

### API:

* Service usage
* Report aggregation

---

# 🔗 Integration giữa 2 người

## API Contract cần thống nhất

```
GET /api/rooms/available
POST /api/bookings
POST /api/checkin
POST /api/checkout
GET /api/reports
```

---

# 🧱 Kiến trúc hệ thống

## Backend:

* REST API
* Các module:

  * rooms
  * bookings
  * auth
  * services
  * reports

## Frontend:

* SPA (Single Page Application)
* State management

## Realtime:

* WebSocket:

  * Sync trạng thái phòng

---

# ⚠️ Lưu ý quan trọng

* Booking là module phức tạp nhất → ưu tiên làm sớm
* Phải thống nhất API trước khi code frontend
* Tránh phụ thuộc chặt giữa 2 người

---

# 🚀 Nâng cấp (Bonus nếu có thời gian)

* Cache (Redis) cho availability
* Queue xử lý booking
* Audit log
* Soft delete
* Lịch sử booking

---

# ✅ Kết luận

* Phân chia theo domain là hợp lý
* Cần đảm bảo:

  * Cả 2 đều làm fullstack
  * API rõ ràng
  * Không chồng chéo logic

---
