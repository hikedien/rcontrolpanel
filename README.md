# rControlpanel

Ứng dụng cho **Windows** để quản lý máy chủ từ máy tính của bạn: terminal SSH, quản lý file, quản trị máy chủ Linux và theo dõi nhiều máy cùng lúc. Kho này chỉ chứa bản phát hành; tải ở mục [Releases](https://github.com/hikedien/rcontrolpanel/releases/latest).

## Tải bản nào

| File | Dành cho |
|---|---|
| `rControlpanel-<phiên bản>-windows-x64-setup.exe` | Windows 10/11 64-bit, bản cài đặt. Không cần quyền quản trị; gỡ trong Settings → Apps |
| `rControlpanel-<phiên bản>-windows-x64.zip` | Windows 10/11 64-bit, bản portable. Giải nén rồi chạy `rControlpanel.exe`, không cần cài |

Giao diện của app bằng tiếng Anh.

## Chức năng

- **Terminal SSH:** nhiều tab, chia tối đa 4 khung, gõ vào nhiều máy cùng lúc, jump host, gợi ý lệnh, snippet có biến, 8 bộ màu; có cả cổng Serial.
- **File:** SFTP, FTP/FTPS, SMB, WebDAV, S3, Azure Blob Storage; sửa file, đổi quyền, đồng bộ thư mục, giới hạn tốc độ.
- **Máy chủ Linux** qua SSH, không phải cài agent: dịch vụ, log, cron, cập nhật gói, tiến trình, Docker và Compose, website nginx/Apache, chứng chỉ SSL, cơ sở dữ liệu, tài khoản, tường lửa, Fail2Ban, sao lưu theo lịch và khôi phục.
- **Kiểm tra bảo mật:** xem cấu hình SSH, cổng mở, bản vá, quyền file, chứng chỉ; chỉ đọc, kèm cách sửa từng mục.
- **Theo dõi nhiều máy:** CPU, RAM, đĩa, website và cổng TCP, biểu đồ 30 ngày, danh sách sự cố, cảnh báo qua Telegram, Slack, Discord, Google Chat. Chỉ theo dõi khi app đang mở.
- **Firebase:** deploy Hosting, rules và Firestore indexes bằng service account của bạn.
- **An toàn:** mật khẩu và khóa riêng nằm trong kho khóa của Windows; khóa app bằng mật khẩu; nhật ký mọi thay đổi app đã làm.

## Lần đầu mở app

App chưa ký số, nên SmartScreen có thể hiện "Windows protected your PC". Bấm **More info** → **Run anyway**.

## Cập nhật

App không tự cập nhật. Bản cài đặt: chạy bộ cài mới đè lên bản cũ. Bản portable: chép file mới vào thư mục đang dùng, giữ lại thư mục `rControlpanel-data`.

Đang dùng bản cũ tên ManageServers: Windows xem đây là app khác. Cài rControlpanel xong thì gỡ ManageServers và **không** chọn xóa dữ liệu của app, vì hai app dùng chung dữ liệu.

## Kiểm tra file tải về

Mỗi bản phát hành có `SHA256SUMS.txt`. So mã băm của file bạn tải trong PowerShell:

```powershell
Get-FileHash .\rControlpanel-1.2.0-windows-x64-setup.exe
```
