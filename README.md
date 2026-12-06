# Quản Lý Kho – app Android (Oppo Find X9)

App bọc đúng file web `www/index.html` trong WebView (Capacitor). Dữ liệu dùng chung Firebase Realtime Database với bản web, nên app và web tự đồng bộ thời gian thực. Cần có internet.

## Cách 1: build trên GitHub (không cần cài Android Studio)
1. Tạo repo GitHub, đẩy toàn bộ thư mục này lên (giữ nguyên `.github`).
2. Vào tab Actions, chạy "Build APK". Chờ khoảng 5 phút.
3. Tải `quan-ly-kho-apk` ở cuối trang chạy xong, giải nén ra `app-debug.apk`.
4. Chép vào Oppo, mở file, cho phép "Cài đặt từ nguồn không xác định" khi máy hỏi.

## Cách 2: build trên máy (Node 20, JDK 21, Android Studio)
    npm install
    npx cap add android
    npx cap sync android
    npx cap open android   # Build > Build APK(s)

## Cập nhật sau này
Sửa `www/index.html`, rồi chạy lại workflow (hoặc `npx cap sync android` và build lại).
