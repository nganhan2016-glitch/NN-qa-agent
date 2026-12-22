# Dữ liệu test

## Mục lục
- [1. Sản phẩm](#1-sản-phẩm)
- [2. Danh mục](#2-danh-mục)
- [3. Coupon](#3-coupon)
- [4. Địa chỉ checkout mẫu](#4-địa-chỉ-checkout-mẫu)
- [5. Tài khoản test](#5-tài-khoản-test)
- [6. Lưu ý](#6-lưu-ý)

## 1. Sản phẩm
Tất cả: còn hàng, mua được, số lượng tối đa 9999, đang Sale.
| ID | SKU | Tên | Danh mục | Giá gốc | Giá sale |
|---|---|---|---|---|---|
| 2704 | COURSE-01 | ISTQB Foundation Tiếng Việt | Chứng chỉ | $24 | $11 |
| 2706 | COURSE-02 | ISTQB Testing with Generative AI (CT-GenAI) | Chứng chỉ | $24 | $11 |
| 2708 | COURSE-03 | ISTQB Certified Tester AI Testing | Chứng chỉ | $24 | $12 |
| 2710 | COURSE-04 | ISTQB Certified Tester Finance Testing (CT-FT) | Chứng chỉ | $16 | $11 |
| 2712 | COURSE-05 | ISTQB – Test Automation Engineer (CTAL-TAE) | Chứng chỉ | $24 | $11 |
| 2714 | COURSE-06 | ISTQB Test Manager | Chứng chỉ | $24 | $11 |
| 2716 | COURSE-07 | API automation Testing với Playwright TypeScript | Playwright | $24 | $11 |
| 2718 | COURSE-08 | Regular Expression cho Tester | Công cụ | $16 | $11 |
| 2720 | COURSE-09 | FullStack Automation QA với Playwright Typescript | Playwright | $100 | $70 |
| 2722 | COURSE-10 | Playwright TypeScript BDD | Playwright | $16 | $11 |

## 2. Danh mục
| Slug | Tên | Số SP |
|---|---|---|
| `chung-chi` | Chứng chỉ | 6 |
| `playwright` | Playwright | 3 |
| `cong-cu` | Công cụ | 1 |

## 3. Coupon
- Chưa biết mã hợp lệ nào. Mã `TEST123` → lỗi "does not exist".
- Cần xin mã test từ admin để kiểm tra luồng giảm giá.

## 4. Địa chỉ checkout mẫu
| Trường | Giá trị |
|---|---|
| Email | `qa+{timestamp}@example.com` |
| Country | Vietnam |
| First / Last name | QA / Tester |
| Address | 123 Nguyen Hue |
| City | Ho Chi Minh |
| Postcode | 700000 |

## 5. Tài khoản test
Chưa có. Đăng ký mới trên Dev bằng email test, **không** commit mật khẩu vào repo.

## 6. Lưu ý
- Dữ liệu lấy từ Store API Dev ngày 22/12/2026, có thể thay đổi – kiểm tra lại bằng
  `GET /wp-json/wc/store/v1/products?per_page=20`.
