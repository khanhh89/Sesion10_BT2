# Bài 2: Tối Ưu Hóa Prompt Đặc Tả Yêu Cầu Chức Năng

## 1. Prompt Tối Ưu

```text
**[Vai trò - Role]**
Đóng vai là một Business Analyst / Chuyên viên phân tích hệ thống dày dặn kinh nghiệm.

**[Mục tiêu - Goal]**
Hãy viết một tài liệu Yêu cầu chức năng (Functional Requirements) chi tiết và chuẩn mực cho module "Đăng nhập" (Authentication) của dự án Shop AI.

**[Ngữ cảnh - Context]**
Hệ thống Shop AI áp dụng tiêu chuẩn bảo mật JWT (JSON Web Token) để quản lý xác thực và phân quyền RBAC (Role-Based Access Control) để kiểm soát quyền hạn sau khi người dùng đăng nhập thành công.

**[Ràng buộc - Constraints]**
Tài liệu của bạn phải bao quát toàn bộ logic nghiệp vụ, tuyệt đối không được bỏ sót việc đặc tả cách hệ thống xử lý 3 trường hợp ngoại lệ (Edge Cases) bắt buộc dưới đây:
1. Người dùng nhập sai mật khẩu quá 5 lần.
2. Token JWT hết hạn (expired) trong lúc phiên làm việc đang diễn ra.
3. Tài khoản người dùng đang ở trạng thái khóa (Inactive) nhưng cố tình thực hiện đăng nhập.

**[Định dạng - Format]**
Trình bày dưới định dạng Markdown chuyên nghiệp. Cấu trúc tài liệu cần có tối thiểu các phần sau:
- Tên chức năng & Mô tả ngắn.
- Điều kiện tiên quyết (Pre-conditions).
- Luồng xử lý chính (Main Flow / Happy Path).
- Luồng ngoại lệ và Xử lý biên (Exception Flows & Edge Cases) - tập trung xử lý 3 ràng buộc đã nêu.
- Hậu điều kiện (Post-conditions) bao gồm việc sinh JWT và nạp dữ liệu phân quyền RBAC.
```

---

## 2. Tài liệu Functional Requirements do AI sinh ra (Dựa trên Prompt tối ưu)

```markdown
# Functional Requirements: Module Đăng Nhập (Authentication) - Shop AI

## 1. Tổng quan (Overview)
- **Tên chức năng:** Xác thực và Đăng nhập người dùng (User Authentication & Login).
- **Mục đích:** Đảm bảo chỉ những người dùng hợp lệ mới có thể truy cập vào hệ thống Shop AI. Hệ thống sẽ sinh JWT token và áp dụng phân quyền RBAC cho người dùng sau khi xác thực thành công.

## 2. Điều kiện tiên quyết (Pre-conditions)
- Dịch vụ xác thực (Authentication Service) và Cơ sở dữ liệu đang hoạt động.
- Người dùng đã có tài khoản được khởi tạo trong hệ thống.
- Client (Web/App) kết nối thành công tới máy chủ qua giao thức HTTPS.

## 3. Luồng xử lý chính (Main Flow / Happy Path)
1. Người dùng truy cập màn hình Đăng nhập và nhập thông tin `Tên đăng nhập / Email` và `Mật khẩu`.
2. Hệ thống kiểm tra định dạng dữ liệu đầu vào.
3. Hệ thống truy vấn CSDL để tìm tài khoản tương ứng.
4. Hệ thống kiểm tra trạng thái tài khoản (phải đang là Active).
5. Hệ thống mã hóa mật khẩu đầu vào và so khớp với mật khẩu lưu trong CSDL.
6. Xác thực thành công:
   - Hệ thống tạo một JSON Web Token (JWT) chứa thông tin định danh (User ID) và thông tin vai trò RBAC (Roles/Permissions).
   - Hệ thống trả về mã trạng thái HTTP `200 OK` cùng payload chứa Access Token, Refresh Token (nếu có), và thông tin cơ bản của người dùng.
7. Client lưu trữ token và điều hướng người dùng tới trang chủ.

## 4. Luồng ngoại lệ & Xử lý biên (Exception Flows & Edge Cases)

### 4.1. Ngoại lệ 1: Nhập sai mật khẩu quá 5 lần
- **Kích hoạt:** Ở Bước 5 của luồng chính, nếu hệ thống phát hiện mật khẩu không khớp.
- **Xử lý:** 
  - Hệ thống tăng bộ đếm số lần đăng nhập thất bại của tài khoản.
  - Nếu số lần sai `< 5`: Trả về thông báo lỗi `Tài khoản hoặc mật khẩu không chính xác` (Không tiết lộ chính xác là sai mật khẩu) cùng mã HTTP `401 Unauthorized`.
  - Nếu số lần sai đạt **lần thứ 5**: 
    - Hệ thống ngay lập tức khóa chức năng đăng nhập của tài khoản này (Tạm khóa IP hoặc Khóa tài khoản trong thời gian quy định, ví dụ 30 phút).
    - Trả về mã HTTP `429 Too Many Requests` hoặc `403 Forbidden` cùng thông báo: `Tài khoản đã bị tạm khóa do nhập sai mật khẩu quá 5 lần. Vui lòng thử lại sau 30 phút hoặc liên hệ CSKH.`
    - Ghi log bảo mật cảnh báo Brute-force attack.

### 4.2. Ngoại lệ 2: Token JWT hết hạn trong phiên làm việc
- **Kích hoạt:** Khi người dùng đang thao tác trên hệ thống và gửi request tới một endpoint có yêu cầu xác thực nhưng Access Token đã hết hạn (expired).
- **Xử lý:**
  - Security Filter của hệ thống bắt lấy JWT và phát hiện token đã quá hạn.
  - Hệ thống từ chối request hiện tại và trả về mã HTTP `401 Unauthorized` kèm mã lỗi nội bộ `TOKEN_EXPIRED`.
  - (Luồng trên Client): Client bắt được mã lỗi này, tự động sử dụng Refresh Token (nếu được cấu hình) để gọi API `/refresh-token` cấp lại Access Token mới.
  - Nếu Refresh Token cũng hết hạn hoặc không hợp lệ: Client tự động xóa phiên làm việc hiện tại, hiển thị thông báo `Phiên đăng nhập đã hết hạn` và điều hướng người dùng quay lại màn hình Đăng nhập.

### 4.3. Ngoại lệ 3: Tài khoản ở trạng thái khóa (Inactive) cố tình đăng nhập
- **Kích hoạt:** Ở Bước 4 của luồng chính, hệ thống phát hiện cờ trạng thái tài khoản không hợp lệ (Inactive, Banned, Suspended).
- **Xử lý:**
  - Dừng luồng xác thực ngay lập tức (không tiến hành so khớp mật khẩu để tiết kiệm tài nguyên).
  - Hệ thống trả về mã HTTP `403 Forbidden`.
  - Hiển thị thông báo chi tiết: `Tài khoản của bạn hiện đang bị khóa. Vui lòng liên hệ quản trị viên để biết thêm chi tiết.`
  - Ghi log sự kiện cố gắng truy cập trái phép từ tài khoản bị khóa.

## 5. Hậu điều kiện (Post-conditions)
- **Thành công:** Phiên bản JWT hợp lệ được cấp phát, chứa chính xác các claim về Role (ví dụ: `ROLE_CUSTOMER`, `ROLE_ADMIN`) để hệ thống sẵn sàng xử lý phân quyền cho các request tiếp theo.
- **Thất bại:** Hệ thống không cấp JWT, trạng thái của người dùng vẫn là khách (Guest), và log hệ thống ghi nhận các dấu hiệu bất thường (nếu có).
```
