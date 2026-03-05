# MonKira Education Website

Website giới thiệu công ty MonKira Education (tĩnh: HTML/CSS/JS).

## Deploy miễn phí với GitHub Pages

Repository đã được cấu hình workflow tự động deploy tại:
- `.github/workflows/deploy-gh-pages.yml`

### 1) Đẩy code lên GitHub

Đảm bảo source nằm trong repo GitHub (ví dụ: `https://github.com/trung201301262/website`).

### 2) Bật GitHub Pages cho repo

Trong repo GitHub:
1. Vào **Settings** → **Pages**
2. Ở mục **Build and deployment**:
   - **Source**: chọn `GitHub Actions`

### 3) Trigger deploy

Mỗi lần push lên nhánh `main` (hoặc `master`) sẽ tự deploy.

Bạn cũng có thể vào tab **Actions** và chạy thủ công workflow **Deploy website to GitHub Pages**.

### 4) Domain miễn phí nhận được

Sau khi deploy thành công, website sẽ có domain miễn phí dạng:
- `https://<github-username>.github.io/<repo-name>/`

Với repo `trung201301262/website`, URL thường là:
- `https://trung201301262.github.io/website/`

## Local preview

Vì đây là static site, có thể mở trực tiếp:
- `index.html`

Hoặc chạy server đơn giản:

```bash
python3 -m http.server 8080
```

Sau đó mở `http://localhost:8080`.
