token_auth
# Token Authentication

Dự án này sử dụng **JWT (JSON Web Token)** để xác thực người dùng trong Node.js. Người dùng đăng nhập sẽ nhận được token để truy cập tài nguyên bảo mật.

---

## Cách chạy
```bash
cd token_auth
npm install
node app.js    # hoặc node server.js


Server chạy tại http://localhost:3000

Test bằng Postman
1. Register

Method: POST

URL: http://localhost:3000/api/auth/register

Body (JSON):

{
  "username": "admin",
  "password": "12345",
  "email": "abc@gmail.com"
}

2. Login

Method: POST

URL: http://localhost:3000/api/auth/login

Body (JSON):

{
  "username": "admin",
  "password": "12345"
}


Response: trả về token

3. Profile (yêu cầu token)

Method: GET

URL: http://localhost:3000/api/profile

Headers:

Authorization: Bearer <token>

4. Token Expiry

Có thể chỉnh code trong phần generate token, ví dụ:

jwt.sign(payload, "secretKey", { expiresIn: "60s" })


→ token sẽ hết hạn sau 60 giây.

5. Database

Mở MongoDB Compass

Database: tokenAuth (tuỳ config)

Collection: users

Kiểm tra user đã được lưu với password hash