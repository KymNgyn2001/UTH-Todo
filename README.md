# UTH Todo – Ứng dụng quản lý công việc cho sinh viên

| Thông tin | |
|---|---|
| Sinh viên thực hiện | **Nguyễn Trọng Kim** |
| MSSV | **2251120299** |
| Môn học | Lập trình di động – Đồ án giữa kỳ |
| Mã nguồn | [github.com/KymNgyn2001/UTH-Todo](https://github.com/KymNgyn2001/UTH-Todo) |

UTH Todo giúp sinh viên UTH sắp xếp công việc theo hai nhóm: **Học tập** và **Cuộc sống**.
Đồ án tổng hợp các bài tập về nhà trong học kỳ thành một ứng dụng hoàn chỉnh.

---

## Mục lục

1. [Giao diện](#1-giao-diện)
2. [Chức năng](#2-chức-năng)
3. [Đối chiếu bài tập về nhà](#3-đối-chiếu-bài-tập-về-nhà)
4. [Công nghệ sử dụng](#4-công-nghệ-sử-dụng)
5. [Kiến trúc và cấu trúc thư mục](#5-kiến-trúc-và-cấu-trúc-thư-mục)
6. [Áp dụng OOP](#6-áp-dụng-oop)
7. [Hướng dẫn chạy](#7-hướng-dẫn-chạy)
8. [Kiểm thử](#8-kiểm-thử)

---

## 1. Giao diện

| | | |
|---|---|---|
| ![](screenshots/01_onboarding.png) | ![](screenshots/02_login.png) | ![](screenshots/08_home.png) |
| Giới thiệu | Đăng nhập | Trang chủ |
| ![](screenshots/09_list.png) | ![](screenshots/10_detail.png) | ![](screenshots/11_add_task.png) |
| Danh sách | Chi tiết | Thêm việc |
| ![](screenshots/12_notifications.png) | ![](screenshots/13_settings.png) | ![](screenshots/15_home_dark.png) |
| Thông báo | Cài đặt | Chế độ tối |
| ![](screenshots/04_forgot_email.png) | ![](screenshots/05_forgot_otp.png) | ![](screenshots/06_forgot_confirm.png) |
| Quên mật khẩu (1/4) | Nhập mã xác thực (2/4) | Xác nhận (4/4) |

Xem đầy đủ ảnh trong thư mục [`screenshots/`](screenshots).

## 2. Chức năng

### Các màn hình

- **Splash & Giới thiệu** – Logo, 3 trang giới thiệu kèm nút "Bỏ qua"; chỉ hiển thị ở lần mở app đầu tiên.
- **Đăng nhập & Đăng ký** – Hỗ trợ Google, Email/mật khẩu và chế độ khách. Nhập sai sẽ báo lỗi, nhập đúng sẽ báo thành công rồi chuyển vào Trang chủ.
- **Quên mật khẩu (4 bước)** – Email → mã 5 chữ số → mật khẩu mới → màn Xác nhận hiển thị lại dữ liệu nhận từ 3 bước trước.
- **Xin quyền** – Giải thích trước khi xin quyền Thông báo và Máy ảnh lúc chạy (runtime permission), có nút "Để sau".
- **Trang chủ** – Lời chào, vòng tiến độ % trong ngày, 2 thẻ nhóm, danh sách việc hôm nay và tick hoàn thành trực tiếp.
- **Danh sách** – Tìm kiếm, lọc Tất cả / Học tập / Cuộc sống, tách "Cần làm" và "Đã xong", gắn nhãn "Gấp" cho việc ưu tiên cao.
- **Chi tiết** – Hạn chót, nhắc nhở, ghi chú, việc con (thêm / sửa / xóa / tick) với thanh tiến độ, đánh dấu hoàn thành, xóa có xác nhận.
- **Thêm / Sửa** – Tên, ghi chú, nhóm, chọn nhanh Hôm nay / Ngày mai / Tuần này, chọn ngày giờ, bật nhắc, mức ưu tiên.
- **Thông báo** – Sinh tự động từ dữ liệu công việc: sắp đến hạn, quá hạn, nhắc trước một ngày, lời khen khi hoàn thành nhiều việc. Có đánh dấu đã đọc, xóa từng mục và **empty view** khi trống.
- **Hồ sơ** – Ảnh đại diện (chụp hoặc chọn từ thư viện), đổi tên, thống kê, biểu đồ theo tuần, đăng xuất.
- **Cài đặt** – Giao diện Sáng / Tối / Tự động, 4 màu chủ đạo, cỡ chữ, bật/tắt nhắc việc, âm thanh, tổng kết hằng ngày, xem kết quả gọi API gần nhất, khôi phục dữ liệu mẫu.

### Tác vụ nền

| Tác vụ | Mô tả |
|---|---|
| Nhắc việc | WorkManager báo trước 15 phút so với hạn chót; bấm vào thông báo mở thẳng màn Chi tiết. |
| Tổng kết hằng ngày | Gửi lúc 20:00 mỗi ngày. |
| Cloud Messaging | Nhận thông báo đẩy từ Firebase Console qua chủ đề `uth_todo_all`. |

## 3. Đối chiếu bài tập về nhà

| Yêu cầu bài tập | Vị trí trong mã nguồn |
|---|---|
| Navigation + OOP, mọi dữ liệu đều là class | `ui/navigation/Routes.kt` (route có kiểu), `domain/model/*` |
| Truyền dữ liệu giữa các màn (quên mật khẩu) | `Route.ForgotOtp(email)` → `ForgotNewPassword(email, otp)` → `ForgotConfirm(email, otp, password)` |
| Firebase Authentication: lỗi thì báo lỗi, thành công vào Home, từ Home sang Profile | `data/auth/FirebaseAuthRepository.kt`, `LoginScreen.kt`, `ProfileScreen.kt` |
| Tích hợp dịch vụ Firebase | Auth, Firestore, Storage, Cloud Messaging, Analytics, Crashlytics, Remote Config |
| Tuần 4: Home, List, Detail, Add theo MVVM, có gọi API | `ui/screens/` (home, list, detail, edit), `data/remote/TaskApi.kt` |
| Màn Thông báo theo MVVM, có empty view | `ui/screens/notifications/*` |
| Xin quyền lúc chạy | `ui/screens/permissions/PermissionsScreen.kt`, quyền máy ảnh ở màn Hồ sơ |

## 4. Công nghệ sử dụng

| Nhóm | Thư viện / công cụ |
|---|---|
| Ngôn ngữ & UI | Kotlin, Jetpack Compose, Material 3 |
| Điều hướng | Navigation Compose với route có kiểu (`@Serializable`) |
| Kiến trúc | MVVM: `ViewModel` + `StateFlow`; UI chỉ đọc trạng thái và gửi sự kiện |
| Mạng | Retrofit + Kotlinx Serialization + OkHttp (gọi mock API của thầy) |
| Lưu trữ & nền | DataStore (cài đặt), WorkManager (nhắc việc), Coil (ảnh đại diện) |
| Đăng nhập | Credential Manager (Google) |
| Firebase | Authentication, Cloud Firestore, Storage, Cloud Messaging, Analytics, Crashlytics, Remote Config |
| Kiểm thử | JUnit |

## 5. Kiến trúc và cấu trúc thư mục

### Luồng dữ liệu MVVM

```
Screen (Compose)  --sự kiện-->  ViewModel  -->  Repository  -->  API của thầy (Retrofit)
       ^                            |                   └------>  Firestore hoặc file trên máy
       └------ StateFlow <----------┘
```

- **Đọc dữ liệu**: luôn lấy từ nơi lưu (Firestore khi đăng nhập Firebase, file JSON trên máy khi offline/khách) nên giao diện cập nhật tức thì.
- **Ghi dữ liệu**: lưu trước, sau đó gọi `POST` / `PATCH` / `DELETE` lên API ở nền. Mock API luôn trả dữ liệu mẫu cố định nên không dùng làm nơi lưu chính.
- **Lần chạy đầu**: gọi `GET /mock/teach/tasks` để nạp dữ liệu mẫu (ngày được dời về hôm nay); nếu lỗi thì dùng dữ liệu mẫu có sẵn trong app.
- **Màn Chi tiết**: gọi `GET /mock/teach/tasks/{id}`. Kết quả lần gọi gần nhất xem tại **Cài đặt → Kết nối API**.

### Cấu trúc thư mục

```
app/src/main/java/com/example/uthtodo/
├── domain/model/     Lớp dữ liệu và logic thuần: Task, SubTask, BaseItem, TaskStats,
│                     AppNotification, NotificationGenerator, TaskDraft, UserProfile...
├── data/
│   ├── remote/       Retrofit: TaskApi, TaskDto, ApiClient
│   ├── task/         TaskRepository, lưu trữ trên máy (LocalTaskStore), dữ liệu mẫu
│   ├── auth/         AuthRepository (Firebase / trên máy), OTP, kiểm tra email & mật khẩu
│   ├── firebase/     Firestore, Analytics + Crashlytics, Remote Config
│   ├── notification/ Tạo thông báo, nhắc việc WorkManager, FCM
│   └── local/        SettingsStore (DataStore)
├── di/AppContainer   Khởi tạo và kết nối các đối tượng (dependency injection thủ công)
├── ui/
│   ├── navigation/   Routes, NavHost, thanh điều hướng dưới
│   ├── screens/      Mỗi màn một thư mục: XxxScreen.kt + XxxViewModel.kt
│   ├── components/   Thành phần dùng chung: nút, ô nhập, dòng công việc...
│   └── theme/        Màu sắc, kiểu chữ, chế độ sáng/tối
└── util/             Định dạng ngày giờ, xử lý ảnh
```

## 6. Áp dụng OOP

- **Đóng gói** – `Task` chỉ có thuộc tính `val`; mọi thay đổi đi qua `toggleDone()`, `addSubtask()`... và trả về bản sao mới. `TaskStats` tự tính tiến độ, chuỗi ngày liên tiếp và biểu đồ tuần bên trong.
- **Kế thừa** – `Task` và `SubTask` cùng kế thừa lớp trừu tượng `BaseItem`. Các thông báo `DueSoon`, `Overdue`, `Congrats`, `Reminder` kế thừa `AppNotification`.
- **Đa hình** – Mỗi lớp con của `AppNotification` tự `override` tiêu đề, nội dung, loại; màn hình chỉ cần gọi `notification.title`. `AuthRepository` có hai hiện thực `FirebaseAuthRepository` và `LocalAuthRepository`; `TaskStore` có `FirestoreTaskStore` và `LocalTaskStore`.
- **Trừu tượng** – `BaseItem`, `AppNotification` là lớp trừu tượng. ViewModel chỉ làm việc với interface `TaskRepository`, `AuthRepository`, `AppAnalytics`, không cần biết dữ liệu thật nằm ở đâu.

## 7. Hướng dẫn chạy

### Chạy nhanh

1. Clone repo, mở thư mục gốc bằng Android Studio (bản mới, JDK 17 trở lên) và chờ Gradle sync.
2. Chọn máy ảo hoặc điện thoại Android 8.0 (API 26) trở lên, bấm **Run**.

> App vẫn chạy được khi **chưa cấu hình Firebase**: tài khoản và công việc được lưu trên máy, màn Đăng nhập hiển thị dòng "Chế độ offline".

### Cấu hình token cho mock API

API của thầy yêu cầu Bearer token. Thêm dòng sau vào `local.properties` (file này không đưa lên GitHub):

```
mock.api.token=TOKEN_THẦY_ĐƯA
```

Nếu chưa có token, app vẫn dùng dữ liệu mẫu có sẵn và mục Cài đặt sẽ hiện `401 Unauthorized`.

### Kích hoạt Firebase

1. Vào [Firebase Console](https://console.firebase.google.com), tạo project và thêm app Android với package `com.example.uthtodo`.
2. Tải `google-services.json` đặt vào thư mục `app/`. Gradle sẽ tự bật plugin Google Services và Crashlytics khi phát hiện file này.
3. Trong Console, bật các dịch vụ:
   - **Authentication**: Email/Password, Google, Anonymous (với Google cần thêm SHA-1 của máy build: `./gradlew signingReport`).
   - **Firestore Database** và **Storage**.
   - **Remote Config** (tùy chọn): khóa `home_motivation` (câu động viên ở Trang chủ) và `home_greeting` (lời chào).
4. Thử gửi thông báo đẩy: **Messaging → New campaign → chủ đề `uth_todo_all`**.

Vị trí dữ liệu: Firestore `users/{uid}/tasks/{id}`, ảnh đại diện trên Storage `avatars/{uid}.jpg`.

## 8. Kiểm thử

```
./gradlew testDebugUnitTest
```

Gồm 27 unit test (thư mục `app/src/test`) cho `Task`, `TaskStats`, `NotificationGenerator`, tìm kiếm không dấu, OTP, kiểm tra email/mật khẩu và chuyển đổi JSON của API.
