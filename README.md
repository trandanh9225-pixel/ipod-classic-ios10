# iPod Classic cho iPhone 5s (iOS 10.3.3)

Dự án Xcode (Objective-C + WKWebView + AVAudioSession) gói giao diện `ipod_classic.html` thành ứng dụng iOS chạy nền, tương thích iPhone 5s (`arm64`, Deployment Target `10.3`).

## Cách 1: Tự xuất file `.ipa` miễn phí không cần máy Mac (GitHub Actions)
1. Tạo 1 repository mới trên GitHub và tải toàn bộ thư mục này lên (bao gồm thư mục ẩn `.github/workflows/build-ipa.yml`).
2. Vào tab **Actions** trên GitHub → chọn workflow **Build iPodClassic IPA (iOS 10.3.3)** → bấm **Run workflow** (hoặc tự động chạy khi push).
3. Tải file `iPodClassic-iOS10.3.3.ipa` ở mục **Artifacts** bên dưới.

## Cách 2: Xuất file `.ipa` trực tiếp trên máy Mac (có Xcode)
Chạy các lệnh sau trong Terminal tại thư mục dự án:
```bash
xcodebuild -project iPodClassic.xcodeproj -target iPodClassic -configuration Release -sdk iphoneos CODE_SIGNING_ALLOWED=NO build
mkdir -p Payload && cp -R build/Release-iphoneos/iPodClassic.app Payload/
zip -r iPodClassic-iOS10.3.3.ipa Payload
```

## Cài lên iPhone 5s (iOS 10.3.3)
- **Không jailbreak**: Dùng **Sideloadly** trên Windows/macOS, kéo file `iPodClassic-iOS10.3.3.ipa` vào và đăng nhập Apple ID thường để ký và cài đặt.
- **Đã jailbreak**: Cài **AppSync Unified** từ Cydia rồi cài trực tiếp bằng Filza hoặc Sideloadly.
