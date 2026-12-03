# 🌸 Little Japanese (PWA v5)

Ứng dụng học từ vựng tiếng Nhật toàn diện (Flashcard 3D, Đoán hình, Điền từ, Xếp chữ, Viết bút) đã đóng gói sẵn dưới dạng **Progressive Web App (PWA)**, tối ưu đường dẫn tương đối (`./`) cho **GitHub Pages** và **Netlify Drop**.

## 📂 Cấu trúc gói
- `index.html` — Ứng dụng chính (giữ nguyên toàn bộ bản cập nhật mới nhất + gắn Manifest, icon, nút **📲 Cài app** và Service Worker).
- `manifest.json` — Cấu hình ứng dụng độc lập (`standalone`), đồng bộ màu nền `#1e293b`.
- `sw.js` — Service Worker (`v5`) lưu cache để dùng mượt khi mất mạng (offline).
- `icons/` — Bộ icon PNG (`192x192`, `512x512`, `maskable`, `apple-touch-icon`).
- `.nojekyll` — Giúp GitHub Pages phục vụ trực tiếp tệp tĩnh.

## 🚀 Cách đưa lên GitHub Pages
1. Giải nén file `Little_Japanese_PWA-v5.zip`.
2. Trên [GitHub](https://github.com), mở Repository của bạn (chế độ **Public**).
3. Chọn **Add file** → **Upload files**, kéo thả toàn bộ các file và thư mục `icons/` vừa giải nén vào trang GitHub → bấm **Commit changes**.
4. Vào **Settings** → **Pages** → **Source**: `Deploy from a branch` → **Branch**: `main` / `/ (root)` → **Save**.

## 📲 Cài đặt ứng dụng về thiết bị
- **iPhone / iPad (Safari):** Mở link HTTPS → chạm nút **Chia sẻ** → **Thêm vào MH chính** → **Thêm**.
- **Android / Máy tính (Chrome, Edge):** Mở link HTTPS → bấm nút **📲 Cài app** ở góc dưới bên phải → **Cài đặt**.
