# Finance Tracking App

Ứng dụng theo dõi tài chính xây dựng bằng Node.js, Express, EJS và MongoDB. Giao diện server-rendered dùng EJS; dữ liệu được truy cập qua Mongoose.

## Yêu cầu

- Node.js và npm
- MongoDB đang chạy

## Cài đặt và chạy

```bash
npm install
```

Tạo file `.env` ở thư mục gốc và cấu hình kết nối MongoDB cùng session secret:

```env
MONGO_URI=mongodb://127.0.0.1:27017/finance_tracking_app
SESSION_SECRET=replace-with-a-long-random-value
PORT=8080
```

Không dùng giá trị ví dụ cho môi trường production và không commit file `.env`.

```bash
npm start
```

Ứng dụng mặc định lắng nghe cổng `8080` (có thể cấu hình bằng `PORT`).

## Cấu trúc

```text
config/       # Cấu hình kết nối và ứng dụng
controllers/  # Xử lý request
middlewares/  # Middleware Express
model/        # Model dữ liệu
routes/       # Định nghĩa route
services/     # Nghiệp vụ
views/        # Template EJS
public/       # Tài nguyên tĩnh
```

## Đóng góp

Quy ước nhánh, pull request và commit nằm trong [`CONTRIBUTING.md`](CONTRIBUTING.md).