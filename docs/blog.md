# Module Blog

## Mục lục
- [1. Tổng quan](#1-tổng-quan)
- [2. Danh sách bài viết](#2-danh-sách-bài-viết)
- [3. Trang chi tiết bài viết](#3-trang-chi-tiết-bài-viết)
- [4. API](#4-api)
- [5. Gợi ý test case](#5-gợi-ý-test-case)

## 1. Tổng quan
- URL `/blog/`, link "Blog" trên menu header.
- Mỗi thẻ bài: ngày đăng, tiêu đề, đoạn trích (excerpt).
- Nội dung blog là kiến thức QA, có thể dùng làm tài liệu tham khảo cho team.

## 2. Danh sách bài viết
| ID | Tiêu đề | Slug |
|---|---|---|
| 2729 | BDD là gì? Viết test case bằng Gherkin cho dân QA | `/bdd-la-gi-viet-test-case-bang-gherkin/` |
| 2728 | Cách viết bug report chuẩn mà Developer không thể cãi | `/cach-viet-bug-report-chuan/` |
| 2727 | Smoke test, Sanity test và Regression test | `/smoke-sanity-regression-test-khac-nhau/` |
| 2726 | Playwright cho QA: viết automation test đầu tiên | `/playwright-cho-qa-viet-test-dau-tien/` |
| 2725 | API Testing là gì? Checklist từ A đến Z | `/api-testing-la-gi-checklist-tu-a-den-z/` |
| 2724 | 7 kỹ thuật thiết kế test case kinh điển | `/ky-thuat-thiet-ke-test-case-kinh-dien/` |
| 2723 | ISTQB là gì? Lộ trình chứng chỉ cho Tester | `/istqb-la-gi-lo-trinh-chung-chi-cho-tester/` |
Tất cả đăng ngày **21/12/2026**.

## 3. Trang chi tiết bài viết
- URL dạng `/{slug}/` (không có tiền tố `/blog/`).
- Kiểm tra: tiêu đề, nội dung, ngày, điều hướng bài trước/sau, form bình luận (nếu bật).

## 4. API
- `GET /wp-json/wp/v2/posts?per_page=20` – danh sách bài.
- `GET /wp-json/wp/v2/pages` – trang: Blog, My account, Checkout, Cart, Shop, Sample Page.

## 5. Gợi ý test case
| ID | Kịch bản | Kết quả mong đợi |
|---|---|---|
| BLG-01 | Mở /blog | Hiển thị 7 bài, mới nhất ở đầu |
| BLG-02 | Click tiêu đề bài | Mở đúng trang chi tiết |
| BLG-03 | Mở slug không tồn tại | Trang 404 |
| BLG-04 | Kiểm tra `/sample-page/` | Trang mặc định WP – nên ẩn/xoá (ghi nhận) |
