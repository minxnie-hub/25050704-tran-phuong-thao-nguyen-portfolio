# Portfolio Trần Phương Thảo Nguyên

Website tĩnh, không cần cài đặt package và có thể deploy trực tiếp bằng GitHub Pages.

## Cấu trúc
- `index.html`: trang giới thiệu và danh sách 6 bài tập
- `bai-1.html` ... `bai-6.html`: trang nội dung chi tiết
- `assets/images`: ảnh cá nhân và ảnh minh chứng
- `assets/pdf`: tài liệu PDF gốc

## Chạy thử
Mở `index.html` trực tiếp hoặc chạy local server:

```bash
python -m http.server 8000
```

Sau đó mở `http://localhost:8000`.

## Deploy GitHub Pages
1. Đưa toàn bộ thư mục lên repository GitHub.
2. Vào **Settings → Pages**.
3. Chọn **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Lưu cấu hình và chờ GitHub Pages xuất bản.
