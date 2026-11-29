<div align="center">

# DK-ZaloXposed
### DUY KHÁNH MOD

Bản tuỳ biến cộng đồng dựa trên [ZaloXposed](https://github.com/ElectroHeavenVN/ZaloXposed) của ElectroHeavenVN.

[**English version**](./README_EN.md)

</div>

Module Xposed cung cấp nhiều chức năng và cải tiến cho [Zalo](https://play.google.com/store/apps/details?id=com.zing.zalo). Bản fork này giữ lại mã nguồn và chức năng upstream; phần nhận diện DK chỉ thay đổi tên hiển thị và giao diện splash.

> [!WARNING]
> Module có thể vi phạm Điều khoản Dịch vụ của Zalo và việc sử dụng có thể dẫn đến hạn chế hoặc khoá tài khoản. Bạn tự chịu rủi ro. Không sử dụng các tính năng để giả mạo danh tính, lừa đảo hoặc gây hại cho người khác.

> [!IMPORTANT]
> Thư viện native đi kèm upstream không có mã nguồn mở đầy đủ và có cơ chế kiểm tra nhận diện. Bản fork này không sửa hoặc vô hiệu hoá các kiểm tra đó. Không thể cam kết việc đổi nhận diện sẽ không phát sinh cảnh báo từ Zalo hoặc thư viện native.

## Tải xuống
APK chỉ được phát hành sau khi workflow build hoàn tất thành công. Xem mục [Releases](../../releases).

## Chức năng
Các tính năng upstream được cấu hình trong mục ZaloXposed/DK-ZaloXposed ở tab Cá nhân của Zalo, tuỳ phiên bản tương thích. Bao gồm các nhóm tính năng quyền riêng tư, giao diện, tiện ích và tuỳ chỉnh khác.

## Cách sử dụng
1. Thiết bị cần đáp ứng yêu cầu root và Xposed framework tương thích.
2. Cài đặt APK của module.
3. Kích hoạt module trong framework và đặt phạm vi cho Zalo (`com.zing.zalo`).
4. Buộc dừng rồi mở lại Zalo để module nạp.
5. Tìm mục cài đặt module trong tab Cá nhân.

## Giấy phép và ghi công
Dự án được phân phối theo **AGPL-3.0**. Giữ nguyên giấy phép và ghi công upstream. Mã nguồn gốc thuộc [ElectroHeavenVN/ZaloXposed](https://github.com/ElectroHeavenVN/ZaloXposed).

Các thành phần phụ thuộc và tác giả tương ứng được ghi trong lịch sử mã nguồn và tài liệu upstream.
