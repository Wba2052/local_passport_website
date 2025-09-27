# Local Passport Website

Dự án này minh họa cơ chế xác thực người dùng bằng **Passport Local Strategy trong Node.js kết hợp với giao diện website.**
Ứng dụng hỗ trợ: **đăng ký, đăng nhập, truy cập trang cá nhân (profile) và đăng xuất.**
Thông tin session được lưu qua cookie trong MongoDB.

**Mã nguồn do giảng viên cung cấp.**  
**Nhiệm vụ chính: khởi chạy server và kiểm thử các API bằng **Postman**.**

---

## 1. Cài đặt môi trường

Cài đặt các thư viện cần thiết:

```bash
npm install
```

---

## 2. Chạy chương trình

Chạy chương trình:

```bash
node app.js
```

Chương trình mặc định chạy tại: http://localhost:3000

---

## 3. Test chức năng trên website

### 3.1. Đăng ký tài khoản (Register)

- **URL**: http://localhost:3000/login
- Nhập username và password → Submit.

- **Kết quả mong đợi sau khi test**:

  - Website sẽ tự động chuyển sang trang Register có địa chỉ là http://localhost:3000/login
  - MongoDB collection `users` có thêm user mới
    ![1](public/results/img1.png)
    ![2](public/results/img2.png)
    ![3](public/results/img3.png)

---

### 3.2. Đăng nhập tài khoản(Login)

- **URL**: http://localhost:3000/login
- Nhập username và password đã đăng kí trước đó → Submit.
- **Kết quả mong đợi**:

  - **Nếu username và password đúng**: Website sẽ tự động chuyển sang trang profile có địa chỉ là http://localhost:3000/profile với nội dung **Welcome + `usename`**
  - **Nếu nhập username và password sai:** sẽ trả lại giao diện website http://localhost:3000/login để nhập lại username và password đúng
    - Hình ảnh minh họa kết quả sau khi test:
      **NHẬP ĐÚNG USERNAME VÀ PASSWORD**
      ![4](public/results/img4.png)
      **NHẬP SAI USERNAME VÀ PASSWORD**
      ![5](public/results/img5.png)

---

### 3.3. Trang cá nhân (Profile)

- **URL**: http://localhost:3000/profile
- **Yêu cầu**: đã login thành công, cookie còn hợp lệ
- **Kết quả mong đợi**:

  - Hiển thị: `Welcome + <username>!`
    ![6](public/results/img4.png)

---

### 3.4. Đăng xuất (Logout)

- **URL**: http://localhost:3000/logout

- **Kết quả mong đợi**:
  - Website trở về trang `/login`
  - Cookie bị xóa khỏi trình duyệt
    ![7](public/results/img6.png)

---
