# English Learning

## 1. Mục tiêu

English Learning là ứng dụng hỗ trợ học tiếng Anh, cung cấp các chức năng tra từ, luyện từ vựng qua trò chơi, học qua truyện và dịch nội dung. Ứng dụng có thể chạy trên Web và Android.

## 2. Công nghệ sử dụng

- **Flutter và Dart**: xây dựng ứng dụng đa nền tảng.
- **Material 3**: giao diện và thành phần UI.
- **Flutter Localizations và `intl`**: hỗ trợ bản địa hóa.
- **`http`, `translator_plus`, `html_unescape`**: gọi API dịch và xử lý nội dung HTML.
- **`shared_preferences`**: lưu cài đặt và dữ liệu đơn giản trên thiết bị.
- **`flutter_tts`**: đọc văn bản bằng giọng nói.
- **`confetti`**: hiệu ứng trong các hoạt động học tập.

## 3. Yêu cầu

- Flutter stable, với Dart đáp ứng ràng buộc trong `pubspec.yaml`: `>=3.2.3 <4.0.0`.
- Chrome để chạy ứng dụng Web.
- Android Studio, Android SDK và Android emulator hoặc thiết bị Android để chạy ứng dụng Android.

Kiểm tra Flutter và các công cụ nền tảng:

```powershell
flutter --version
flutter doctor
```

Nếu PowerShell không nhận ra lệnh `flutter`, hãy cài Flutter SDK, thêm thư mục `flutter\bin` vào biến môi trường `PATH`, rồi mở lại terminal.

## 4. Kiến trúc thư mục

```text
English_Learning/
├── android/                 
├── assets/
│   ├── data/stories.json    
│   └── icons/               
├── lib/
│   ├── app/                 
│   ├── core/                
│   │                        
│   ├── features/
│   │   ├── about/
│   │   ├── auth/
│   │   ├── dictionary/
│   │   ├── expand/           
│   │   ├── home/
│   │   └── settings/
│   └── main.dart            
├── test/                   
├── web/                     
├── pubspec.yaml             
└── pubspec.lock             
```

## 5. Hướng Dẫn Cài Đặt & Chạy Dự Án

### Cài dependencies

Mở PowerShell tại thư mục dự án (thư mục chứa `pubspec.yaml`), sau đó chạy:

```powershell
cd English_Learning
flutter pub get
```

Nếu project nằm ở vị trí khác, thay đường dẫn trong lệnh `cd` bằng đường dẫn thực tế.

### Chạy trên Web

```powershell
flutter run -d chrome
```

Hoặc chạy trên cổng cụ thể:

```powershell
flutter run -d chrome --web-hostname 127.0.0.1 --web-port 8080
```

Mở `http://127.0.0.1:8080` nếu trình duyệt không tự khởi chạy.

### Chạy trên Android

Khởi động Android emulator hoặc kết nối thiết bị đã bật USB debugging. Liệt kê thiết bị:

```powershell
flutter devices
```

Chạy ứng dụng trên thiết bị khả dụng:

```powershell
flutter run
```

Nếu có nhiều thiết bị, thay `DEVICE_ID` bằng ID lấy từ `flutter devices`:

```powershell
flutter run -d DEVICE_ID
```

### Kiểm tra và build

```powershell
flutter analyze
flutter test
```

Build Web:

```powershell
flutter build web
```

Build APK Android:

```powershell
flutter build apk
```

