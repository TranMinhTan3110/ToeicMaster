# HỆ THỐNG LUYỆN THI TOEIC MASTER (TOEIC MASTER)

Chào mừng Thầy/Cô đến với dự án **Toeic Master**. Đây là hệ thống hỗ trợ ôn luyện và thi thử TOEIC đầy đủ cả 4 kỹ năng (Nghe, Nói, Đọc, Viết) được thiết kế và phát triển bởi nhóm sinh viên.

---

## 🛠️ Công nghệ sử dụng & Phiên bản
- **Mobile App:** Flutter (Dart SDK `^3.11.0`, State Management: `Provider`, HTTP Client: `Dio`)
- **Backend API:** ASP.NET Core (.NET 9.0) phát triển theo kiến trúc Clean Architecture
- **Admin Web Portal:** ReactJS (Vite, Redux Toolkit, Axios)
- **Cơ sở dữ liệu:** Firebase Firestore (NoSQL) & Firebase Auth (Xác thực người dùng)

---

## 📂 Cấu trúc thư mục dự án
```text
toeicmaster/
├── toeic-backend-api/          # Mã nguồn API Backend (.NET 9.0)
│   ├── Src/                    # Các project Clean Architecture (API, Application, Domain, Infrastructure)
│   ├── Docs/                   # Tài liệu thiết kế Database Firestore và tài liệu API Endpoints
│   └── firestore.indexes.json  # File cấu hình Indexes của Firestore
├── toeic-mobile-app/           # Mã nguồn Mobile App dành cho học viên (Flutter)
│   ├── lib/                    # Giao diện (UI Screens/Widgets) và logic nghiệp vụ di động
│   └── assets/                 # Hình ảnh, âm thanh bài thi nghe, fonts sử dụng trong app
├── toeic-web-app/              # Mã nguồn Admin Web Portal quản trị câu hỏi & người dùng (ReactJS)
│   ├── src/                    # Components và các trang quản trị
│   └── package.json            # Thư viện sử dụng cho phía web portal
├── BaoCaoMobile.pdf            # File báo cáo đồ án hoàn chỉnh (.pdf)
└── README.md                   # Tài liệu hướng dẫn này
```

---

## 🚀 Hướng dẫn cấu hình và chạy hệ thống

### 1. Cấu hình Firebase (Bắt buộc)
Hệ thống sử dụng Firebase làm cơ sở dữ liệu chính và xác thực người dùng:
- **Mobile App:**
  - File cấu hình Android `google-services.json` cần được đặt tại thư mục: `toeic-mobile-app/android/app/`.
  - File cấu hình iOS `GoogleService-Info.plist` (nếu có) đặt tại thư mục: `toeic-mobile-app/ios/Runner/`.
- **Backend API:**
  - File khóa quản trị viên Firebase `serviceAccountKey.json` được xuất từ Firebase Console (Project Settings -> Service Accounts -> Generate new private key).
  - Đặt file này tại: `toeic-backend-api/Src/ToeicBackend.API/serviceAccountKey.json`.
- **Cơ sở dữ liệu Firestore:**
  - Mô tả chi tiết các Collection mẫu, tài liệu schema dữ liệu, và các quy tắc bảo mật Firestore (Rules) được đặt trong tài liệu thiết kế: `toeic-backend-api/Docs/DatabaseDesign/TOEIC_Firebase_Database_Complete.md`.
  - Để import hoặc cấu hình các indexes cần thiết cho Firestore, chạy lệnh deploy hoặc cấu hình thủ công dựa theo file: `toeic-backend-api/firestore.indexes.json`.

---

### 2. Hướng dẫn chạy Backend API
1. Đảm bảo máy tính đã cài đặt **.NET 9.0 SDK**.
2. Di chuyển vào thư mục dự án API:
   ```bash
   cd toeic-backend-api/Src/ToeicBackend.API
   ```
3. Đảm bảo file `serviceAccountKey.json` đã được đặt đúng thư mục này.
4. **CẤU HÌNH API KEY AI (QUAN TRỌNG):** Mở file `appsettings.json` tại thư mục này và điền API Key OpenAI và Gemini của Thầy/Cô vào phần `"Gemini": { "ApiKey": "..." }` và `"OpenAi": { "ApiKey": "..." }`. *(Do vấn đề bảo mật tài khoản ngân hàng, nhóm xin phép không đính kèm API Key thật lên Github. Thiếu key này, các tính năng chấm điểm Speaking/Writing AI sẽ không hoạt động).*
5. Restore các NuGet package và chạy dự án:
   ```bash
   dotnet restore
   dotnet run
   ```
6. API sẽ khởi chạy tại cổng mặc định. Tài liệu Swagger/Scalar UI có thể được truy cập tại đường dẫn trình duyệt: `http://localhost:5000` (hoặc cổng được cấu hình trên terminal).

---

### 3. Hướng dẫn chạy Admin Web Portal
1. Yêu cầu môi trường chạy **Node.js** (Khuyên dùng v18 hoặc v20+).
2. Di chuyển vào thư mục web:
   ```bash
   cd toeic-web-app
   ```
3. Cài đặt các thư viện liên quan:
   ```bash
   npm install
   ```
4. Tạo file cấu hình môi trường `.env` từ `.env.example` và điền cấu hình Firebase tương ứng.
5. Khởi chạy server development:
   ```bash
   npm run dev
   ```
6. Truy cập website quản trị qua link: `http://localhost:5173`.

---

### 4. Hướng dẫn chạy Mobile App
1. Yêu cầu máy tính có cài đặt **Flutter SDK ^3.11.0** và cấu hình giả lập (Android Emulator / iOS Simulator) hoặc thiết bị thật.
2. Di chuyển vào thư mục mobile:
   ```bash
   cd toeic-mobile-app
   ```
3. Lấy tất cả package cần thiết:
   ```bash
   flutter pub get
   ```
4. Đảm bảo file `google-services.json` đã đặt đúng tại `android/app/`.
5. Khởi chạy ứng dụng:
   ```bash
   flutter run
   ```

---

## 🔐 Tài khoản Test hệ thống
Để thuận tiện cho việc đánh giá và chấm điểm đồ án, Thầy/Cô có thể sử dụng các tài khoản test mặc định sau đây:

- **Tài khoản Admin (Đăng nhập trên Web):**
  - Email: `nguyengamo@gmail.com` (hoặc email đã đăng ký có role `admin`)
  - Mật khẩu mẫu: `nguyenbong123`
- **Tài khoản Học viên (Đăng nhập trên Mobile):**
  - Email: `abc4@gmail.com`
  - Mật khẩu mẫu: `@Tan1234`

