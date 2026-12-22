# Test case – Module Tài khoản (My Account)

- Môi trường: **Dev** – https://ecom-dev.thuchanhtest.com/my-account/
- Tài liệu module: [docs/account.md](../docs/account.md)
- Dữ liệu: email dạng `qa+{timestamp}@example.com` (xem [docs/test-data.md](../docs/test-data.md)). Với case cần nhận mail, dùng hộp thư test thật.
- Không ghi mật khẩu thật vào file này.
- Ưu tiên: **H** = cao, **M** = trung bình, **L** = thấp.

## Mục lục
- [1. Đăng nhập](#1-đăng-nhập)
- [2. Đăng ký](#2-đăng-ký)
- [3. Quên mật khẩu](#3-quên-mật-khẩu)
- [4. Dashboard và điều hướng](#4-dashboard-và-điều-hướng)
- [5. Orders và Downloads](#5-orders-và-downloads)
- [6. Addresses](#6-addresses)
- [7. Account details](#7-account-details)
- [8. Đăng xuất và phân quyền](#8-đăng-xuất-và-phân-quyền)
- [9. Cần xác nhận](#9-cần-xác-nhận)

## 1. Đăng nhập
| ID | Tiêu đề | Tiền điều kiện | Các bước | Kết quả mong đợi | Ưu tiên |
|---|---|---|---|---|---|
| ACC-01 | Login bằng email + mật khẩu đúng | Có tài khoản test, chưa login | 1. Vào `/my-account/`<br>2. Nhập email, mật khẩu đúng<br>3. Bấm **Log in** | Vào Dashboard, hiện lời chào "Hello {tên}" | H |
| ACC-02 | Login bằng username + mật khẩu đúng | Như ACC-01 | 1. Nhập username, mật khẩu đúng<br>2. Bấm **Log in** | Vào Dashboard | H |
| ACC-03 | Login sai mật khẩu | Có tài khoản test | 1. Nhập email đúng, mật khẩu sai<br>2. Bấm **Log in** | Báo lỗi, vẫn ở trang login, không vào Dashboard | H |
| ACC-04 | Login email không tồn tại | – | 1. Nhập email chưa đăng ký + mật khẩu bất kỳ<br>2. Bấm **Log in** | Báo lỗi. Ghi lại nội dung lỗi: có lộ "email chưa đăng ký" hay không | H |
| ACC-05 | Bỏ trống username | – | 1. Để trống username, nhập mật khẩu<br>2. Bấm **Log in** | Báo lỗi bắt buộc nhập username | M |
| ACC-06 | Bỏ trống mật khẩu | – | 1. Nhập username, để trống mật khẩu<br>2. Bấm **Log in** | Báo lỗi bắt buộc nhập mật khẩu | M |
| ACC-07 | Email có khoảng trắng đầu/cuối, chữ hoa | Có tài khoản test | 1. Nhập `  QA+xxx@Example.com  ` + mật khẩu đúng<br>2. Bấm **Log in** | Login thành công (email không phân biệt hoa thường, tự cắt khoảng trắng) | L |
| ACC-08 | Mật khẩu phân biệt hoa thường | Có tài khoản test | 1. Nhập mật khẩu đúng nhưng đổi hoa/thường<br>2. Bấm **Log in** | Báo lỗi sai mật khẩu | M |
| ACC-09 | Remember me | Có tài khoản test | 1. Tick **Remember me**, login<br>2. Đóng hẳn trình duyệt, mở lại `/my-account/` | Vẫn đang login | M |
| ACC-10 | Không tick Remember me | Có tài khoản test | 1. Không tick, login<br>2. Đóng hẳn trình duyệt, mở lại `/my-account/` | Phải login lại | L |
| ACC-11 | Ẩn/hiện mật khẩu | – | 1. Nhập mật khẩu<br>2. Bấm icon con mắt (nếu có) | Mật khẩu chuyển giữa dạng ẩn (•••) và chữ thường | L |
| ACC-12 | Login bằng phím Enter | Có tài khoản test | 1. Nhập thông tin đúng<br>2. Nhấn Enter ở ô mật khẩu | Login thành công | L |

## 2. Đăng ký
| ID | Tiêu đề | Tiền điều kiện | Các bước | Kết quả mong đợi | Ưu tiên |
|---|---|---|---|---|---|
| ACC-13 | Đăng ký email hợp lệ | Chưa login, email mới | 1. Vào `/my-account/`<br>2. Nhập email mới ở cột **Register**<br>3. Bấm **Register** | Tạo tài khoản, tự login vào Dashboard; có email gửi link đặt mật khẩu | H |
| ACC-14 | Đặt mật khẩu từ email đăng ký | Đã làm ACC-13 | 1. Mở email, bấm link đặt mật khẩu<br>2. Nhập mật khẩu mới, lưu<br>3. Logout, login lại bằng mật khẩu mới | Login thành công | H |
| ACC-15 | Đăng ký email đã tồn tại | Có tài khoản test | 1. Nhập email đã đăng ký<br>2. Bấm **Register** | Báo lỗi email đã được đăng ký, gợi ý login | H |
| ACC-16 | Đăng ký email sai định dạng | – | Thử lần lượt: `abc`, `abc@`, `@abc.com`, `abc@abc`<br>Bấm **Register** | Báo lỗi định dạng email, không tạo tài khoản | M |
| ACC-17 | Đăng ký bỏ trống email | – | 1. Để trống email<br>2. Bấm **Register** | Báo lỗi bắt buộc nhập email | M |
| ACC-18 | Đăng ký email khác hoa/thường với email đã có | Có tài khoản `qa+1@example.com` | 1. Nhập `QA+1@EXAMPLE.COM`<br>2. Bấm **Register** | Báo lỗi email đã tồn tại (không tạo tài khoản trùng) | L |
| ACC-19 | Hiển thị nội dung form đăng ký | – | Quan sát cột **Register** | Có ghi chú "A link to set a new password..." và đoạn privacy policy, link privacy hoạt động | L |

## 3. Quên mật khẩu
| ID | Tiêu đề | Tiền điều kiện | Các bước | Kết quả mong đợi | Ưu tiên |
|---|---|---|---|---|---|
| ACC-20 | Mở trang quên mật khẩu | – | 1. Ở trang login, bấm **Lost your password?** | Chuyển tới `/my-account/lost-password/` | M |
| ACC-21 | Reset bằng email đã đăng ký | Có tài khoản test, hộp thư thật | 1. Nhập email<br>2. Bấm **Reset password** | Báo đã gửi email; nhận được email có link reset | H |
| ACC-22 | Reset bằng username | Như ACC-21 | 1. Nhập username<br>2. Bấm **Reset password** | Như ACC-21 | M |
| ACC-23 | Reset bằng email không tồn tại | – | 1. Nhập email chưa đăng ký<br>2. Bấm **Reset password** | Thông báo phù hợp. Ghi lại: có lộ "email không tồn tại" hay không | M |
| ACC-24 | Reset bỏ trống | – | Bấm **Reset password** khi ô trống | Báo lỗi bắt buộc nhập | L |
| ACC-25 | Đặt mật khẩu mới qua link | Đã làm ACC-21 | 1. Bấm link trong email<br>2. Nhập mật khẩu mới 2 lần giống nhau, lưu<br>3. Login bằng mật khẩu mới | Login thành công; mật khẩu cũ không còn dùng được | H |
| ACC-26 | Mật khẩu mới nhập lại không khớp | Đang ở trang đặt mật khẩu mới | 1. Nhập 2 ô khác nhau<br>2. Lưu | Báo lỗi không khớp, không đổi mật khẩu | M |
| ACC-27 | Mật khẩu mới quá yếu | Đang ở trang đặt mật khẩu mới | 1. Nhập `123`<br>2. Lưu | Hiện thanh độ mạnh "Very weak"; không cho lưu hoặc yêu cầu mật khẩu mạnh hơn | M |
| ACC-28 | Dùng lại link reset đã dùng | Đã làm ACC-25 | Mở lại link reset cũ | Báo link không hợp lệ/hết hạn | M |

## 4. Dashboard và điều hướng
| ID | Tiêu đề | Tiền điều kiện | Các bước | Kết quả mong đợi | Ưu tiên |
|---|---|---|---|---|---|
| ACC-29 | Menu Dashboard đầy đủ | Đã login | Quan sát menu bên trái | Có: Dashboard, Orders, Downloads, Addresses, Account details, Logout | H |
| ACC-30 | Link trong menu đúng endpoint | Đã login | Bấm lần lượt từng mục | Mở đúng URL theo bảng ở [docs/account.md](../docs/account.md#4-dashboard-sau-đăng-nhập); mục đang chọn được tô đậm | M |
| ACC-31 | Link nhanh trong lời chào | Đã login | Bấm các link "recent orders", "addresses", "account details" trong đoạn giới thiệu | Mở đúng trang tương ứng | L |
| ACC-32 | Link "My Account" trên header | Đã login | Bấm "My Account" trên header từ trang chủ | Vào Dashboard | L |
| ACC-33 | Giao diện mobile | Đã login | Mở `/my-account/` ở màn hình 375px | Menu và nội dung không vỡ layout, bấm được | L |

## 5. Orders và Downloads
| ID | Tiêu đề | Tiền điều kiện | Các bước | Kết quả mong đợi | Ưu tiên |
|---|---|---|---|---|---|
| ACC-34 | Orders khi chưa có đơn | Tài khoản mới | Vào **Orders** | Thông báo chưa có đơn + nút tới Shop/Browse products | M |
| ACC-35 | Đơn mới xuất hiện trong Orders | Đã login, đặt 1 đơn trên Dev | Vào **Orders** | Có đơn vừa đặt: số đơn, ngày, trạng thái, tổng tiền đúng | H |
| ACC-36 | Xem chi tiết đơn | Có ≥1 đơn | Bấm **View** ở 1 đơn | Hiện đúng sản phẩm, số lượng, giá, địa chỉ billing | H |
| ACC-37 | Phân trang Orders | Có >10 đơn | Bấm **Next/Previous** | Chuyển trang đúng, không lặp/thiếu đơn | L |
| ACC-38 | Downloads khi chưa mua | Tài khoản mới | Vào **Downloads** | Thông báo chưa có file tải | L |
| ACC-39 | Downloads sau khi mua khoá học | Đơn đã hoàn tất, sản phẩm có file tải | Vào **Downloads**, bấm link tải | Có file, tải được (cần xác nhận khoá học có file không) | M |

## 6. Addresses
| ID | Tiêu đề | Tiền điều kiện | Các bước | Kết quả mong đợi | Ưu tiên |
|---|---|---|---|---|---|
| ACC-40 | Thêm/sửa Billing address | Đã login | 1. **Addresses** → Edit Billing<br>2. Nhập theo địa chỉ mẫu ở test-data<br>3. **Save address** | Báo lưu thành công, địa chỉ hiển thị đúng | H |
| ACC-41 | Billing bỏ trống trường bắt buộc | Đã login | 1. Xoá First name (hoặc trường bắt buộc khác)<br>2. Save | Báo lỗi đúng trường, không lưu | M |
| ACC-42 | Billing email/phone sai định dạng | Đã login | Nhập email `abc`, phone `abc`, Save | Báo lỗi định dạng | M |
| ACC-43 | Thêm/sửa Shipping address | Đã login, có mục Shipping | Như ACC-40 với Shipping | Lưu thành công (khoá học online có thể không có Shipping – ghi nhận) | L |
| ACC-44 | Địa chỉ đã lưu tự điền ở Checkout | Đã làm ACC-40 | Thêm sản phẩm vào giỏ → vào Checkout | Form Billing tự điền đúng địa chỉ đã lưu | M |

## 7. Account details
| ID | Tiêu đề | Tiền điều kiện | Các bước | Kết quả mong đợi | Ưu tiên |
|---|---|---|---|---|---|
| ACC-45 | Sửa tên và display name | Đã login | 1. **Account details**<br>2. Sửa First/Last/Display name<br>3. **Save changes** | Lưu thành công; lời chào Dashboard dùng display name mới | M |
| ACC-46 | Bỏ trống trường bắt buộc | Đã login | Xoá First name hoặc Display name, Save | Báo lỗi bắt buộc | M |
| ACC-47 | Đổi email hợp lệ | Đã login | Sửa email sang email mới, Save | Lưu thành công; login được bằng email mới | M |
| ACC-48 | Đổi sang email đã có người dùng | Có 2 tài khoản test | Nhập email của tài khoản kia, Save | Báo lỗi email đã được dùng | M |
| ACC-49 | Đổi mật khẩu thành công | Đã login | 1. Nhập Current password đúng<br>2. New + Confirm giống nhau<br>3. Save<br>4. Logout, login bằng mật khẩu mới | Login thành công; mật khẩu cũ không còn dùng được | H |
| ACC-50 | Current password sai | Đã login | Nhập Current sai, New + Confirm hợp lệ, Save | Báo lỗi mật khẩu hiện tại sai, không đổi | H |
| ACC-51 | New và Confirm không khớp | Đã login | Nhập Current đúng, New ≠ Confirm, Save | Báo lỗi không khớp | M |
| ACC-52 | Để trống phần mật khẩu | Đã login | Chỉ sửa tên, bỏ trống 3 ô mật khẩu, Save | Lưu tên thành công, mật khẩu giữ nguyên | M |

## 8. Đăng xuất và phân quyền
| ID | Tiêu đề | Tiền điều kiện | Các bước | Kết quả mong đợi | Ưu tiên |
|---|---|---|---|---|---|
| ACC-53 | Logout | Đã login | Bấm **Logout** (xác nhận nếu được hỏi) | Về trang login, header không còn trạng thái đã login | H |
| ACC-54 | Bấm Back sau logout | Đã làm ACC-53 | Bấm nút Back trình duyệt, reload | Không xem được dữ liệu tài khoản, yêu cầu login | M |
| ACC-55 | Truy cập trang con khi chưa login | Chưa login | Mở thẳng `/my-account/orders/`, `/edit-address/`, `/edit-account/` | Hiện form login, không lộ dữ liệu | H |
| ACC-56 | Xem đơn của tài khoản khác | 2 tài khoản A, B; B có đơn | Login A, mở `/my-account/view-order/{ID đơn của B}/` | Báo không hợp lệ, không hiện đơn của B | H |
| ACC-57 | Giỏ hàng sau login | Chưa login, có SP trong giỏ | Login | Giỏ vẫn giữ sản phẩm (hoặc gộp với giỏ cũ của tài khoản) | M |

## 9. Cần xác nhận
- Nội dung lỗi khi login/reset sai (ACC-04, ACC-23) – có lộ tài khoản tồn tại hay không.
- Đăng ký có tự login ngay không (ACC-13).
- Có mục Shipping address và Downloads không (ACC-39, ACC-43) – khoá học online.
- Rule độ mạnh mật khẩu (ACC-27).
- Có hộp thư test để nhận email (ACC-14, ACC-21, ACC-25).
