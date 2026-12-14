# Project ATWOM - Hệ thống quản lý thư viện

Project ATWOM là ứng dụng quản lý thư viện gồm trang dành cho người dùng và trang quản trị. Hệ thống hỗ trợ tìm kiếm sách, đăng ký tài khoản, đăng nhập, quản lý giỏ sách, đăng ký mượn sách, theo dõi đơn mượn, đánh giá và quản lý thông tin thư viện.

## Tính năng

### Trang người dùng

- Đăng ký, đăng nhập, quên mật khẩu và đổi mật khẩu
- Tìm kiếm và xem chi tiết sách
- Xem sách theo danh mục
- Thêm sách vào giỏ và danh sách yêu thích
- Tạo và theo dõi đơn mượn/trả sách
- Gửi đánh giá, bình luận và liên hệ thư viện
- Xem thông tin giới thiệu và banner

### Trang quản trị

- Quản lý sách, danh mục và tác giả
- Quản lý sinh viên/người dùng
- Quản lý đơn mượn, trả sách và tiền phạt
- Quản lý banner, liên hệ, giới thiệu và thông báo
- Quản lý đánh giá
- Xem thống kê lượt mượn sách

## Công nghệ sử dụng

| Thành phần | Công nghệ |
| --- | --- |
| Backend | Java 21, Spring Boot 3, Spring Security, Spring Data JPA |
| Cơ sở dữ liệu | MariaDB/MySQL |
| Xác thực | JWT |
| Frontend người dùng | React 18, TypeScript, Redux Toolkit, Bootstrap |
| Frontend quản trị | React 18, TypeScript, Redux Toolkit, PrimeReact, Chart.js |
| API tài liệu | RESTful API |
| Build backend | Maven |

## Cấu trúc thư mục

```text
project_atwom/
├── BackEnd/
│   └── atwom_proj/       # Spring Boot REST API
└── FrontEnd/
    ├── client/           # Giao diện người dùng
    └── admin/            # Giao diện quản trị
```

## Yêu cầu môi trường

- Java 21
- Maven hoặc Maven Wrapper
- Node.js và npm
- MariaDB hoặc MySQL

## Cấu hình cơ sở dữ liệu

Backend mặc định chạy ở cổng `8196`. Cấu hình môi trường development tại:

```text
BackEnd/atwom_proj/src/main/resources/application-dev.properties
```

Cập nhật các thông tin sau theo máy hoặc server của bạn:

```properties
spring.datasource.url=jdbc:mariadb://localhost:3306/ten_database
spring.datasource.username=ten_dang_nhap
spring.datasource.password=mat_khau
spring.datasource.driver-class-name=org.mariadb.jdbc.Driver

spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=dia_chi_email
spring.mail.password=mat_khau_ung_dung

file.upload-dir=/duong-dan-luu-file/
```

Không lưu mật khẩu, JWT secret hoặc thông tin email thật trực tiếp trong mã nguồn. Nên dùng biến môi trường hoặc file cấu hình không được commit.

## Cài đặt và chạy dự án

### 1. Backend

```bash
cd BackEnd/atwom_proj
./mvnw spring-boot:run
```

Trên Windows có thể dùng:

```powershell
mvnw.cmd spring-boot:run
```

API chạy mặc định tại `http://localhost:8196`.

### 2. Trang người dùng

```bash
cd FrontEnd/client
npm install
npm start
```

Trang người dùng mặc định chạy tại `http://localhost:3333`.

### 3. Trang quản trị

```bash
cd FrontEnd/admin
npm install
npm start
```

Trang quản trị mặc định chạy tại `http://localhost:3000`.

Các script frontend hiện dùng cú pháp lệnh Windows trong một số môi trường. Nếu chạy trên Linux/macOS và lệnh `npm start` không nhận cổng cấu hình, chạy trực tiếp:

```bash
PORT=3333 npx react-scripts start  # frontend người dùng
PORT=3000 npx react-scripts start  # frontend quản trị
```

## Cấu hình môi trường frontend

Mỗi ứng dụng frontend có file `.env.development` và `.env.production`.

### Frontend người dùng

```env
REACT_APP_API_URL=http://localhost:8196
REACT_APP_AUTH_URL=http://localhost:3333
```

### Frontend quản trị

```env
REACT_APP_API_URL=http://localhost:8196
REACT_APP_ADMIN_URL=http://localhost:3000
```

Khi triển khai, thay các giá trị trên bằng domain backend và frontend thực tế.

## Build production

Backend:

```bash
cd BackEnd/atwom_proj
./mvnw clean package
```

Frontend người dùng:

```bash
cd FrontEnd/client
npm run build
```

Frontend quản trị:

```bash
cd FrontEnd/admin
npm run build
```

Kết quả build frontend nằm trong thư mục `build/`.
