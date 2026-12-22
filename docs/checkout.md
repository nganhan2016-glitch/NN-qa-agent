# Module Thanh toán (Checkout)

## Mục lục
- [1. Tổng quan](#1-tổng-quan)
- [2. Cấu hình checkout](#2-cấu-hình-checkout)
- [3. Trường thông tin](#3-trường-thông-tin)
- [4. Phương thức thanh toán](#4-phương-thức-thanh-toán)
- [5. Quy tắc trên môi trường](#5-quy-tắc-trên-môi-trường)
- [6. Gợi ý test case](#6-gợi-ý-test-case)

## 1. Tổng quan
- URL `/checkout/`, dùng **WooCommerce Checkout Block**.
- Chỉ vào được khi giỏ có hàng; giỏ trống → redirect `/cart/`.
- Bên phải: Order summary (sản phẩm, coupon, tổng tiền).

## 2. Cấu hình checkout
| Cấu hình | Giá trị |
|---|---|
| Cho khách vãng lai (guest) | Có |
| Tạo tài khoản khi checkout | Có (mật khẩu tự sinh) |
| Nhắc đăng nhập | Có |
| Coupon | Bật |
| Thuế | Tắt |
| Local pickup | Tắt |

## 3. Trường thông tin
| Trường | Nhãn | Bắt buộc |
|---|---|---|
| email | Email address | ✔ |
| country | Country/Region | ✔ |
| first_name / last_name | First name / Last name | ✔ |
| company | Company | Ẩn |
| address_1 | Address | ✔ |
| address_2 | Apartment, suite, etc. | ✘ |
| city | City | ✔ |
| state | State/County | ✔ (tuỳ quốc gia) |
| postcode | Postal code | ✔ |
| phone | Phone | ✘ |

## 4. Phương thức thanh toán
| ID | Tên | Ghi chú |
|---|---|---|
| `ppcp-gateway` | PayPal | Có bước review cuối; plugin còn khai báo Crypto, Bancontact, Blik… |
| `bacs` | Direct bank transfer | Dùng Order ID làm nội dung chuyển khoản |
| `cod` | Cash on delivery | `enableForVirtual: false` → có thể ẩn với SP số |

## 5. Quy tắc trên môi trường
- Chỉ **Place order** trên Dev, ưu tiên `bacs` (không trừ tiền thật).
- Ghi lại Order ID sau khi đặt hàng để kiểm tra trong [My Account](account.md#4-dashboard-sau-đăng-nhập).
- Không đặt hàng trên Production.

## 6. Gợi ý test case
| ID | Kịch bản | Kết quả mong đợi |
|---|---|---|
| CHK-01 | Để trống trường bắt buộc, Place order | Báo lỗi từng trường |
| CHK-02 | Email sai định dạng | Báo lỗi email |
| CHK-03 | Đổi Country | Danh sách State/Postcode cập nhật |
| CHK-04 | Guest checkout với bacs | Trang Order received + Order ID |
| CHK-05 | Checkout kèm tạo tài khoản | Tài khoản mới được tạo |
| CHK-06 | Kiểm tra COD với khoá học | Ẩn/hiện đúng cấu hình |
