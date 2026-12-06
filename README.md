# Quản Lý Kho – App Android (Oppo Find X9)

App này nạp đúng trang web của bạn nên **dùng chung Firebase**: sửa trên điện thoại thì web thấy ngay, và ngược lại (real-time, không cần cấu hình thêm).

## Build APK (không cần cài Android Studio)
1. Tạo repo GitHub mới (ví dụ `quan-ly-kho-app`), upload **toàn bộ** thư mục này (nhớ cả thư mục ẩn `.github`).
2. Vào tab **Actions** → **Build APK** → **Run workflow** (hoặc tự chạy khi push lên nhánh `main`).
3. Chờ khoảng 5–8 phút → mở lần chạy xong → mục **Artifacts** → tải `QuanLyKho-apk` → giải nén ra `app-debug.apk`.
4. Chép APK vào Oppo Find X9, mở file, cho phép "Cài đặt từ nguồn này" → cài.

## Cập nhật giao diện sau này
Sửa `www/index.html` rồi push lại → Actions build APK mới. File này cũng dùng được cho web (đăng lên GitHub Pages như cũ).

## Đã xử lý cho app
- Xuất Excel/PDF/CSV/sao lưu: mở bảng chia sẻ của Android (lưu vào Files, gửi Zalo, Drive…) vì WebView không tự tải file.
- Nút Back: đóng menu/cửa sổ đang mở, hết thì thu app xuống nền.
- Thanh trạng thái khớp màu, tắt kéo-giật khi cuộn.

## Lưu ý
- Cần có mạng để tải thư viện (Tailwind, Chart.js…) và đồng bộ; mất mạng thì chỉ xem được dữ liệu đã lưu trên máy.
- APK debug dùng để cài trực tiếp. Muốn đưa lên Google Play cần ký bản release.
- Nếu cũng muốn cài như app từ web (không cần APK): mở trang bằng Chrome → Menu → "Thêm vào màn hình chính" (đã có manifest + icon; nhớ upload `manifest.webmanifest`, `icon-192.png`, `icon-512.png` cùng `index.html`).
