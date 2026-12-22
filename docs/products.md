# Module Sản phẩm (Shop, Danh mục, Tìm kiếm, Chi tiết)

## Mục lục
- [1. Trang Shop](#1-trang-shop)
- [2. Danh mục](#2-danh-mục)
- [3. Sắp xếp](#3-sắp-xếp)
- [4. Tìm kiếm](#4-tìm-kiếm)
- [5. Trang chi tiết sản phẩm](#5-trang-chi-tiết-sản-phẩm)
- [6. Đánh giá (Reviews)](#6-đánh-giá-reviews)
- [7. Gợi ý test case](#7-gợi-ý-test-case)

## 1. Trang Shop
- URL `/` – hiển thị "Showing all 10 results", tất cả sản phẩm có nhãn **Sale!**.
- Mỗi thẻ: ảnh, tên, giá gốc (gạch ngang), giá sale, nút **Add to cart**.
- Danh sách sản phẩm: xem [test-data.md](test-data.md#1-sản-phẩm).

## 2. Danh mục
| Danh mục | URL | Số SP |
|---|---|---|
| Chứng chỉ | `/product-category/chung-chi/` | 6 |
| Playwright | `/product-category/playwright/` | 3 |
| Công cụ | `/product-category/cong-cu/` | 1 ("Showing the single result") |
Có breadcrumb `Home / {Danh mục}`.

## 3. Sắp xếp
Dropdown: Default sorting · popularity · average rating · latest · price low→high · price high→low.
Tham số URL: `?orderby=popularity|rating|date|price|price-desc`.

## 4. Tìm kiếm
- URL: `/?s={kw}&post_type=product`, tiêu đề `Search results: "{kw}"`.
- `istqb` → 6 kết quả (không phân biệt hoa thường).
- Không có kết quả → "No products were found matching your selection."

## 5. Trang chi tiết sản phẩm
- Breadcrumb, nhãn Sale!, tên, giá gốc/giá sale, mô tả ngắn.
- Ô số lượng có nút **−/+** (tối đa 9999), nút **Add to cart**.
- Meta: **SKU** (`COURSE-xx`), **Category**.
- Tab **Description** (link khoá gốc Udemy, playlist video, diễn đàn) và **Reviews (n)**.
- Khối **Related products** (3 sản phẩm cùng danh mục).

## 6. Đánh giá (Reviews)
- Form: Rating* (Perfect/Good/Average/Not that bad/Very poor), Review*, Name*, Email*.
- Checkbox "Save my name, email…". Hiện tại chưa có review nào.

## 7. Gợi ý test case
| ID | Kịch bản | Kết quả mong đợi |
|---|---|---|
| PRD-01 | Mở từng danh mục | Đúng số SP, đúng breadcrumb |
| PRD-02 | Sort price low→high | Giá sale tăng dần |
| PRD-03 | Tìm kiếm từ khoá rỗng / ký tự đặc biệt | Không lỗi, thông báo phù hợp |
| PRD-04 | Nhập số lượng 0, âm, >9999 | Bị chặn / báo lỗi |
| PRD-05 | Gửi review thiếu rating | Báo lỗi trường bắt buộc |
