# Module Tài khoản (My Account)

## Mục lục
- [1. Tổng quan](#1-tổng-quan)
- [2. Đăng nhập](#2-đăng-nhập)
- [3. Đăng ký](#3-đăng-ký)
- [4. Dashboard sau đăng nhập](#4-dashboard-sau-đăng-nhập)
- [5. Quên mật khẩu](#5-quên-mật-khẩu)
- [6. Gợi ý test case](#6-gợi-ý-test-case)

## 1. Tổng quan
- URL `/my-account/` – khi chưa đăng nhập hiển thị 2 cột **Login** và **Register**.
- Link "My Account" có trên menu header.

## 2. Đăng nhập
| Trường | Bắt buộc |
|---|---|
| Username or email address | ✔ |
| Password | ✔ |
| Remember me | ✘ (checkbox) |
- Nút **Log in**, link **Lost your password?**

## 3. Đăng ký
- Chỉ có trường **Email address\*** (không nhập mật khẩu).
- Ghi chú: "A link to set a new password will be sent to your email address."
- Có đoạn privacy policy; nút **Register**.
- Cần email thật/hộp thư test để nhận link đặt mật khẩu.

## 4. Dashboard sau đăng nhập
Các mục chuẩn WooCommerce (cần xác nhận khi có tài khoản test):
| Mục | Endpoint |
|---|---|
| Dashboard | `/my-account/` |
| Orders | `/my-account/orders/` |
| Downloads | `/my-account/downloads/` |
| Addresses | `/my-account/edit-address/` |
| Account details | `/my-account/edit-account/` |
| Logout | `/my-account/customer-logout/` |

## 5. Quên mật khẩu
- URL `/my-account/lost-password/`.
- Trường **Username or email\*** → nút **Reset password**, gửi link qua email.

## 6. Gợi ý test case
| ID | Kịch bản | Kết quả mong đợi |
|---|---|---|
| ACC-01 | Login đúng thông tin | Vào Dashboard |
| ACC-02 | Login sai mật khẩu | Thông báo lỗi, không lộ user tồn tại hay không |
| ACC-03 | Register email đã tồn tại | Báo lỗi email đã đăng ký |
| ACC-04 | Register email sai định dạng | Báo lỗi validation |
| ACC-05 | Reset password với email không tồn tại | Thông báo phù hợp |
| ACC-06 | Xem Orders sau khi checkout | Đơn vừa đặt xuất hiện |
