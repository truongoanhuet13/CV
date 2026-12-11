# oanhtruong.vn — CV website

Website tĩnh (HTML/CSS) hiển thị CV của Truong Thi Oanh, host bằng **GitHub Pages** với domain riêng **oanhtruong.vn**.

## Cấu trúc

| File | Vai trò |
|---|---|
| `index.html` | Nội dung CV |
| `style.css` | Giao diện |
| `TRUONG_THI_OANH_PM_2026.pdf` | File CV để tải về (nút "Download CV") |
| `CNAME` | Khai báo domain `oanhtruong.vn` cho GitHub Pages |
| `.nojekyll` | Tắt Jekyll, phục vụ file nguyên trạng |

## 1. Đẩy code lên GitHub

Tạo repo mới trên GitHub (ví dụ `oanhtruong.vn`, chế độ **Public**), rồi chạy trong thư mục này:

```powershell
git init -b main
git add index.html style.css CNAME .nojekyll README.md TRUONG_THI_OANH_PM_2026.pdf
git commit -m "CV website"
git remote add origin https://github.com/<github-username>/oanhtruong.vn.git
git push -u origin main
```

## 2. Bật GitHub Pages

Repo → **Settings → Pages**:
- Source: **Deploy from a branch** → Branch `main`, folder `/ (root)` → Save
- Custom domain: `oanhtruong.vn` (đã có sẵn nhờ file `CNAME`)
- Sau khi DNS chạy, tick **Enforce HTTPS**

## 3. Cấu hình DNS tại nhà cung cấp domain (Mắt Bão, PA Vietnam, iNET, ...)

| Loại | Host | Giá trị |
|---|---|---|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `<github-username>.github.io` |

(Tuỳ chọn IPv6: 4 bản ghi AAAA `@` → `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`.)

Xoá các bản ghi A/CNAME cũ trỏ `@` hoặc `www` sang nơi khác (ví dụ trang "parking" của nhà cung cấp). DNS thường cập nhật trong vài phút đến vài giờ.

Kiểm tra:

```powershell
nslookup oanhtruong.vn
```

## 4. (Khuyến nghị) Xác minh domain với GitHub

GitHub → **Settings (tài khoản) → Pages → Add a domain** → thêm bản ghi TXT mà GitHub cung cấp. Bước này chống người khác chiếm domain của bạn trên GitHub Pages.

## Cập nhật CV

Sửa `index.html` (và thay file PDF nếu cần), rồi:

```powershell
git commit -am "Update CV"; git push
```
