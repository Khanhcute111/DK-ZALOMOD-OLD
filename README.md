<div align="center">

# DK-ZaloXposed
### DUY KHÁNH MOD
[**English version**](./README_EN.md)

</div>

Bản tuỳ biến cộng đồng dựa trên [ZaloXposed](https://github.com/ElectroHeavenVN/ZaloXposed) của ElectroHeavenVN. Module Xposed cung cấp nhiều chức năng và cải tiến cho [Zalo](https://play.google.com/store/apps/details?id=com.zing.zalo).

Tham gia **[Server Discord](https://discord.gg/33cqtZU7Ux)** của dự án gốc để thảo luận, chia sẻ ý tưởng và kết nối với cộng đồng.

<div align="center">

[![Server Discord (lời mời với vai trò liên kết)](https://discord.com/api/guilds/1115634791321190420/widget.png?style=banner3)](https://discord.gg/33cqtZU7Ux)

</div>

---

> [!NOTE]
> Đây là bản fork cộng đồng. Các tính năng gốc vẫn mang tên và cấu hình ZaloXposed bên trong Zalo; phần DK hiện thay đổi tên ứng dụng, splash screen và tài liệu.

> [!WARNING]
> Việc sử dụng module này có thể **vi phạm [Điều khoản Dịch vụ của Zalo](https://zalo.vn/dieukhoan/)**. Bạn tự chịu rủi ro khi sử dụng. Tác giả không chịu trách nhiệm cho việc khoá tài khoản hoặc hậu quả khác.

## Tải xuống
Chỉ cài APK từ mục [Releases của DK-ZaloXposed](../../releases) sau khi có bản build thành công. Không dùng bản phát hành của upstream thay thế cho bản DK.

## Chức năng
Hầu hết tính năng có thể bật hoặc tắt thông qua mục **ZaloXposed** trong tab **Cá nhân**. Một số tính năng yêu cầu khởi động lại ứng dụng để có hiệu lực.

Các tính năng upstream gồm:
- **Chống thu hồi và xoá tin nhắn:** Ngăn chặn việc tin nhắn bị thu hồi hoặc xoá bỏ.
- **Vô hiệu hoá theo dõi, ghi nhật ký và phân tích:** Chặn các hoạt động theo dõi, ghi nhật ký và phân tích dữ liệu của Zalo.
- **Ẩn quảng cáo:** Loại bỏ các quảng cáo và nội dung khuyến mãi khỏi ứng dụng.
- **Ẩn trạng thái đang soạn tin và đã xem:** Ngăn gửi thông báo khi bạn đang soạn tin nhắn hoặc đã đọc tin nhắn.
- **Khôi phục các tính năng bị ẩn:** Phục hồi những tính năng đã bị loại bỏ như nhạc trên trang cá nhân, sao lưu qua Google Drive, v.v.
- **Cải tiến giao diện/trải nghiệm người dùng (UI/UX):** Tùy chỉnh hình nền, mở rộng menu, Mini Chat và nhiều tiện ích khác.
- **Mở khoá các tính năng cao cấp:** Cho phép sử dụng một số tính năng trả phí mà không cần thanh toán.

## Cách sử dụng
1. Đảm bảo thiết bị Android đã được root (vĩnh viễn hoặc tạm thời).
2. Cài đặt Xposed framework, khuyến nghị dùng [Vector](https://github.com/JingMatrix/Vector).
3. Cài đặt APK module và kích hoạt module với phạm vi áp dụng là **Zalo** (`com.zing.zalo`).
4. Buộc dừng Zalo, sau đó mở lại.
5. Tìm mục **ZaloXposed** trong tab **Cá nhân**.
6. Cấu hình theo nhu cầu. Một số thay đổi cần chọn **Khởi động lại ứng dụng** ở cuối trang cài đặt.

## Giấy phép và ghi công
Dự án này được phân phối theo giấy phép **AGPL-3.0**. Giữ nguyên giấy phép và ghi công của upstream. Mã nguồn gốc: [ElectroHeavenVN/ZaloXposed](https://github.com/ElectroHeavenVN/ZaloXposed).

- [libxposed API](https://github.com/libxposed/api) — modern Xposed API.
- [DexKit](https://github.com/luckypray/DexKit) — runtime dex querying.
- [smali/dexlib2](https://github.com/google/smali) — dex disassembly.
- [NPatch](https://github.com/7723mod/NPatch) — Rootless Xposed framework powered by Vector core.

## Ghi chú build
Workflow upstream tải thư viện native từ kho riêng `ElectroHeavenVN/ZaloXposedNative` và yêu cầu secrets truy cập cùng khoá ký. Fork này chưa có xác nhận về các secrets đó; vì vậy chưa thể cam kết build APK thành công.
