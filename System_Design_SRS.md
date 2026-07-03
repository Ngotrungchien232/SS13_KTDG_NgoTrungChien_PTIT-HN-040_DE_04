# TÀI LIỆU ĐẶC TẢ HỆ THỐNG (SRS)
# HỆ THỐNG QUẢN LÝ KHÁCH SẠN & RESORT
## (Hotel & Resort Management System)

---

**Phiên bản:** 1.0  
**Ngày lập:** 03/07/2026  
**Đơn vị thực hiện:** IT Consulting & System Analysis Team  
**Trạng thái:** Hoàn chỉnh

---

## MỤC LỤC

1. [Giới thiệu](#1-giới-thiệu)
2. [Mô tả Tổng quan Hệ thống](#2-mô-tả-tổng-quan-hệ-thống)
3. [Các Đối tượng Người dùng (Actors)](#3-các-đối-tượng-người-dùng-actors)
4. [Yêu cầu Chức năng (Functional Requirements)](#4-yêu-cầu-chức-năng-functional-requirements)
5. [Đặc tả Use Case Chi tiết](#5-đặc-tả-use-case-chi-tiết)
6. [Yêu cầu Phi Chức năng (Non-Functional Requirements)](#6-yêu-cầu-phi-chức-năng)
7. [Thiết kế Cơ sở Dữ liệu](#7-thiết-kế-cơ-sở-dữ-liệu)
8. [Kiến trúc Hệ thống](#8-kiến-trúc-hệ-thống)
9. [Sơ đồ Luồng Nghiệp vụ](#9-sơ-đồ-luồng-nghiệp-vụ)
10. [Ma trận Phân quyền](#10-ma-trận-phân-quyền)
11. [Kế hoạch Triển khai](#11-kế-hoạch-triển-khai)
12. [Phân tích Rủi ro](#12-phân-tích-rủi-ro)

---

## 1. GIỚI THIỆU

### 1.1 Mục đích Tài liệu

Tài liệu Đặc tả Hệ thống (Software Requirements Specification - SRS) này mô tả đầy đủ và chính xác các yêu cầu chức năng, yêu cầu phi chức năng, và kiến trúc tổng thể của **Hệ thống Quản lý Khách sạn & Resort (Hotel & Resort Management System - HRMS)**. Tài liệu này phục vụ các mục đích sau:

- Cung cấp cơ sở thống nhất giữa đội ngũ phân tích nghiệp vụ, nhóm phát triển kỹ thuật và khách hàng
- Làm căn cứ để ước tính chi phí, thời gian và nguồn lực triển khai dự án
- Là tài liệu tham chiếu trong quá trình kiểm thử và nghiệm thu hệ thống

### 1.2 Phạm vi Hệ thống

**Hệ thống HRMS** là nền tảng phần mềm quản lý toàn diện dành cho các khách sạn và resort từ quy mô vừa đến lớn (50–500 phòng). Hệ thống bao gồm 3 phân hệ cốt lõi:

| # | Phân hệ | Mô tả ngắn |
|---|---------|------------|
| 1 | **Module Đặt phòng & Lễ tân** | Quản lý toàn bộ vòng đời đặt phòng: từ tìm kiếm, đặt, xác nhận, check-in đến check-out |
| 2 | **Module Dịch vụ & Tiện ích** | Quản lý các dịch vụ bổ sung: Spa, Nhà hàng, Giặt ủi, Đưa đón, Tour |
| 3 | **Module Báo cáo & Tài chính** | Thống kê doanh thu, công suất phòng, phân tích kinh doanh và xuất báo cáo |

**Ngoài phạm vi (Out of Scope):**
- Hệ thống kế toán và thuế nâng cao
- Ứng dụng di động Native (iOS/Android) trong giai đoạn 1
- Tích hợp với các OTA (Online Travel Agency) bên ngoài (giai đoạn 2)

### 1.3 Định nghĩa và Thuật ngữ Viết tắt

| Thuật ngữ | Định nghĩa |
|-----------|------------|
| SRS | Software Requirements Specification – Tài liệu Đặc tả Yêu cầu Phần mềm |
| HRMS | Hotel & Resort Management System – Hệ thống Quản lý Khách sạn & Resort |
| UC | Use Case – Trường hợp sử dụng |
| Actor | Đối tượng người dùng tương tác với hệ thống |
| Booking | Hành động đặt phòng khách sạn |
| Check-in | Thủ tục nhận phòng tại khách sạn |
| Check-out | Thủ tục trả phòng và thanh toán |
| PK | Primary Key – Khóa chính trong cơ sở dữ liệu |
| FK | Foreign Key – Khóa ngoại trong cơ sở dữ liệu |
| OTA | Online Travel Agency – Kênh đặt phòng trực tuyến bên thứ ba |
| 2FA | Two-Factor Authentication – Xác thực hai yếu tố |
| API | Application Programming Interface – Giao diện lập trình ứng dụng |
| ERD | Entity Relationship Diagram – Sơ đồ quan hệ thực thể |

### 1.4 Tài liệu Tham chiếu

- IEEE Std 830-1998: IEEE Recommended Practice for Software Requirements Specifications
- ISO/IEC 25010:2011: Software Quality Requirements and Evaluation
- Nghị định 13/2023/NĐ-CP về bảo vệ dữ liệu cá nhân tại Việt Nam
- Tiêu chuẩn PCI DSS v4.0 về bảo mật thanh toán thẻ

---

## 2. MÔ TẢ TỔNG QUAN HỆ THỐNG

### 2.1 Bối cảnh Bài toán Thực tế

Ngành khách sạn và resort tại Việt Nam đang tăng trưởng mạnh mẽ, đặc biệt sau giai đoạn phục hồi hậu Covid-19. Tuy nhiên, nhiều cơ sở lưu trú vẫn đang vận hành bằng các phương pháp thủ công hoặc phần mềm rời rạc, dẫn đến:

**Các vấn đề hiện tại (Pain Points):**

1. **Quản lý đặt phòng không nhất quán:** Thông tin đặt phòng được lưu trên nhiều kênh (điện thoại, email, walk-in) dẫn đến xung đột đặt phòng (overbooking) và bỏ sót.
2. **Thiếu tầm nhìn tổng thể:** Quản lý không có dashboard để nắm bắt công suất phòng và doanh thu theo thời gian thực.
3. **Quy trình thủ tục chậm:** Check-in/check-out bằng tay mất nhiều thời gian, gây ấn tượng không tốt với khách hàng.
4. **Không kiểm soát được dịch vụ:** Chi phí dịch vụ bổ sung (Spa, nhà hàng) không được ghi nhận tự động, dẫn đến mất doanh thu.
5. **Báo cáo không chính xác:** Thiếu công cụ phân tích giúp đưa ra quyết định kinh doanh dựa trên dữ liệu.

### 2.2 Mục tiêu Hệ thống

| Mục tiêu | Chỉ số Đo lường |
|----------|-----------------|
| Giảm thời gian check-in xuống dưới 3 phút | Đo bằng thời gian trung bình từ khi khách đến quầy đến khi nhận chìa khóa phòng |
| Loại bỏ 100% trường hợp overbooking | Số lượng sự cố overbooking = 0 sau khi triển khai |
| Tăng hiệu quả quản lý dịch vụ | Tỷ lệ phí dịch vụ được ghi nhận đạt 100% |
| Cung cấp báo cáo thời gian thực | Dashboard cập nhật dữ liệu trong vòng 5 giây |
| Tăng sự hài lòng của khách hàng | Điểm NPS (Net Promoter Score) tăng ít nhất 15% sau 6 tháng |

### 2.3 Ràng buộc Hệ thống

**Ràng buộc kỹ thuật:**
- Hệ thống phải hoạt động trên web browser (Chrome, Firefox, Edge) không yêu cầu cài đặt thêm
- Dữ liệu phải được sao lưu tự động mỗi 24 giờ
- Hệ thống phải hỗ trợ đa ngôn ngữ (Tiếng Việt và Tiếng Anh)

**Ràng buộc nghiệp vụ:**
- Chính sách hủy phòng phải tuân theo quy định của từng khách sạn
- Dữ liệu cá nhân của khách phải được bảo mật theo Nghị định 13/2023/NĐ-CP
- Hóa đơn xuất ra phải tuân theo quy định của Bộ Tài chính Việt Nam

---

## 3. CÁC ĐỐI TƯỢNG NGƯỜI DÙNG (ACTORS)

### 3.1 Tổng quan Actors

Hệ thống HRMS có 4 Actor chính với các đặc điểm và quyền hạn khác nhau:

![Sơ đồ Use Case - Hệ thống Quản lý Khách sạn](use_case_diagram.png)

### 3.2 Mô tả Chi tiết từng Actor

#### Actor 1: Khách hàng (Guest)

| Thuộc tính | Mô tả |
|-----------|-------|
| **Mô tả** | Người có nhu cầu lưu trú tại khách sạn/resort. Có thể là cá nhân, gia đình, hoặc đoàn khách công ty. |
| **Đặc điểm kỹ thuật** | Sử dụng web browser trên máy tính hoặc smartphone, không yêu cầu kỹ năng công nghệ cao |
| **Nhu cầu chính** | Đặt phòng nhanh chóng, xem thông tin phòng/dịch vụ, theo dõi trạng thái đặt phòng, nhận hóa đơn điện tử |
| **Kênh tương tác** | Guest Portal (website), Email, (giai đoạn 2: Mobile App) |

**User Stories của Khách hàng:**
- US-G01: Với tư cách là Khách hàng, tôi muốn **tìm kiếm phòng theo ngày nhận/trả và số lượng khách** để chủ động lên kế hoạch du lịch.
- US-G02: Với tư cách là Khách hàng, tôi muốn **xem hình ảnh, mô tả chi tiết và bảng giá của từng loại phòng** để đưa ra lựa chọn phù hợp với ngân sách.
- US-G03: Với tư cách là Khách hàng, tôi muốn **đặt phòng trực tuyến và thanh toán bằng thẻ ngân hàng hoặc ví điện tử** để không cần đến trực tiếp khách sạn.
- US-G04: Với tư cách là Khách hàng, tôi muốn **nhận email xác nhận tự động kèm mã booking** để có bằng chứng đặt phòng và dễ dàng tra cứu.
- US-G05: Với tư cách là Khách hàng, tôi muốn **hủy đặt phòng và biết rõ chính sách hoàn tiền** để chủ động trong trường hợp thay đổi kế hoạch.
- US-G06: Với tư cách là Khách hàng, tôi muốn **đặt thêm dịch vụ (Spa, ăn sáng, đưa đón)** trực tiếp qua hệ thống để tiết kiệm thời gian trao đổi.
- US-G07: Với tư cách là Khách hàng, tôi muốn **xem hóa đơn chi tiết và lịch sử giao dịch** để kiểm tra các khoản chi phí phát sinh.
- US-G08: Với tư cách là Khách hàng, tôi muốn **gửi đánh giá và xếp hạng sao cho khách sạn** sau khi trả phòng để chia sẻ trải nghiệm của mình.

---

#### Actor 2: Lễ tân (Receptionist)

| Thuộc tính | Mô tả |
|-----------|-------|
| **Mô tả** | Nhân viên tại quầy lễ tân, chịu trách nhiệm tiếp nhận khách, quản lý thủ tục nhận/trả phòng hàng ngày. |
| **Đặc điểm kỹ thuật** | Sử dụng desktop app tại quầy lễ tân, được đào tạo nghiệp vụ cơ bản về hệ thống |
| **Nhu cầu chính** | Xử lý check-in/check-out nhanh, quản lý tình trạng phòng, xử lý yêu cầu của khách tại chỗ |
| **Kênh tương tác** | Desktop Application (Reception System) |

**User Stories của Lễ tân:**
- US-R01: Với tư cách là Lễ tân, tôi muốn **tra cứu thông tin đặt phòng bằng tên khách hoặc mã booking** để xử lý check-in nhanh chóng trong giờ cao điểm.
- US-R02: Với tư cách là Lễ tân, tôi muốn **thực hiện check-in và gán phòng cụ thể cho khách** để đảm bảo khách vào đúng phòng đã đặt.
- US-R03: Với tư cách là Lễ tân, tôi muốn **thêm đặt phòng walk-in trực tiếp** để phục vụ khách vãng lai không đặt trước qua website.
- US-R04: Với tư cách là Lễ tân, tôi muốn **xem sơ đồ tầng/phòng theo thời gian thực** để nắm bắt tình trạng sẵn sàng của từng phòng (Available, Occupied, Cleaning, Maintenance).
- US-R05: Với tư cách là Lễ tân, tôi muốn **thực hiện check-out, tính tổng chi phí và xuất hóa đơn** để hoàn tất thủ tục trả phòng một cách chính xác.
- US-R06: Với tư cách là Lễ tân, tôi muốn **ghi nhận yêu cầu dịch vụ phát sinh của khách trong quá trình lưu trú** để đảm bảo tính đúng vào hóa đơn.
- US-R07: Với tư cách là Lễ tân, tôi muốn **xử lý yêu cầu đổi phòng của khách** khi có lý do chính đáng và phòng phù hợp.

---

#### Actor 3: Quản lý (Manager)

| Thuộc tính | Mô tả |
|-----------|-------|
| **Mô tả** | Trưởng bộ phận hoặc Giám đốc khách sạn, chịu trách nhiệm vận hành, ra quyết định kinh doanh và quản lý nhân sự. |
| **Đặc điểm kỹ thuật** | Sử dụng cả web và desktop, yêu cầu tính năng báo cáo và phân tích nâng cao |
| **Nhu cầu chính** | Nắm bắt tổng thể hoạt động kinh doanh, phê duyệt yêu cầu đặc biệt, quản lý nhân viên |
| **Kênh tương tác** | Manager Dashboard (Web), Mobile App (giai đoạn 2) |

**User Stories của Quản lý:**
- US-M01: Với tư cách là Quản lý, tôi muốn **xem dashboard tổng hợp: doanh thu hôm nay, công suất phòng, số khách check-in/out** để nắm bắt tình hình kinh doanh nhanh chóng.
- US-M02: Với tư cách là Quản lý, tôi muốn **xem báo cáo doanh thu theo ngày/tuần/tháng và so sánh với cùng kỳ năm trước** để đánh giá hiệu quả kinh doanh.
- US-M03: Với tư cách là Quản lý, tôi muốn **xem báo cáo công suất phòng theo từng loại phòng và theo mùa** để lên kế hoạch giá và khuyến mãi.
- US-M04: Với tư cách là Quản lý, tôi muốn **phê duyệt các yêu cầu hủy phòng đặc biệt (ngoài chính sách)** để xử lý linh hoạt các trường hợp bất khả kháng.
- US-M05: Với tư cách là Quản lý, tôi muốn **quản lý danh mục dịch vụ: thêm, sửa, tắt dịch vụ** để điều chỉnh theo mùa vụ và nhu cầu thực tế.
- US-M06: Với tư cách là Quản lý, tôi muốn **xem lịch sử và nhật ký thao tác của nhân viên** để kiểm soát và phát hiện các bất thường.
- US-M07: Với tư cách là Quản lý, tôi muốn **thiết lập chính sách giá phòng theo mùa và theo ngày đặc biệt** để tối ưu hóa doanh thu.
- US-M08: Với tư cách là Quản lý, tôi muốn **xuất báo cáo dưới dạng Excel/PDF** để trình bày trong các cuộc họp và gửi cho cấp trên.

---

#### Actor 4: Admin Hệ thống (System Admin)

| Thuộc tính | Mô tả |
|-----------|-------|
| **Mô tả** | Quản trị viên kỹ thuật, chịu trách nhiệm cấu hình hệ thống, quản lý tài khoản người dùng và bảo mật. |
| **Đặc điểm kỹ thuật** | Sử dụng Admin Web Panel, có kiến thức kỹ thuật về hệ thống |
| **Nhu cầu chính** | Quản lý users, cấu hình hệ thống, giám sát hiệu suất, xử lý sự cố |
| **Kênh tương tác** | Admin Panel (Web) |

**User Stories của Admin:**
- US-A01: Với tư cách là Admin, tôi muốn **tạo, sửa, vô hiệu hóa tài khoản nhân viên và phân quyền theo vai trò** để kiểm soát truy cập hệ thống.
- US-A02: Với tư cách là Admin, tôi muốn **xem nhật ký hệ thống (System Log) và nhật ký bảo mật** để phát hiện và xử lý các truy cập bất thường.
- US-A03: Với tư cách là Admin, tôi muốn **cấu hình thông tin khách sạn: tên, địa chỉ, logo, thông tin liên hệ** để cá nhân hóa hệ thống cho từng đơn vị.
- US-A04: Với tư cách là Admin, tôi muốn **quản lý danh mục loại phòng và hệ thống phòng** để phản ánh đúng cơ cấu vật lý của khách sạn.
- US-A05: Với tư cách là Admin, tôi muốn **cấu hình các mẫu email thông báo tự động** để tùy chỉnh nội dung giao tiếp với khách hàng.
- US-A06: Với tư cách là Admin, tôi muốn **thực hiện và giám sát sao lưu dữ liệu** để đảm bảo an toàn dữ liệu trong mọi tình huống.

---

## 4. YÊU CẦU CHỨC NĂNG (FUNCTIONAL REQUIREMENTS)

### 4.1 Module 1: Đặt phòng & Lễ tân (Reservation & Front Desk)

#### 4.1.1 Quản lý Phòng

| Mã YC | Mô tả Yêu cầu | Actor | Ưu tiên |
|-------|---------------|-------|---------|
| FR-01 | Hệ thống phải hiển thị danh sách phòng với trạng thái thời gian thực (Available/Occupied/Cleaning/Maintenance) | Lễ tân, Quản lý | Cao |
| FR-02 | Hệ thống phải cho phép tìm kiếm phòng theo: ngày check-in, ngày check-out, loại phòng, số lượng khách | Khách hàng, Lễ tân | Cao |
| FR-03 | Hệ thống phải tự động cập nhật trạng thái phòng khi có check-in/check-out | Hệ thống (tự động) | Cao |
| FR-04 | Lễ tân có thể thay đổi trạng thái phòng thủ công (ví dụ: đưa phòng vào trạng thái Maintenance) | Lễ tân | Trung bình |
| FR-05 | Hệ thống phải hỗ trợ sơ đồ phòng trực quan (floor plan view) | Lễ tân | Trung bình |

#### 4.1.2 Quản lý Đặt phòng (Booking)

| Mã YC | Mô tả Yêu cầu | Actor | Ưu tiên |
|-------|---------------|-------|---------|
| FR-06 | Khách hàng có thể đặt phòng trực tuyến qua Guest Portal | Khách hàng | Cao |
| FR-07 | Lễ tân có thể tạo booking walk-in trực tiếp tại quầy | Lễ tân | Cao |
| FR-08 | Hệ thống phải ngăn không cho đặt phòng bị trùng lịch (overbooking prevention) | Hệ thống | Cao |
| FR-09 | Booking phải có các trạng thái: Pending → Confirmed → CheckedIn → CheckedOut / Cancelled | Hệ thống | Cao |
| FR-10 | Hệ thống phải gửi email xác nhận tự động khi booking chuyển sang trạng thái Confirmed | Hệ thống | Cao |
| FR-11 | Hệ thống phải hỗ trợ đặt phòng trước từ 1–365 ngày | Khách hàng | Trung bình |
| FR-12 | Khách hàng và Lễ tân có thể hủy booking với thông báo lý do | Khách hàng, Lễ tân | Cao |
| FR-13 | Khi hủy booking, hệ thống tính hoàn tiền theo chính sách: hủy trước 7 ngày → hoàn 100%, hủy 1–6 ngày → hoàn 50%, hủy trong ngày → hoàn 0% | Hệ thống | Cao |

#### 4.1.3 Quy trình Check-in & Check-out

| Mã YC | Mô tả Yêu cầu | Actor | Ưu tiên |
|-------|---------------|-------|---------|
| FR-14 | Lễ tân có thể tra cứu booking bằng: mã booking, tên khách, số điện thoại, email | Lễ tân | Cao |
| FR-15 | Khi check-in, Lễ tân nhập thông tin CCCD/Hộ chiếu của khách và xác nhận danh sách khách ở cùng | Lễ tân | Cao |
| FR-16 | Hệ thống tự động gán phòng phù hợp khi check-in (hoặc cho phép Lễ tân chọn thủ công) | Hệ thống, Lễ tân | Cao |
| FR-17 | Khi check-out, hệ thống tổng hợp toàn bộ chi phí: tiền phòng + phí dịch vụ và xuất hóa đơn | Hệ thống | Cao |
| FR-18 | Hệ thống hỗ trợ thanh toán bằng: tiền mặt, thẻ ngân hàng, ví điện tử (VNPay, MoMo) | Lễ tân, Khách hàng | Cao |
| FR-19 | Sau check-out, hệ thống tự động chuyển trạng thái phòng sang Cleaning | Hệ thống | Trung bình |

### 4.2 Module 2: Dịch vụ & Tiện ích (Services & Amenities)

#### 4.2.1 Danh mục Dịch vụ

| Mã YC | Mô tả Yêu cầu | Actor | Ưu tiên |
|-------|---------------|-------|---------|
| FR-20 | Hệ thống quản lý danh mục dịch vụ với các loại: Spa & Wellness, Nhà hàng & F&B, Giặt ủi, Đưa đón sân bay, Tour & Hoạt động ngoài trời | Admin, Quản lý | Cao |
| FR-21 | Mỗi dịch vụ có: tên, mô tả, đơn giá, loại tính phí (theo lần/theo giờ/theo ngày), trạng thái (hoạt động/tạm ngưng) | Admin, Quản lý | Cao |
| FR-22 | Quản lý có thể bật/tắt dịch vụ theo mùa vụ mà không cần xóa | Quản lý | Trung bình |

#### 4.2.2 Đặt và Sử dụng Dịch vụ

| Mã YC | Mô tả Yêu cầu | Actor | Ưu tiên |
|-------|---------------|-------|---------|
| FR-23 | Khách hàng có thể đặt thêm dịch vụ qua Guest Portal trong thời gian lưu trú | Khách hàng | Cao |
| FR-24 | Lễ tân có thể ghi nhận dịch vụ phát sinh tại chỗ theo yêu cầu của khách | Lễ tân | Cao |
| FR-25 | Hệ thống tự động liên kết chi phí dịch vụ với booking tương ứng | Hệ thống | Cao |
| FR-26 | Khách hàng và Lễ tân có thể xem danh sách dịch vụ đã sử dụng và tổng chi phí phát sinh | Khách hàng, Lễ tân | Cao |

#### 4.2.3 Dịch vụ Đặc thù

| Dịch vụ | Đặc điểm Nghiệp vụ |
|---------|-------------------|
| **Spa & Wellness** | Phải đặt lịch trước, chọn loại liệu trình, tên KTV. Hủy trước 2h được miễn phí. |
| **Nhà hàng (In-room Dining)** | Gọi món theo thực đơn, tính phí + phụ phí phục vụ 10%. Order tự động được gửi đến bếp. |
| **Giặt ủi** | Tính theo số lượng và loại quần áo. Thời gian trả: 4h (nhanh) hoặc 24h (thường). |
| **Đưa đón Sân bay** | Cần thông tin chuyến bay, điểm đến/đi. Phí theo loại xe và khoảng cách. |
| **Tour Du lịch** | Đặt theo nhóm, có thể hủy trước 24h. Phí theo đầu người. |

### 4.3 Module 3: Báo cáo & Tài chính (Reporting & Finance)

| Mã YC | Mô tả Yêu cầu | Actor | Ưu tiên |
|-------|---------------|-------|---------|
| FR-27 | Dashboard thời gian thực: tổng đặt phòng hôm nay, check-in/out hôm nay, doanh thu ngày, công suất phòng (%) | Quản lý, Lễ tân | Cao |
| FR-28 | Báo cáo doanh thu: theo ngày, tuần, tháng, quý, năm. Phân loại theo: tiền phòng, tiền dịch vụ, tổng cộng | Quản lý | Cao |
| FR-29 | Báo cáo công suất phòng (Occupancy Rate) theo từng loại phòng và theo thời gian | Quản lý | Cao |
| FR-30 | Báo cáo Top dịch vụ sử dụng nhiều nhất và doanh thu theo dịch vụ | Quản lý | Trung bình |
| FR-31 | Báo cáo số lượng khách theo quốc tịch và kênh đặt phòng | Quản lý | Thấp |
| FR-32 | Xuất tất cả báo cáo sang định dạng Excel (.xlsx) và PDF | Quản lý | Cao |
| FR-33 | Hệ thống quản lý toàn bộ hóa đơn (Invoice): tạo, xem, hủy (chỉ Admin/Quản lý) | Lễ tân, Quản lý | Cao |

---

## 5. ĐẶC TẢ USE CASE CHI TIẾT

### UC-01: Đặt phòng Trực tuyến

| Trường | Nội dung |
|--------|----------|
| **Mã UC** | UC-01 |
| **Tên UC** | Đặt phòng Trực tuyến |
| **Actor chính** | Khách hàng (Guest) |
| **Actor phụ** | Hệ thống (System), Cổng thanh toán (Payment Gateway) |
| **Mô tả** | Khách hàng truy cập Guest Portal, tìm kiếm và đặt phòng phù hợp, thanh toán trực tuyến và nhận email xác nhận. |
| **Tiền điều kiện** | Khách hàng đã truy cập được website; Hệ thống đang hoạt động bình thường; Còn phòng trống trong khoảng thời gian yêu cầu. |
| **Hậu điều kiện** | Một bản ghi Booking được tạo với trạng thái "Confirmed"; Phòng được đánh dấu là đã đặt trong khoảng thời gian đó; Khách hàng nhận email xác nhận kèm mã booking. |

**Luồng chính (Main Flow):**

| Bước | Khách hàng | Hệ thống |
|------|-----------|---------|
| 1 | Truy cập trang tìm kiếm phòng | Hiển thị form tìm kiếm (ngày đến, ngày đi, số khách) |
| 2 | Nhập thông tin tìm kiếm và bấm "Tìm kiếm" | Kiểm tra tính hợp lệ (ngày đến < ngày đi, số khách > 0) |
| 3 | — | Truy vấn CSDL và hiển thị danh sách phòng còn trống kèm giá |
| 4 | Chọn phòng, xem chi tiết và bấm "Đặt phòng" | Hiển thị form thông tin khách hàng |
| 5 | Điền thông tin: họ tên, email, số điện thoại, quốc tịch | Validate thông tin (email hợp lệ, số điện thoại đúng định dạng) |
| 6 | Bấm "Tiếp theo – Thanh toán" | Hiển thị trang xác nhận đơn hàng kèm tổng tiền |
| 7 | Xác nhận thông tin, chọn phương thức thanh toán và hoàn tất | Chuyển hướng đến cổng thanh toán (VNPay/MoMo) |
| 8 | Hoàn thành thanh toán | Nhận kết quả từ cổng thanh toán, tạo bản ghi Booking (Confirmed) |
| 9 | — | Gửi email xác nhận với mã booking và chi tiết đặt phòng |
| 10 | Khách hàng nhận email và xem thông tin booking | — |

**Luồng thay thế (Alternative Flows):**

- **AF-01 [Bước 3 – Không còn phòng]:** Hệ thống hiển thị thông báo "Không có phòng trống trong khoảng thời gian này" và đề xuất các ngày thay thế có phòng.
- **AF-02 [Bước 8 – Thanh toán thất bại]:** Hệ thống nhận kết quả thất bại từ cổng thanh toán, booking được giữ trạng thái "Pending" trong 15 phút, sau đó tự động hủy nếu không có thanh toán thành công.

**Luồng ngoại lệ (Exception Flows):**

- **EF-01 [Bước 5 – Dữ liệu không hợp lệ]:** Hệ thống highlight các trường lỗi và hiển thị thông báo lỗi cụ thể. Không cho phép tiếp tục đến bước tiếp theo.
- **EF-02 [Bước 8 – Lỗi kết nối cổng thanh toán]:** Hệ thống hiển thị thông báo "Lỗi kết nối, vui lòng thử lại" và ghi nhật ký lỗi để kỹ thuật xem xét.

---

### UC-02: Thực hiện Check-in

| Trường | Nội dung |
|--------|----------|
| **Mã UC** | UC-02 |
| **Tên UC** | Thực hiện Check-in |
| **Actor chính** | Lễ tân (Receptionist) |
| **Actor phụ** | Khách hàng (Guest), Hệ thống (System) |
| **Mô tả** | Lễ tân tra cứu thông tin booking của khách, xác nhận danh tính, gán phòng và hoàn tất thủ tục nhận phòng. |
| **Tiền điều kiện** | Khách hàng đã có booking với trạng thái "Confirmed"; Lễ tân đã đăng nhập vào hệ thống; Có ít nhất một phòng phù hợp đang ở trạng thái Available. |
| **Hậu điều kiện** | Trạng thái booking chuyển sang "CheckedIn"; Trạng thái phòng chuyển sang "Occupied"; Thông tin CCCD/Hộ chiếu được lưu vào hệ thống. |

**Luồng chính (Main Flow):**

| Bước | Lễ tân | Hệ thống |
|------|--------|---------|
| 1 | Nhận khách đến quầy, yêu cầu cung cấp mã booking hoặc tên | — |
| 2 | Nhập thông tin tra cứu vào ô tìm kiếm | Tìm và hiển thị thông tin booking |
| 3 | Xác nhận thông tin booking với khách | Hiển thị chi tiết: ngày check-in/out, loại phòng, tổng tiền ước tính |
| 4 | Thu CCCD/Hộ chiếu và nhập thông tin vào hệ thống | Lưu thông tin danh tính khách |
| 5 | Chọn phòng cụ thể (hoặc dùng đề xuất tự động của hệ thống) | Kiểm tra phòng còn trống và đúng loại |
| 6 | Bấm "Xác nhận Check-in" | Cập nhật trạng thái Booking → CheckedIn; Cập nhật trạng thái Phòng → Occupied |
| 7 | Trao chìa khóa phòng cho khách | Ghi nhật ký hoạt động |
| 8 | Hướng dẫn khách về các dịch vụ trong khách sạn | — |

**Luồng thay thế (Alternative Flows):**

- **AF-01 [Bước 2 – Không tìm thấy booking]:** Hệ thống báo "Không tìm thấy đặt phòng". Lễ tân có thể tạo mới booking walk-in cho khách (chuyển sang UC-03).
- **AF-02 [Bước 5 – Phòng đã đặt không còn trống]:** Hệ thống gợi ý các phòng cùng loại đang trống. Lễ tân trao đổi với khách và chọn phòng thay thế.

**Luồng ngoại lệ (Exception Flows):**

- **EF-01 [Khách đến trước giờ check-in quy định]:** Hệ thống cảnh báo "Trước giờ check-in (14:00)". Lễ tân có thể tạo "Early Check-in request" và thu thêm phí nếu phòng đã sẵn sàng.
- **EF-02 [Trạng thái booking không phải Confirmed]:** Nếu booking ở trạng thái Pending hoặc Cancelled, hệ thống chặn check-in và thông báo rõ lý do.

---

### UC-03: Thực hiện Check-out & Thanh toán

**Mô tả:** Lễ tân thực hiện thủ tục trả phòng, tổng hợp toàn bộ chi phí (tiền phòng + dịch vụ phát sinh), thu tiền và xuất hóa đơn.

**Luồng chính:**
1. Lễ tân tra cứu booking của khách cần check-out
2. Hệ thống hiển thị tổng hợp chi phí: tiền phòng (số đêm × đơn giá) + phí dịch vụ đã sử dụng
3. Lễ tân kiểm tra lại cùng khách
4. Khách xác nhận và thanh toán
5. Hệ thống ghi nhận thanh toán, tạo hóa đơn chính thức
6. Hệ thống cập nhật: Booking → CheckedOut; Phòng → Cleaning
7. Hệ thống gửi email hóa đơn điện tử cho khách
8. Hệ thống lên lịch tự động gửi link đánh giá đến email khách sau 2 giờ

---

### UC-04: Hủy Đặt phòng

**Mô tả:** Khách hàng hoặc Lễ tân yêu cầu hủy một booking đã được xác nhận.

**Luồng chính:**
1. Truy cập thông tin booking cần hủy
2. Chọn "Hủy đặt phòng" và nhập lý do hủy
3. Hệ thống tính toán số tiền hoàn lại theo chính sách:
   - Hủy trước 7 ngày so với ngày check-in: hoàn 100%
   - Hủy trong vòng 1–6 ngày: hoàn 50%
   - Hủy trong ngày check-in hoặc sau giờ check-in: hoàn 0%
4. Hiển thị thông tin hoàn tiền để xác nhận
5. Sau xác nhận, cập nhật Booking → Cancelled
6. Giải phóng phòng (phòng trở về trạng thái Available)
7. Gửi email thông báo hủy và thông tin hoàn tiền cho khách

---

## 6. YÊU CẦU PHI CHỨC NĂNG

### 6.1 Hiệu suất (Performance)

| Chỉ số | Giá trị Mục tiêu |
|--------|-----------------|
| Thời gian phản hồi API (95th percentile) | ≤ 500ms |
| Thời gian tải trang (First Contentful Paint) | ≤ 2 giây |
| Số lượng người dùng đồng thời | Tối thiểu 200 concurrent users |
| Thời gian tra cứu booking | ≤ 1 giây |
| Thời gian tạo báo cáo tháng | ≤ 10 giây |

### 6.2 Bảo mật (Security)

| Yêu cầu | Chi tiết |
|---------|---------|
| **Xác thực** | JWT Token với thời hạn 8 giờ; Refresh Token với thời hạn 30 ngày |
| **Xác thực 2 yếu tố (2FA)** | Bắt buộc cho tài khoản Quản lý và Admin; Sử dụng Google Authenticator hoặc OTP qua SMS |
| **Chính sách Mật khẩu** | Tối thiểu 8 ký tự, bao gồm chữ hoa, chữ thường, số và ký tự đặc biệt; Đổi mật khẩu sau 90 ngày |
| **Mã hóa** | HTTPS/TLS 1.3 cho toàn bộ giao tiếp; Dữ liệu nhạy cảm (CCCD, thẻ ngân hàng) mã hóa AES-256 khi lưu trữ |
| **Phân quyền** | Role-Based Access Control (RBAC); Nguyên tắc Least Privilege |
| **Bảo mật thanh toán** | Tuân thủ chuẩn PCI DSS v4.0; Không lưu trữ số thẻ ngân hàng trực tiếp |

### 6.3 Ghi Nhật ký (Audit Log)

Hệ thống phải ghi nhật ký cho các hành động sau:

| Hành động | Thông tin cần ghi |
|-----------|-------------------|
| Đăng nhập/Đăng xuất | user_id, thời gian, IP, thiết bị |
| Tạo/Sửa/Hủy Booking | user_id, booking_id, trạng thái cũ → mới, thời gian |
| Check-in/Check-out | user_id, booking_id, phòng được gán, thời gian |
| Tạo/Sửa/Hủy Hóa đơn | user_id, invoice_id, tổng tiền, thời gian |
| Thay đổi phân quyền | admin_id, user bị thay đổi, quyền cũ → quyền mới |

### 6.4 Khả năng Sẵn sàng (Availability)

| Chỉ số | Giá trị |
|--------|---------|
| Uptime cam kết | ≥ 99.5% (downtime tối đa ~22 giờ/năm) |
| Thời gian bảo trì có kế hoạch | Khung 02:00–04:00 sáng, thông báo trước 24h |
| Sao lưu dữ liệu | Tự động mỗi 24 giờ; Lưu trữ trong 30 ngày |
| Thời gian phục hồi (RTO) | ≤ 4 giờ sau sự cố nghiêm trọng |

### 6.5 Khả năng Mở rộng (Scalability)

- Kiến trúc phải hỗ trợ scale horizontal khi lưu lượng tăng
- Cơ sở dữ liệu phải hỗ trợ đến 5 triệu bản ghi mà không suy giảm hiệu năng đáng kể
- Thiết kế Module độc lập, cho phép triển khai và nâng cấp từng Module riêng lẻ

### 6.6 Tuân thủ Pháp lý (Compliance)

| Quy định | Yêu cầu |
|---------|---------|
| **Nghị định 13/2023/NĐ-CP** | Thu thập dữ liệu cá nhân phải có sự đồng ý; Cho phép khách hàng xem và yêu cầu xóa dữ liệu của họ |
| **Quy định hóa đơn điện tử** | Hóa đơn phải đúng định dạng theo Nghị định 123/2020/NĐ-CP |
| **PCI DSS v4.0** | Bảo mật giao dịch thẻ ngân hàng theo tiêu chuẩn quốc tế |

---

## 7. THIẾT KẾ CƠ SỞ DỮ LIỆU

### 7.1 Sơ đồ ERD

![Sơ đồ ERD - Hệ thống Quản lý Khách sạn](erd_diagram.png)

### 7.2 Mô tả Chi tiết Các Bảng

#### Bảng: KHACH_HANG (Guest)

| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
|-----|-------------|-----------|-------|
| guest_id | INT | PK, AUTO_INCREMENT | Khóa chính định danh khách |
| ho_ten | VARCHAR(100) | NOT NULL | Họ và tên đầy đủ |
| email | VARCHAR(150) | NOT NULL, UNIQUE | Email liên lạc (dùng đăng nhập) |
| so_dien_thoai | VARCHAR(15) | NOT NULL | Số điện thoại |
| mat_khau_hash | VARCHAR(255) | NOT NULL | Mật khẩu đã được hash (bcrypt) |
| cccd_so | VARCHAR(20) | NULL | Số CCCD/Hộ chiếu |
| quoc_tich | VARCHAR(50) | DEFAULT 'Vietnam' | Quốc tịch |
| ngay_tao | DATETIME | DEFAULT NOW() | Ngày tạo tài khoản |
| ngay_cap_nhat | DATETIME | NULL | Lần cập nhật cuối |
| trang_thai | ENUM('Active','Inactive') | DEFAULT 'Active' | Trạng thái tài khoản |

#### Bảng: LOAI_PHONG (RoomType)

| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
|-----|-------------|-----------|-------|
| loai_phong_id | INT | PK, AUTO_INCREMENT | Khóa chính |
| ten_loai | VARCHAR(100) | NOT NULL, UNIQUE | Tên loại phòng (Standard, Deluxe, Suite, Villa) |
| mo_ta | TEXT | NULL | Mô tả chi tiết |
| suc_chua | INT | NOT NULL | Số khách tối đa |
| gia_co_ban | DECIMAL(12,2) | NOT NULL | Giá cơ bản/đêm (VND) |
| tien_nghi | TEXT | NULL | Danh sách tiện nghi (JSON string) |
| hinh_anh_url | VARCHAR(500) | NULL | URL ảnh đại diện |

#### Bảng: PHONG (Room)

| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
|-----|-------------|-----------|-------|
| phong_id | INT | PK, AUTO_INCREMENT | Khóa chính |
| so_phong | VARCHAR(10) | NOT NULL, UNIQUE | Số phòng (101, 202, PH01) |
| loai_phong_id | INT | FK → LOAI_PHONG | Thuộc loại phòng nào |
| tang | INT | NOT NULL | Tầng số |
| trang_thai | ENUM('Available','Occupied','Cleaning','Maintenance') | DEFAULT 'Available' | Trạng thái hiện tại |
| ghi_chu | TEXT | NULL | Ghi chú nội bộ (phòng bảo trì…) |
| ngay_cap_nhat | DATETIME | NULL | Lần cập nhật trạng thái cuối |

#### Bảng: DAT_PHONG (Booking)

| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
|-----|-------------|-----------|-------|
| dat_phong_id | INT | PK, AUTO_INCREMENT | Khóa chính |
| ma_booking | VARCHAR(20) | NOT NULL, UNIQUE | Mã booking hiển thị (VD: BK20260703001) |
| guest_id | INT | FK → KHACH_HANG, NOT NULL | Khách đặt phòng |
| phong_id | INT | FK → PHONG, NULL | Phòng được gán (NULL trước check-in) |
| nhan_vien_id | INT | FK → NHAN_VIEN, NULL | Nhân viên xử lý (NULL nếu tự đặt online) |
| ngay_dat | DATETIME | DEFAULT NOW() | Ngày đặt |
| ngay_check_in | DATE | NOT NULL | Ngày dự kiến check-in |
| ngay_check_out | DATE | NOT NULL | Ngày dự kiến check-out |
| thoi_gian_checkin_thuc | DATETIME | NULL | Thời gian check-in thực tế |
| thoi_gian_checkout_thuc | DATETIME | NULL | Thời gian check-out thực tế |
| so_nguoi_lon | INT | DEFAULT 1 | Số người lớn |
| so_tre_em | INT | DEFAULT 0 | Số trẻ em |
| trang_thai | ENUM('Pending','Confirmed','CheckedIn','CheckedOut','Cancelled') | DEFAULT 'Pending' | **Trạng thái vòng đời booking** |
| tong_tien_phong | DECIMAL(15,2) | NULL | Tổng tiền phòng |
| tong_tien_dv | DECIMAL(15,2) | DEFAULT 0 | Tổng tiền dịch vụ |
| ly_do_huy | TEXT | NULL | Lý do hủy (nếu bị hủy) |
| ghi_chu | TEXT | NULL | Yêu cầu đặc biệt của khách |
| nguon_dat | ENUM('Online','WalkIn','Phone') | DEFAULT 'Online' | Kênh đặt phòng |
| ngay_tao | DATETIME | DEFAULT NOW() | — |
| ngay_cap_nhat | DATETIME | NULL | — |

> **Vòng đời trạng thái Booking:**
> `Pending` → (xác nhận/thanh toán) → `Confirmed` → (check-in) → `CheckedIn` → (check-out) → `CheckedOut`
> `Pending/Confirmed` → (hủy) → `Cancelled`

#### Bảng: DICH_VU (Service)

| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
|-----|-------------|-----------|-------|
| dich_vu_id | INT | PK, AUTO_INCREMENT | Khóa chính |
| ten_dich_vu | VARCHAR(200) | NOT NULL | Tên dịch vụ |
| loai_dich_vu | ENUM('Spa','FnB','Laundry','Transfer','Tour','Other') | NOT NULL | Phân loại |
| gia | DECIMAL(12,2) | NOT NULL | Đơn giá |
| don_vi_tinh | VARCHAR(50) | NOT NULL | Đơn vị (lần, giờ, kg, người) |
| mo_ta | TEXT | NULL | Mô tả chi tiết |
| trang_thai | ENUM('Active','Inactive') | DEFAULT 'Active' | Trạng thái hoạt động |

#### Bảng: SU_DUNG_DV (ServiceUsage) — Bảng trung gian DAT_PHONG ↔ DICH_VU

| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
|-----|-------------|-----------|-------|
| su_dung_id | INT | PK, AUTO_INCREMENT | Khóa chính |
| dat_phong_id | INT | FK → DAT_PHONG, NOT NULL | Thuộc booking nào |
| dich_vu_id | INT | FK → DICH_VU, NOT NULL | Dịch vụ nào |
| so_luong | INT | DEFAULT 1 | Số lượng |
| don_gia_tai_tg | DECIMAL(12,2) | NOT NULL | Đơn giá tại thời điểm sử dụng |
| ngay_su_dung | DATETIME | DEFAULT NOW() | Thời điểm phát sinh |
| ghi_chu | VARCHAR(500) | NULL | Ghi chú (tên KTV spa, số chuyến bay…) |

> **Lý do cần bảng SU_DUNG_DV:** Quan hệ giữa Booking và Dịch vụ là N-N (một booking có thể dùng nhiều dịch vụ; một dịch vụ được dùng bởi nhiều booking). Bảng trung gian cho phép lưu thêm thuộc tính quan hệ như `so_luong`, `ngay_su_dung`, và đặc biệt `don_gia_tai_tg` để bảo toàn lịch sử giá ngay cả khi giá dịch vụ thay đổi về sau.

#### Bảng: HOA_DON (Invoice)

| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
|-----|-------------|-----------|-------|
| hoa_don_id | INT | PK, AUTO_INCREMENT | Khóa chính |
| so_hoa_don | VARCHAR(30) | NOT NULL, UNIQUE | Số hóa đơn (HD20260703001) |
| dat_phong_id | INT | FK → DAT_PHONG, UNIQUE | **Quan hệ 1-1 với Booking** |
| ngay_xuat | DATETIME | DEFAULT NOW() | Ngày xuất hóa đơn |
| tong_tien_truoc_thue | DECIMAL(15,2) | NOT NULL | Tổng trước thuế |
| thue_vat | DECIMAL(12,2) | NOT NULL | Số tiền thuế VAT (10%) |
| tong_tien_sau_thue | DECIMAL(15,2) | NOT NULL | Tổng sau thuế |
| phuong_thuc_tt | ENUM('Cash','Card','VNPay','MoMo','Transfer') | NOT NULL | Phương thức thanh toán |
| trang_thai_tt | ENUM('Pending','Paid','Refunded','Cancelled') | DEFAULT 'Pending' | Trạng thái thanh toán |
| ngay_thanh_toan | DATETIME | NULL | Thời điểm thanh toán thành công |
| nhan_vien_id | INT | FK → NHAN_VIEN | Nhân viên xuất hóa đơn |

#### Bảng: NHAN_VIEN (Staff)

| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
|-----|-------------|-----------|-------|
| nhan_vien_id | INT | PK, AUTO_INCREMENT | Khóa chính |
| ho_ten | VARCHAR(100) | NOT NULL | Họ và tên |
| email | VARCHAR(150) | NOT NULL, UNIQUE | Email đăng nhập |
| mat_khau_hash | VARCHAR(255) | NOT NULL | Mật khẩu hash |
| so_dien_thoai | VARCHAR(15) | NULL | Số điện thoại |
| vai_tro | ENUM('Receptionist','Manager','Admin') | NOT NULL | Vai trò (phân quyền) |
| phong_ban | VARCHAR(100) | NULL | Phòng ban |
| trang_thai | ENUM('Active','Inactive') | DEFAULT 'Active' | Trạng thái tài khoản |
| ngay_tao | DATETIME | DEFAULT NOW() | — |

#### Bảng: DANH_GIA (Review)

| Cột | Kiểu dữ liệu | Ràng buộc | Mô tả |
|-----|-------------|-----------|-------|
| danh_gia_id | INT | PK, AUTO_INCREMENT | Khóa chính |
| dat_phong_id | INT | FK → DAT_PHONG, UNIQUE | Một booking → một đánh giá |
| guest_id | INT | FK → KHACH_HANG | Khách đánh giá |
| diem_tong | TINYINT | NOT NULL, CHECK (1-5) | Điểm tổng (1–5 sao) |
| diem_phong | TINYINT | NULL | Điểm tiêu chí: Phòng |
| diem_dich_vu | TINYINT | NULL | Điểm tiêu chí: Dịch vụ |
| diem_ve_sinh | TINYINT | NULL | Điểm tiêu chí: Vệ sinh |
| noi_dung | TEXT | NULL | Nội dung nhận xét |
| ngay_danh_gia | DATETIME | DEFAULT NOW() | Thời điểm gửi đánh giá |
| trang_thai | ENUM('Pending','Approved','Hidden') | DEFAULT 'Pending' | Quản lý có thể ẩn đánh giá không phù hợp |

### 7.3 Sơ đồ Quan hệ Giữa Các Bảng

| Bảng 1 | Quan hệ | Bảng 2 | Giải thích |
|--------|---------|--------|-----------|
| LOAI_PHONG | 1 – N | PHONG | Một loại phòng có nhiều phòng vật lý |
| KHACH_HANG | 1 – N | DAT_PHONG | Một khách có thể đặt nhiều lần |
| PHONG | 1 – N | DAT_PHONG | Một phòng có nhiều lượt đặt theo thời gian |
| NHAN_VIEN | 1 – N | DAT_PHONG | Một nhân viên xử lý nhiều booking |
| DAT_PHONG | 1 – 1 | HOA_DON | Mỗi booking có đúng một hóa đơn tổng |
| DAT_PHONG | 1 – N | SU_DUNG_DV | Một booking có thể phát sinh nhiều dịch vụ |
| DICH_VU | 1 – N | SU_DUNG_DV | Một dịch vụ xuất hiện trong nhiều booking |
| DAT_PHONG | 1 – 1 | DANH_GIA | Mỗi booking (đã CheckedOut) được đánh giá một lần |
| KHACH_HANG | 1 – N | DANH_GIA | Một khách có thể có nhiều đánh giá (nhiều lần ở) |

---

## 8. KIẾN TRÚC HỆ THỐNG

### 8.1 Kiến trúc Tổng thể

![Kiến trúc 3 tầng - Hệ thống Quản lý Khách sạn](system_architecture.png)

Hệ thống HRMS được xây dựng theo kiến trúc **3 tầng (3-Tier Architecture)**:

#### Tầng 1: Presentation Tier (Giao diện Người dùng)

| Client | Mục đích | Công nghệ |
|--------|---------|-----------|
| **Guest Portal** | Giao diện đặt phòng trực tuyến cho khách | Web App (React/Next.js) |
| **Reception System** | Giao diện làm việc của Lễ tân | Desktop Web App |
| **Manager Dashboard** | Bảng điều khiển và báo cáo cho Quản lý | Web App (Responsive) |
| **Admin Panel** | Quản trị hệ thống | Web App |

#### Tầng 2: Application Tier (Xử lý Nghiệp vụ)

Ba module độc lập cùng các dịch vụ hỗ trợ:

| Module/Service | Chức năng |
|---------------|-----------|
| **Booking Module** | Xử lý toàn bộ logic đặt phòng, check-in/out |
| **Service Module** | Quản lý danh mục và sử dụng dịch vụ |
| **Report Module** | Tổng hợp dữ liệu, tạo báo cáo |
| **Auth Service** | Xác thực, phân quyền, quản lý phiên đăng nhập |
| **Notification Service** | Gửi Email (SMTP) và SMS (Twilio/Esms) |
| **Payment Service** | Tích hợp VNPay, MoMo |

#### Tầng 3: Data Tier (Lưu trữ Dữ liệu)

| Thành phần | Công nghệ | Mục đích |
|-----------|-----------|---------|
| **Main Database** | MySQL 8.0 | Lưu trữ toàn bộ dữ liệu nghiệp vụ |
| **Cache Layer** | Redis | Cache session, kết quả tra cứu phổ biến |
| **File Storage** | MinIO/AWS S3 | Lưu trữ ảnh phòng, file hóa đơn PDF |

### 8.2 Luồng Giao tiếp

- **Frontend ↔ Backend:** RESTful API với JSON, bảo mật bằng JWT Bearer Token
- **Backend ↔ Database:** ORM (Sequelize/Hibernate)
- **Backend ↔ Payment Gateway:** HTTPS với chữ ký HMAC
- **Backend ↔ Notification:** Queue (RabbitMQ) để xử lý bất đồng bộ

---

## 9. SƠ ĐỒ LUỒNG NGHIỆP VỤ

### 9.1 Luồng Đặt phòng & Check-in (Activity Diagram)

![Sơ đồ Luồng Đặt phòng - Hệ thống Quản lý Khách sạn](booking_flow_diagram.png)

### 9.2 Vòng đời Trạng thái Booking

```
[Khách đặt online / Lễ tân tạo WalkIn]
        ↓
    [PENDING]  ←─── Chờ xác nhận / thanh toán (tối đa 15 phút online)
        ↓
  [CONFIRMED]  ←─── Đã xác nhận, email gửi đến khách
        ↓
  [CHECKED_IN] ←─── Khách đã nhận phòng, phòng chuyển OCCUPIED
        ↓
[CHECKED_OUT]  ←─── Khách trả phòng, hóa đơn xuất, phòng → CLEANING

Nhánh hủy:
[PENDING / CONFIRMED] → [CANCELLED] ←─── Khách/Lễ tân hủy
```

---

## 10. MA TRẬN PHÂN QUYỀN

| Chức năng | Khách hàng | Lễ tân | Quản lý | Admin |
|-----------|:---:|:---:|:---:|:---:|
| Tìm kiếm phòng | ✅ | ✅ | ✅ | ✅ |
| Đặt phòng online | ✅ | ❌ | ❌ | ❌ |
| Tạo booking WalkIn | ❌ | ✅ | ✅ | ✅ |
| Xem booking của mình | ✅ | ❌ | ❌ | ❌ |
| Xem tất cả booking | ❌ | ✅ | ✅ | ✅ |
| Thực hiện Check-in | ❌ | ✅ | ✅ | ❌ |
| Thực hiện Check-out | ❌ | ✅ | ✅ | ❌ |
| Hủy booking của mình | ✅ | ❌ | ❌ | ❌ |
| Hủy bất kỳ booking | ❌ | ✅ | ✅ | ✅ |
| Xem hóa đơn của mình | ✅ | ❌ | ❌ | ❌ |
| Xem tất cả hóa đơn | ❌ | ✅ | ✅ | ✅ |
| Đặt dịch vụ | ✅ | ✅ | ❌ | ❌ |
| Quản lý danh mục dịch vụ | ❌ | ❌ | ✅ | ✅ |
| Xem dashboard & báo cáo | ❌ | ❌ | ✅ | ✅ |
| Xuất báo cáo Excel/PDF | ❌ | ❌ | ✅ | ✅ |
| Quản lý tài khoản nhân viên | ❌ | ❌ | ❌ | ✅ |
| Cấu hình hệ thống | ❌ | ❌ | ❌ | ✅ |
| Xem Audit Log | ❌ | ❌ | ✅ (bộ phận mình) | ✅ |
| Xem đánh giá của mình | ✅ | ❌ | ❌ | ❌ |
| Duyệt/Ẩn đánh giá | ❌ | ❌ | ✅ | ✅ |

---

## 11. KẾ HOẠCH TRIỂN KHAI

### 11.1 Phân chia Giai đoạn (Phased Rollout)

| Giai đoạn | Thời gian | Nội dung |
|-----------|-----------|---------|
| **Phase 1 – Foundation** | Tháng 1–3 | Thiết lập hạ tầng, CSDL, Auth Service, Module Đặt phòng cơ bản, Check-in/out, Hóa đơn |
| **Phase 2 – Services** | Tháng 4–5 | Module Dịch vụ & Tiện ích đầy đủ, Tích hợp cổng thanh toán, Email/SMS tự động |
| **Phase 3 – Analytics** | Tháng 6–7 | Module Báo cáo & Dashboard, Xuất Excel/PDF, Audit Log |
| **Phase 4 – Optimization** | Tháng 8 | Kiểm thử tải, Tối ưu hiệu suất, UAT, Go-Live |
| **Phase 5 – Expansion** | Tháng 9+ | Tích hợp OTA, Mobile App, Các tính năng mở rộng |

### 11.2 Môi trường Triển khai

| Môi trường | Mục đích |
|-----------|---------|
| **Development** | Phát triển và test đơn vị của nhóm dev |
| **Staging** | UAT (User Acceptance Testing), demo cho khách hàng |
| **Production** | Môi trường sản phẩm thực tế |

---

## 12. PHÂN TÍCH RỦI RO

| # | Rủi ro | Mức độ | Xác suất | Biện pháp Giảm thiểu |
|---|--------|--------|----------|----------------------|
| R01 | **Overbooking** do race condition khi nhiều người đặt cùng phòng | Cao | Trung bình | Sử dụng database transaction + row-level locking; Unit test chuyên biệt cho trường hợp đồng thời |
| R02 | **Rò rỉ dữ liệu cá nhân** khách hàng | Cao | Thấp | Mã hóa AES-256, tuân thủ NĐ 13/2023, kiểm toán bảo mật định kỳ |
| R03 | **Giao dịch thanh toán thất bại** hoặc lỗi cổng thanh toán | Cao | Trung bình | Triển khai cơ chế retry, idempotency key, reconciliation hàng ngày |
| R04 | **Nhân viên lạm quyền** thay đổi hóa đơn | Trung bình | Thấp | Audit log đầy đủ, workflow phê duyệt cho sửa đổi hóa đơn |
| R05 | **Downtime hệ thống** vào giờ cao điểm (mùa du lịch) | Cao | Thấp | Load balancer, auto-scaling, bảo trì ngoài giờ cao điểm |
| R06 | **Người dùng chống chịu** thay đổi từ hệ thống cũ | Trung bình | Cao | Đào tạo nhân viên kỹ lưỡng, giai đoạn chạy song song 2 hệ thống, tài liệu hướng dẫn trực quan |

---

## PHỤ LỤC

### A. Danh sách Từ viết tắt

| Viết tắt | Nghĩa đầy đủ |
|----------|-------------|
| SRS | Software Requirements Specification |
| HRMS | Hotel & Resort Management System |
| UC | Use Case |
| FR | Functional Requirement |
| RBAC | Role-Based Access Control |
| OTA | Online Travel Agency |
| PCI DSS | Payment Card Industry Data Security Standard |
| RTO | Recovery Time Objective |
| UAT | User Acceptance Testing |
| NPS | Net Promoter Score |

### B. Phiên bản Tài liệu

| Phiên bản | Ngày | Người thực hiện | Nội dung thay đổi |
|-----------|------|-----------------|-------------------|
| 0.1 | 01/07/2026 | System Analysis Team | Phác thảo ban đầu |
| 0.5 | 02/07/2026 | System Analysis Team | Hoàn thiện Use Cases và ERD |
| 1.0 | 03/07/2026 | System Analysis Team | Tài liệu hoàn chỉnh, sẵn sàng review |

---

*Tài liệu này được soạn thảo bởi nhóm IT Consulting & System Analysis. Mọi thắc mắc xin liên hệ trưởng dự án.*
