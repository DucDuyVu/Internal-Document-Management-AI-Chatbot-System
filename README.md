# DocuMind — Hệ thống Quản lý Tài liệu Nội bộ & AI Chatbot (IDMS)

![Java](https://img.shields.io/badge/Java-21-orange?style=flat-square&logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.5-brightgreen?style=flat-square&logo=springboot)
![Spring Security](https://img.shields.io/badge/Spring%20Security-6-green?style=flat-square&logo=springsecurity)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16%20%2B%20pgvector-blue?style=flat-square&logo=postgresql)
![MinIO](https://img.shields.io/badge/Storage-MinIO-C72E49?style=flat-square&logo=minio)
![Apache PDFBox](https://img.shields.io/badge/PDF-Apache%20PDFBox%203-red?style=flat-square)

**DocuMind (IDMS)** là hệ thống quản lý tài liệu nội bộ doanh nghiệp tích hợp AI Chatbot theo kiến trúc **RAG (Retrieval-Augmented Generation)**. Hệ thống hỗ trợ phân quyền 3 vai trò (`ADMIN`, `MANAGER`, `USER`), quy trình phê duyệt tài liệu 2 cấp, chia sẻ/thu hồi quyền theo phòng ban, ký duyệt PDF điện tử, lưu trữ đối tượng với MinIO, ghi nhật ký hoạt động bất đồng bộ (Audit Log), dashboard thống kê trực quan và hỏi đáp tài liệu bằng AI có trích dẫn nguồn.

---

## Tổng quan Kiến trúc

```mermaid
flowchart LR
    Client["Giao diện Web\n(Thymeleaf, Tailwind CSS, JS, Chart.js)"]

    subgraph Backend["Spring Boot 3.2 Backend (Java 21)"]
        Security["Spring Security 6\n(Stateless JWT + RBAC Filter)"]
        Core["Core Services\n(Auth/OTP, Users, Departments,\nPhê duyệt, Phân quyền, Ký PDF)"]
        Async["Xử lý Bất đồng bộ & Sự kiện\n(@EventListener, @Async Audit Log,\nThông báo, Cleanup Scheduler)"]
        SearchDash["Tìm kiếm & Thống kê\n(Global/Vector Search,\nDashboard theo vai trò, Báo cáo AI)"]
        RAG["RAG Pipeline\n(PDFBox Parser, Chunking,\nGemini Embedding & Retrieval)"]
    end

    PG[("PostgreSQL 16\n+ pgvector")]
    MinIO[("MinIO\nObject Storage")]
    Gemini["Google Gemini API"]
    SMTP["SMTP Mail Server\n(JavaMail OTP)"]

    Client --> Security
    Security --> Core
    Security --> SearchDash
    Security --> RAG
    Core --> Async
    Core --> PG
    Core --> MinIO
    Core --> SMTP
    Async --> PG
    SearchDash --> PG
    SearchDash --> Gemini
    RAG --> PG
    RAG --> MinIO
    RAG --> Gemini
```

---

## Tính năng Chính

### 1. Xác thực, Bảo mật & Phân quyền RBAC 3 vai trò
- **Xác thực JWT Stateless:** Cấp cặp **Access Token** và **Refresh Token**, lưu phiên đăng nhập trong PostgreSQL (`user_sessions`) để hỗ trợ thu hồi phiên khi đăng xuất hoặc đổi mật khẩu.
- **Phân quyền RBAC 3 vai trò:** `ADMIN`, `MANAGER`, `USER` được kiểm soát chặt chẽ qua Spring Security, `@PreAuthorize` và giới hạn phạm vi dữ liệu theo phòng ban.
- **Quên mật khẩu qua Email OTP:** Sinh mã OTP 6 chữ số bằng `SecureRandom`, mã hóa **BCrypt** trước khi lưu DB, giới hạn thời gian gửi lại (cooldown), chống brute-force bằng `@Transactional(propagation = Propagation.REQUIRES_NEW)`, cấp JWT Reset Token ngắn hạn và tự động thu hồi toàn bộ phiên đăng nhập cũ sau khi đặt lại mật khẩu.

### 2. Quản trị Người dùng, Phòng ban & Hồ sơ Cá nhân
- CRUD đầy đủ hỗ trợ **xóa mềm (`deleted_at`)** cho người dùng và phòng ban.
- Khóa/mở khóa tài khoản, điều chuyển phòng ban và quản lý nhân sự theo phạm vi phòng ban của Manager (Manager chỉ thao tác được trên tài khoản `USER` thuộc phòng ban mình).
- Tìm kiếm, lọc đa điều kiện và phân trang (`Pageable`) bằng custom **JPQL queries**.
- Cập nhật hồ sơ, đổi mật khẩu, tải lên ảnh đại diện và ảnh chữ ký cá nhân.

### 3. Quản trị Tài liệu, Lưu trữ MinIO & Ký duyệt PDF Điện tử
- **Luồng phê duyệt 2 cấp:**
  - Manager duyệt hoặc từ chối tài liệu đang chờ (`PENDING`) thuộc phòng ban của mình.
  - Admin có quyền **duyệt khẩn cấp** (bắt buộc nhập lý do và ghi Audit Log) và **thử lại (`retry`)** các tài liệu xử lý AI bị lỗi.
  - Tài liệu sau khi duyệt tự động kích hoạt pipeline xử lý AI chạy nền.
- **Chia sẻ & Thu hồi quyền theo phòng ban:** Chia sẻ tài liệu đã duyệt & hoàn tất xử lý cho từng phòng ban hoặc toàn công ty; thu hồi quyền bằng soft-delete (`revoked_at`). Quyền hiển thị được kiểm tra trực tiếp ở tầng truy vấn bằng JPQL `EXISTS`.
- **Lưu trữ MinIO Object Storage:** Upload, ghi đè và stream file tải xuống hoặc xem trực tiếp trên trình duyệt với header `Content-Disposition` hỗ trợ UTF-8.
- **Ký duyệt PDF điện tử (Apache PDFBox 3):** Hỗ trợ đóng dấu chữ ký theo tọa độ `(x, y, pageNumber)` hoặc tự động thêm trang ký A4 mới, nhúng font Unicode tiếng Việt (`Roboto`), chèn ảnh chữ ký (vẽ trực tiếp qua HTML5 Canvas hoặc tải ảnh lên) kèm họ tên, chức danh, thời gian ký và ghi đè file đã ký lên MinIO.

### 4. Audit Log Bất đồng bộ & Hệ thống Thông báo
- **Event-Driven Audit Logging:** Sử dụng Spring `ApplicationEventPublisher`, `@EventListener` và `@Async` để ghi nhật ký hoạt động (đăng nhập, tìm kiếm, duyệt, chia sẻ, thu hồi, xóa tài liệu...) kèm metadata JSON mà không chặn luồng xử lý chính.
- **Hệ thống Thông báo Nội bộ:** Tự động gửi thông báo phân luồng theo vai trò và phòng ban (Admin, Manager, nhân viên), hỗ trợ xem thông báo chưa đọc, lịch sử thông báo và đánh dấu đã đọc.

### 5. Tìm kiếm, Dashboard Thống kê & AI Chatbot (RAG)
- **Tìm kiếm Toàn cục & Tìm kiếm Ngữ nghĩa:** Tìm đồng thời tài liệu (tuân thủ phân quyền) và nhân sự; hỗ trợ tìm kiếm ngữ nghĩa theo vector trên `pgvector` với bộ lọc ngưỡng khoảng cách.
- **Dashboard & Báo cáo Theo vai trò:** Biểu đồ **Chart.js** hiển thị tỷ lệ duyệt, thời gian xử lý trung bình, xu hướng 7 ngày, thống kê theo phòng ban (có bộ lọc ngày/phòng ban), dung lượng lưu trữ, lượng token AI và tích hợp **Gemini API** tạo báo cáo phân tích quản trị.
- **AI Chatbot (RAG):** Trích xuất nội dung PDF, chia đoạn (chunking), tạo vector embedding qua Gemini, truy vấn tương đồng trên `pgvector` theo phạm vi phòng ban, trả lời kèm trích dẫn nguồn và lưu lịch sử nhiều phiên chat.

---

## Công nghệ Sử dụng

| Thành phần | Công nghệ |
| :--- | :--- |
| **Backend** | Java 21, Spring Boot 3.2.5, Spring MVC, Spring Security 6, Spring Data JPA (Hibernate), Bean Validation |
| **Bảo mật & Xác thực** | JJWT (`0.12.6`), BCrypt, Stateless JWT (Access / Refresh / Reset Token), JavaMail SMTP (OTP) |
| **Cơ sở dữ liệu & Vector** | PostgreSQL 16, `pgvector` (`0.1.6`) |
| **Lưu trữ File & PDF** | MinIO (`8.5.10`), Apache PDFBox (`3.0.2`) |
| **AI & Rate Limiting** | Google Gemini API (Embedding & Chat), Google Guava (`RateLimiter`) |
| **Frontend** | Thymeleaf + Layout Dialect, Tailwind CSS, Vanilla JavaScript, Chart.js, Marked.js, DOMPurify |
| **Build & Hạ tầng** | Maven, Docker & Docker Compose, Lombok, ModelMapper |

---

## Cấu trúc Thư mục

```text
idms/
├── docker-compose.yml              # Container PostgreSQL (pgvector) & MinIO
├── pom.xml                         # Cấu hình Maven & dependencies (Java 21)
├── schema.sql                      # Schema CSDL, extension pgvector & indexes
└── src/main/
    ├── java/com/
    │   ├── event/                  # Đối tượng sự kiện AuditEvent
    │   └── javaweb/
    │       ├── config/             # SecurityConfig, MinioConfig, WebMvcConfig, ModelMapperConfig
    │       ├── controller/         # REST API & Thymeleaf View Controllers (19 controllers)
    │       ├── dto/                # Request & Response DTOs (auth, chat, document, search, reports)
    │       ├── entity/             # JPA Entities & Enums (DocumentStatus, ApprovalStatus, ActionType)
    │       ├── exception/          # Custom Exceptions & GlobalExceptionHandler
    │       ├── rag/                # RAG Pipeline (parser, chunking, embedding, retrieval, prompt, chat)
    │       ├── repository/         # Spring Data JPA Repositories & custom JPQL/pgvector queries
    │       ├── scheduler/          # Background Scheduler dọn dẹp tài liệu
    │       ├── security/           # JwtAuthenticationFilter, CustomUserDetails, EntryPoint
    │       ├── service/            # Service Interfaces & Implementations
    │       └── utils/              # Custom Hibernate VectorType & tiện ích vector
    └── resources/
        ├── application.properties  # File cấu hình ứng dụng
        ├── fonts/                  # Font Unicode Roboto (.ttf) cho ký duyệt PDF tiếng Việt
        ├── static/                 # CSS, JS (auth auto-refresh wrapper, dashboards, chat), hình ảnh
        └── templates/              # Layout & giao diện Thymeleaf theo vai trò (admin, manager, user)
```

---

## Thiết kế Cơ sở dữ liệu

Khởi tạo qua file [`schema.sql`](schema.sql) với extension `vector`:

- **Tài khoản & Bảo mật:** `departments`, `users`, `user_sessions`, `password_reset_tokens`
- **Tài liệu & Phân quyền:** `document`, `document_permissions`, `document_chunks` *(lưu vector embedding)*
- **Chat AI:** `chat_sessions`, `chat_message`, `message_file_refs`
- **Giám sát & Thông báo:** `activity_logs`, `notifications`

---

## Tổng quan REST API

| Phân hệ | Đường dẫn gốc | Chức năng chính |
| :--- | :--- | :--- |
| **Xác thực** | `/api/auth` | Đăng nhập, Đăng ký, Đăng xuất, Refresh Token, Quên mật khẩu, Xác thực OTP, Đặt lại mật khẩu |
| **Hồ sơ cá nhân** | `/api/users`, `/api/user` | Xem/Cập nhật hồ sơ, Đổi mật khẩu, Upload Avatar & Chữ ký, Chi tiết hồ sơ |
| **Admin — User & Phòng ban** | `/api/admin/users`, `/api/admin/departments` | CRUD (xóa mềm), Khóa/Mở khóa tài khoản, Điều chuyển phòng ban, Tìm kiếm & phân trang |
| **Manager — Nhân sự** | `/api/manager/users` | Quản lý `USER` trong phạm vi phòng ban của Manager (CRUD, Khóa/Mở khóa) |
| **Tài liệu & Chia sẻ** | `/api/documents` | Upload, Kiểm tra trạng thái xử lý, Xem/Tải file stream, Xóa mềm, Chia sẻ/Thu hồi quyền |
| **Luồng Phê duyệt** | `/api/manager/documents`, `/api/admin/documents` | Hàng chờ duyệt, Duyệt (+ Ký PDF), Từ chối, Admin duyệt khẩn cấp, Thử lại job AI lỗi |
| **Tìm kiếm** | `/api/search` | Tìm kiếm toàn cục theo quyền truy cập (Tài liệu & Nhân sự), Tìm kiếm ngữ nghĩa (`/ai`) |
| **Dashboard & Báo cáo** | `/api/dashboard`, `/api/admin/reports`, `/api/manager/reports` | Chỉ số KPI, Xu hướng 7 ngày, Thống kê theo phòng ban, Phân tích báo cáo bằng AI |
| **Nhật ký & Thông báo** | `/api/activity-logs`, `/api/notifications` | Audit Log theo User/Phòng ban/Hệ thống, Thông báo chưa đọc/Tất cả, Đánh dấu đã đọc |
| **AI Chat** | `/api/chat`, `/api/admin/chat-sessions` | Hỏi đáp RAG, Tạo/Danh sách/Đổi tên/Xóa phiên chat, Lịch sử hội thoại |

---

## Hướng dẫn Cài đặt & Chạy Local

### Yêu cầu môi trường

- **Java 21** (JDK 21)
- **Maven 3.9+**
- **Docker & Docker Compose**
- **Google Gemini API Key** (cho RAG embedding, AI chat và phân tích báo cáo)
- **Tài khoản SMTP** (ví dụ: Gmail App Password để gửi email OTP)

### Bước 1: Clone repository

```bash
git clone https://github.com/DucDuyVu/Internal-Document-Management-AI-Chatbot-System.git
cd Internal-Document-Management-AI-Chatbot-System
```

### Bước 2: Khởi chạy PostgreSQL (`pgvector`) và MinIO

```bash
docker compose up -d
```

Sau khi chạy xong:
- **PostgreSQL 16 + pgvector:** `localhost:5432` (database: `idms`)
- **MinIO API:** `http://localhost:9000` | **MinIO Console:** `http://localhost:9001`

### Bước 3: Khởi tạo Schema Database

```bash
docker exec -i idms-postgres psql -U postgres -d idms < schema.sql
```

### Bước 4: Cấu hình `application.properties`

Chỉnh sửa file `src/main/resources/application.properties` với thông tin cấu hình của bạn *(không commit mật khẩu/API key thật lên Git)*:

```properties
server.port=8080

# PostgreSQL
spring.datasource.url=jdbc:postgresql://localhost:5432/idms
spring.datasource.username=postgres
spring.datasource.password=<mat-khau-db>
spring.jpa.hibernate.ddl-auto=update

# JWT
jwt.secret=<khoa-bi-mat-256-bit>
jwt.access-token-expired=15m
jwt.refresh-token-expired=7d
jwt.reset-password-token-expired=10m

# OTP
otp.max-failed-attempts=5
otp.expiry-minutes=5
otp.resend-cooldown-seconds=60
otp.length=6

# Email SMTP (OTP)
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=<email-cua-ban>
spring.mail.password=<app-password>
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true

# MinIO Object Storage
minio.endpoint=http://localhost:9000
minio.access-key=admin
minio.secret-key=<minio-secret-key>
minio.bucket-name=idms-storage

# Google Gemini API & RAG
gemini.api.key=<gemini-api-key>
gemini.api.embedding-url=https://generativelanguage.googleapis.com/v1beta/models/gemini-embedding-001:embedContent
gemini.api.chat-url=https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent
rag.search.top-k=5
rag.search.threshold=0.5
rag.prompt.chunk-max-length=1500
```

### Bước 5: Build & Chạy ứng dụng

```bash
mvn spring-boot:run
```

Truy cập hệ thống tại:
- **Ứng dụng Web:** `http://localhost:8080`
- **MinIO Console:** `http://localhost:9001`

---

## Thành viên & Phân công

| Thành viên | Vai trò & Đóng góp chính |
| :--- | :--- |
| **Vũ Đức Duy** (`DucDuyVu`) | **Core Backend & Multi-Role Dashboard:** Khởi tạo dự án, Spring Security 6 + JWT (Access/Refresh Token & thu hồi phiên trong DB), Quên mật khẩu qua Email OTP (`REQUIRES_NEW`), phân quyền RBAC 3 vai trò, CRUD User/Phòng ban/Hồ sơ, Luồng phê duyệt tài liệu 2 cấp & Chia sẻ/Thu hồi quyền theo phòng ban, tích hợp MinIO, Ký duyệt PDF điện tử (Apache PDFBox), Audit Log bất đồng bộ (`@EventListener`, `@Async`), Hệ thống Thông báo, Tìm kiếm toàn cục & ngữ nghĩa, Dashboard thống kê (Chart.js), Phân tích báo cáo AI và giao diện đa vai trò. |
| **Kim Nguyễn Thái Trường** (`kimnguyenthaitruong`) | **RAG AI Pipeline & Chat UI:** Xây dựng pipeline xử lý tài liệu (parse PDF, fixed-size chunking, Gemini Embedding, lưu trữ & truy vấn vector trên `pgvector`), dịch vụ Gemini RAG Chat & xây dựng prompt, Quản lý phiên chat & lịch sử hội thoại, Giao diện Chat kiểu NotebookLM kèm xem PDF trực tiếp & trích dẫn trang, cấu hình Docker Compose. |
