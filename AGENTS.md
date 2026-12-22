# AGENTS.md — NN QA Agent

## Tổng quan dự án
QA cho site **e-commerce bán khoá học QA & Testing** (WordPress + WooCommerce, theme Botiga).
Phạm vi: kiểm thử chức năng, UI và luồng mua hàng (duyệt → giỏ hàng → thanh toán → đơn hàng).

## Nguyên tắc
- Khi viết tài liệu, phong cách ngắn gọn. Chữ nghĩa dùng đơn giản, dễ hiểu, dùng gạch đầu dòng hoặc dạng bảng
- Khi có kiến thức mới, luôn hỏi người dùng có cập nhật/ tạo mới docs không
- Mỗi khi chat với tôi, tôi không đồng ý, phải làm lại, hãy tự nghĩ xem cần cập nhật/ thêm mới gì trong docs và đề xuất để lần sau không làm sai nữa.

## Môi trường
| Môi trường | URL | Mục đích |
|---|---|---|
| Dev | https://ecom-dev.thuchanhtest.com/ | Kiểm thử tính năng, được tạo dữ liệu/đơn test |
| Production | https://ecom.thuchanhtest.com/ | Chỉ smoke test read-only |

## Cấu trúc thư mục

| Đường dẫn | Mô tả |
|---|---|
| [`docs/AGENTS.md`](docs/AGENTS.md) | Tài liệu dự án (test cases, API docs, ghi chú QA) |
| `AGENTS.md` | File này — hướng dẫn cho agent |

## Quy tắc cho agent
- Mặc định làm việc trên **Dev**; không đặt hàng hay tạo tài khoản trên Production.
- Test case: ID (`PRD-`, `CART-`, `CHK-`, `ACC-`, `BLG-`), tiêu đề, tiền điều kiện, các bước, kết quả mong đợi.
- Bug report: môi trường, các bước tái hiện, kết quả thực tế/mong đợi, ảnh chụp màn hình.
- Không commit mật khẩu/tài khoản test; tài liệu mới để trong [docs/](docs/), viết tiếng Việt.
