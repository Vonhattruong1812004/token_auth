# token_auth

Đây là project thực hành xác thực người dùng bằng JWT (token) trên Node.js.

---

## Hướng dẫn test với POSTMAN

1. **Đăng ký tài khoản**
   - Method: POST
   - URL: `http://localhost:3000/api/auth/register`
   - Body: Chọn raw, kiểu JSON
     ```json
     {
       "username": "vnt",
       "email": "vnt@gmail.com",
       "password": "181"
     }
     ```
   - Nhấn Send để đăng ký.
   - Nếu thành công trả về: `{ "message": "User registered successfully!" }`

2. **Đăng nhập**
   - Method: POST
   - URL: `http://localhost:3000/api/auth/login`
   - Body: Chọn raw, kiểu JSON
     ```json
     {
       "email": "vnt@gmail.com",
       "password": "181"
     }
     ```
   - Nhấn Send để đăng nhập.
   - Nếu đúng sẽ trả về: `{ "token": "..." }`
   - **Copy token** để dùng bước tiếp theo.

3. **Truy cập profile với token**
   - Method: GET
   - URL: `http://localhost:3000/api/auth/profile`
   - Thêm header:
     - Key: `Authorization`
     - Value: `Bearer <token_vừa_nhận>`
   - Nhấn Send.
   - Nếu token còn hạn sẽ trả về thông tin user.

4. **Test token hết hạn**
   - Sau khi đăng nhập nhận token, đợi hơn 10 giây (token hết hạn).
   - Gửi lại request GET `/api/auth/profile` với token cũ.
   - Kết quả trả về: `{ "error": "Token expired" }`

---

## Ảnh kết quả test

### Đăng ký tài khoản
![register](public/results/register.png)

### Đăng nhập
![login](public/results/login.png)

### Truy cập profile với token hợp lệ
![profile_with_token](public/results/profile_with_token.png)

### Token hết hạn
![token_expired](public/results/token_expired.png)