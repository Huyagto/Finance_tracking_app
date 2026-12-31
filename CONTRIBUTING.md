# Hướng dẫn đóng góp

## Quy ước commit

Dùng Conventional Commits, mô tả ngắn gọn thay đổi bằng tiếng Anh và tách commit theo mục đích:

```text
<type>(<scope>): <summary>
```

Ví dụ: `feat(transactions): add date filter`, `fix(auth): handle expired token`, `docs: explain local setup`, `refactor(routes): extract middleware`, `chore: update dependencies`.

Các type thường dùng: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `style`, `perf`, `build`, `ci`. Scope có thể bỏ nếu không cần. Dùng động từ chủ động; tránh message chung chung như `update`, `fix bug` hoặc `final`.

## Nhánh và pull request

- Tạo nhánh từ `main`: `feat/<ten-ngan>`, `fix/<ten-ngan>`, `docs/<ten-ngan>` hoặc `chore/<ten-ngan>`.
- Mỗi pull request tập trung vào một thay đổi, nêu mục tiêu và cách kiểm tra.
- Không commit `.env`, khóa API, session secret, dữ liệu người dùng hoặc artefact build.
- Giữ route, controller, model, view và service ở các thư mục tương ứng; cập nhật README nếu thay đổi cách chạy hoặc cấu hình.

## Kiểm tra

Chạy các kiểm tra liên quan trước khi gửi và ghi rõ kiểm tra nào đã chạy.