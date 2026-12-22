# Hackintosh ThinkPad X1 Carbon Gen 6 (i5-8250U)

Cấu hình **OpenCore Hackintosh** dành cho **Lenovo ThinkPad X1 Carbon Gen 6** (CPU Intel Core i5-8250U).

## ✅ Những tính năng hoạt động tốt

* **Wi-Fi & Bluetooth:** Hoạt động native ngay trong Cài đặt hệ thống (System Settings), **không cần dùng HeliPort**.
* **Xuất hình ảnh:** Cổng **HDMI** hoạt động bình thường.
* **USB:** Đã **Map USB** hoàn chỉnh bằng Hackintool, **không cần dùng `USBToolBox.kext`**.
* Build này dùng ReYogaSMC để quản lý hiệu năng https://github.com/hoaug-tran/ReYogaSMC

---

## ⚠️ Lưu ý quan trọng khi cài đặt & sử dụng

> **Đọc kỹ các lưu ý dưới đây để tránh lỗi hệ thống hoặc bị khóa dịch vụ Apple:**

1. **Kích hoạt Wi-Fi bằng OCLP-Plus:**
   * Sau khi cài đặt xong, bạn cần sử dụng **OCLP-Plus [(OpenCore Legacy Patcher Plus)](https://github.com/YBronst/OCLP-Plus)** để chạy **Root-Patch** thì Wi-Fi mới hoạt động được.
2. **Thiết lập ngôn ngữ trước khi Root-Patch:**
   * **Bắt buộc** chuyển ngôn ngữ hệ thống về **Tiếng Anh (English)** *trước khi* tiến hành Root-Patch.
   * *Sau khi* Root-Patch xong, **không được chuyển ngôn ngữ hệ thống về Tiếng Việt lại**. Nếu cần dùng tiếng Việt, bạn chỉ nên đặt **Custom Language (Ngôn ngữ tùy chỉnh)** riêng cho từng ứng dụng cụ thể.
3. **Cảnh báo về PlatformInfo (PI) & iMessage:**
   * Vui lòng tự tạo bộ thông số **SMBIOS / PlatformInfo (PI)** riêng cho máy của bạn (Serial Number, MLB, SystemUUID, ROM).
   * **Không thay đổi PI quá nhiều lần**, nếu không Apple sẽ tạm ngưng dịch vụ **iMessage** trên thiết bị/tài khoản của bạn.

---

## ℹ️ Khuyến nghị
* Hãy sao lưu dữ liệu quan trọng và luôn giữ một bản EFI dự phòng trên USB để cứu hộ khi cần thiết.
