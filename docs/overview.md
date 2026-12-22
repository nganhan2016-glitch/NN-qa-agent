# Tổng quan hệ thống

## Mục lục
- [1. Giới thiệu](#1-giới-thiệu)
- [2. Công nghệ](#2-công-nghệ)
- [3. Sơ đồ trang (sitemap)](#3-sơ-đồ-trang-sitemap)
- [4. Header & điều hướng](#4-header--điều-hướng)
- [5. Luồng nghiệp vụ chính](#5-luồng-nghiệp-vụ-chính)
- [6. Liên kết module](#6-liên-kết-module)

## 1. Giới thiệu
Site **E-Commerce (DEV) – Khoá học QA & Testing**: cửa hàng bán khoá học online (ISTQB, Playwright, công cụ).
Dev: https://ecom-dev.thuchanhtest.com/ · Prod: https://ecom.thuchanhtest.com/
Trang Dev có `noindex, nofollow`.

## 2. Công nghệ
| Thành phần | Giá trị |
|---|---|
| CMS | WordPress |
| E-commerce | WooCommerce (Cart/Checkout dạng **Block**) |
| Theme | Botiga 2.5.1 |
| Thanh toán | WooCommerce PayPal Payments, Bank transfer, COD |
| API công khai | `/wp-json/wc/store/v1/*`, `/wp-json/wp/v2/*` |
| Tiền tệ | USD (`$`), 2 chữ số thập phân, thuế tắt |

## 3. Sơ đồ trang (sitemap)
| Trang | URL |
|---|---|
| Shop (trang chủ) | `/` hoặc `/shop/` |
| Danh mục | `/product-category/{chung-chi, playwright, cong-cu}/` |
| Chi tiết sản phẩm | `/product/{slug}/` |
| Giỏ hàng | `/cart/` |
| Thanh toán | `/checkout/` |
| Tài khoản | `/my-account/`, `/my-account/lost-password/` |
| Blog | `/blog/`, `/{post-slug}/` |
| Tìm kiếm | `/?s={từ khoá}&post_type=product` |

## 4. Header & điều hướng
- Menu: **Shop · Blog · Chứng chỉ · Playwright · Công cụ · My Account**
- Icon giỏ hàng có badge số lượng (mặc định `0`) + mini cart "Your Cart".
- Ô tìm kiếm "Search for:" (tìm sản phẩm).
- Footer: `© 2026 E-Commerce (DEV). Proudly powered by Botiga`.

## 5. Luồng nghiệp vụ chính
1. Duyệt Shop / danh mục / tìm kiếm → chọn khoá học.
2. Add to cart (từ danh sách hoặc trang chi tiết).
3. Xem giỏ hàng → cập nhật số lượng / mã giảm giá.
4. Checkout (khách vãng lai hoặc đăng nhập) → chọn thanh toán → Place order.
5. Theo dõi đơn hàng trong My Account.

## 6. Liên kết module
[Sản phẩm](products.md) · [Giỏ hàng](cart.md) · [Thanh toán](checkout.md) ·
[Tài khoản](account.md) · [Blog](blog.md) · [Dữ liệu test](test-data.md)
