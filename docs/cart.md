# Module Giỏ hàng (Cart)

## Mục lục
- [1. Tổng quan](#1-tổng-quan)
- [2. Giỏ hàng trống](#2-giỏ-hàng-trống)
- [3. Thêm sản phẩm](#3-thêm-sản-phẩm)
- [4. Giỏ hàng có sản phẩm](#4-giỏ-hàng-có-sản-phẩm)
- [5. Mã giảm giá (Coupon)](#5-mã-giảm-giá-coupon)
- [6. Store API](#6-store-api)
- [7. Gợi ý test case](#7-gợi-ý-test-case)

## 1. Tổng quan
- URL `/cart/`, dùng **WooCommerce Cart Block**.
- Giỏ lưu theo session/cookie; badge trên header hiển thị số lượng.

## 2. Giỏ hàng trống
- Thông báo: "Your cart is currently empty!" + nút **Browse store**.
- Khối **New in store** gợi ý 4 sản phẩm mới.
- Truy cập `/checkout/` khi giỏ trống → **redirect về `/cart/`**.

## 3. Thêm sản phẩm
- Từ Shop/danh mục: nút Add to cart (AJAX).
- Từ trang chi tiết: chọn số lượng rồi Add to cart.
- Qua URL: `/?add-to-cart={product_id}` (ID xem [test-data.md](test-data.md#1-sản-phẩm)).

## 4. Giỏ hàng có sản phẩm
- Mỗi dòng: ảnh, tên, đơn giá, bộ chọn số lượng, link xoá.
- Tổng: Subtotal, Discount (nếu có), **Total**. Thuế tắt (`total_tax = 0`).
- Sản phẩm là khoá học số → `needs_shipping = false`, không tính phí ship.
- Nút **Proceed to checkout**.

## 5. Mã giảm giá (Coupon)
- Coupon **đang bật** (`couponsEnabled: true`).
- Mã không tồn tại → `Coupon "test123" cannot be applied because it does not exist.`
- Lưu ý: mã được chuẩn hoá về chữ thường.

## 6. Store API
| Method | Endpoint | Ghi chú |
|---|---|---|
| GET | `/wp-json/wc/store/v1/cart` | Cần header `Nonce` + cookie |
| POST | `/wp-json/wc/store/v1/cart/add-item` | `{"id": 2704, "quantity": 1}` |
| POST | `/wp-json/wc/store/v1/cart/apply-coupon` | `{"code": "..."}` |
Giá trả về theo đơn vị nhỏ nhất: `1100` = `$11.00`.

## 7. Gợi ý test case
| ID | Kịch bản | Kết quả mong đợi |
|---|---|---|
| CART-01 | Thêm 1 SP, kiểm tra badge | Badge = 1, Total = giá sale |
| CART-02 | Thêm cùng SP 2 lần | Gộp dòng, số lượng = 2 |
| CART-03 | Đổi số lượng → 3 | Subtotal = 3 × đơn giá |
| CART-04 | Xoá hết SP | Hiện trạng thái giỏ trống |
| CART-05 | Áp mã sai | Hiện thông báo lỗi, tổng không đổi |
| CART-06 | Mở /checkout khi giỏ trống | Redirect về /cart |
