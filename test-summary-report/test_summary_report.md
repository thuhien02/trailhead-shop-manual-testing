# Test Summary Report

| Attribute | Details |
|---|---|
| **Project** | Trailhead Shop Manual Testing  |
| **Application URL** | https://www.realbugz.com/en/store/ |
| **Document Type** | Test Summary Report |
| **STLC Phase** | Test Closure |
| **Author** | Nguyễn Thu Hiền |
| **Document Version** | 1.0 |

---

## 1. Mục Tiêu (Objective)

Báo cáo này tổng hợp kết quả kiểm thử hệ thống Trailhead Shop, tập trung vào việc đánh giá các yêu cầu chức năng của hệ thống. Nội dung kiểm thử bao gồm các chức năng chính như quản lý sản phẩm, tìm kiếm, lọc và sắp xếp sản phẩm, đăng ký, đăng nhập, giỏ hàng, danh sách yêu thích, mã khuyến mãi, đặt hàng, thanh toán và quản lý tài khoản, đơn hàng.

Kết quả kiểm thử được sử dụng để tổng hợp tình trạng thực hiện kiểm thử, ghi nhận các lỗi phát hiện được và đánh giá mức độ đáp ứng của hệ thống đối với các yêu cầu đã xác định.

---

## 2. Phạm Vi Kiểm Thử (Scope of Testing)

Các module thuộc phạm vi kiểm thử:

- Đăng ký (Registration)
- Đăng nhập (Login)
- Hồ sơ cá nhân (Profile)
- Danh sách sản phẩm (Product Listing)
- Tìm kiếm & Bộ lọc (Search & Filter)
- Chi tiết sản phẩm (Product Details)
- Giỏ hàng (Cart)
- Mã giảm giá (Promo Code)
- Danh sách yêu thích (Wishlist)
- Đặt hàng (Checkout)
- Thanh toán (Payment)
- Quản lý đơn hàng (Order Management)

---

## 3. Thực Thi Kiểm Thử & Đo Lường Chất Lượng (Test Execution & Quality Metrics)

### 3.1. Thống Kê Tổng Quan (Overall Statistics)

| Chỉ số | Giá trị |
|---|:---:|
| **Tổng số test case đã viết** | **319** |
| **Tổng số test case đã thực thi** | **319** |
| **Số test case đạt (Pass)** | **280** |
| **Số test case không đạt (Fail)** | **39** |
| **Số test case chưa thực thi** | **0** |
| **Tỷ lệ đạt tổng thể (%)** | **87.77%** |
| **Số bug đã ghi nhận** | **39** |

---

### 3.2. Kết Quả Thực Thi Theo Module (Module-Wise Execution Results)

| Module | Total TCs | Passed | Failed | Not Executed | Pass % |
|:---|---:|---:|---:|---:|---:|
| **Registration** | 34 | 31 | 3 | 0 | 91.18% |
| **Login** | 13 | 11 | 2 | 0 | 84.62% |
| **Profile** | 27 | 25 | 2 | 0 | 92.59% |
| **Search & Filter** | 30 | 25 | 5 | 0 | 83.33% |
| **Product Listing** | 25 | 20 | 5 | 0 | 80.00% |
| **Product Details** | 35 | 31 | 4 | 0 | 88.57% |
| **Wishlist** | 11 | 9 | 2 | 0 | 81.82% |
| **Cart** | 27 | 27 | 0 | 0 | 100.00% |
| **Promo Code** | 15 | 11 | 4 | 0 | 73.33% |
| **Checkout** | 63 | 55 | 8 | 0 | 87.30% |
| **Payment** | 24 | 23 | 1 | 0 | 95.83% |
| **Order Management** | 15 | 12 | 3 | 0 | 80.00% |
| **TOTAL** | **319** | **280** | **39** | **0** | **87.77%** |

---

## 4. Tổng Hợp Lỗi (Defect Summary)

### Danh Sách Lỗi Đã Ghi Nhận (Defects Logged)

*Tổng số lỗi đã ghi nhận: 39.*

| Bug ID | Module | Description | Severity | Priority | Status |
|---|---|---|:---:|:---:|:---:|
| **BUG-001** | Registration | Hệ thống không chấp nhận tên hợp lệ chứa chữ cái Cyrillic | Medium | Medium | Open |
| **BUG-002** | Registration | Hệ thống cho phép đăng ký email đã tồn tại bằng chữ in hoa | High | High | Open |
| **BUG-003** | Registration | Hệ thống cho phép đăng ký với mật khẩu 21 ký tự | Medium | Medium | Open |
| **BUG-004** | Login | Hệ thống hiển thị "No user with this email." thay vì "Incorrect email or password." khi đăng nhập bằng email chưa đăng ký | Medium | Medium | Open |
| **BUG-005** | Login | Hệ thống hiển thị "Wrong password." thay vì "Incorrect email or password." khi đăng nhập với mật khẩu sai | Medium | Medium | Open |
| **BUG-006** | Profile | Hệ thống cho phép đổi mật khẩu khi Current password không chính xác | High | High | Open |
| **BUG-007** | Profile | Hệ thống cho phép đổi mật khẩu với New password dài 21 ký tự | Medium | Medium | Open |
| **BUG-008** | Search & Filter | Hệ thống không loại bỏ khoảng trắng ở cuối từ khóa khi tìm kiếm | Medium | Medium | Open |
| **BUG-009** | Search & Filter | Hệ thống không thực hiện tìm kiếm với từ khóa gồm 2 ký tự | Medium | Medium | Open |
| **BUG-010** | Search & Filter | Hệ thống không hiển thị sản phẩm có giá đúng bằng Price To khi lọc giá | Medium | Medium | Open |
| **BUG-011** | Search & Filter | Hệ thống không hiển thị sản phẩm khi Price From và Price To có cùng giá trị | Medium | Medium | Open |
| **BUG-012** | Search & Filter | Hệ thống đặt lại cách sắp xếp về Popularity khi quay lại Catalog từ trang sản phẩm | Medium | Medium | Open |
| **BUG-013** | Product Listing | Hệ thống hiển thị số lượng danh mục Tents là 7 trong khi có 8 sản phẩm | Low | Low | Open |
| **BUG-014** | Product Listing | Hệ thống chỉ hiển thị 59 sản phẩm qua các trang Catalog thay vì 64 sản phẩm | Medium | Medium | Open |
| **BUG-015** | Product Listing | Sản phẩm Accessory Cord 5 mm × 20 m hiển thị sai hình ảnh | Low | Low | Open |
| **BUG-016** | Product Listing | Hệ thống sắp xếp "Price: low to high" theo giá gốc thay vì giá bán đối với sản phẩm giảm giá | Medium | Medium | Open |
| **BUG-017** | Product Listing | Hệ thống cho phép một khách hàng thêm quá 10 sản phẩm cùng loại vào giỏ từ Catalog | High | High | Open |
| **BUG-018** | Product Details | Hệ thống không áp dụng bộ lọc danh mục khi nhấn liên kết Sleeping bags trên thanh Breadcrumb | Medium | Medium | Open |
| **BUG-019** | Product Details | Hệ thống cho phép thêm số lượng sản phẩm vượt quá tồn kho vào giỏ hàng | Medium | Medium | Open |
| **BUG-020** | Product Details | Hệ thống không chuyển hướng người dùng về đúng trang sản phẩm ban đầu sau khi đăng nhập | Medium | Medium | Open |
| **BUG-021** | Product Details | Hệ thống không loại bỏ khoảng trắng ở đầu và cuối khi kiểm tra độ dài nội dung đánh giá sản phẩm | Low | Low | Open |
| **BUG-022** | Wishlist | Hệ thống bị crash khi thêm sản phẩm thứ 4 vào Wishlist | High | High | Open |
| **BUG-023** | Wishlist | Số lượng trên icon Wishlist ở Header không được cập nhật ngay sau khi xóa sản phẩm | Low | Low | Open |
| **BUG-024** | Promo Code | Hệ thống không chấp nhận mã khuyến mãi hợp lệ khi nhập bằng chữ thường | Medium | Medium | Open |
| **BUG-025** | Promo Code | Mã TREK10 vẫn được áp dụng cho sản phẩm đang giảm giá | High | High | Open |
| **BUG-026** | Promo Code | Mã SAVE15 vẫn được áp dụng khi tổng tiền hàng giảm xuống dưới $100 | High | High | Open |
| **BUG-027** | Promo Code | Hệ thống hiển thị "Promo code not found" thay vì "This promo code has expired" khi nhập mã SUMMER24 đã hết hạn | Low | Low | Open |
| **BUG-028** | Checkout | Hệ thống cho phép đặt hàng với số điện thoại 16 chữ số | Medium | Medium | Open |
| **BUG-029** | Checkout | Hệ thống cho phép đặt hàng với mã ZIP 4 chữ số | Medium | Medium | Open |
| **BUG-030** | Checkout | Phí giao hàng Courier được miễn phí khi tổng tiền hàng sau giảm giá dưới $150 | High | High | Open |
| **BUG-031** | Checkout | Phí giao hàng Express được miễn phí khi áp dụng mã FREESHIP | High | High | Open |
| **BUG-032** | Checkout | Hệ thống tạo nhiều đơn hàng khi nhấn nút Place order liên tục nhiều lần | High | High | Open |
| **BUG-033** | Checkout | Mã đơn hàng không tăng tuần tự khi tạo đơn hàng mới | Low | Low | Open |
| **BUG-034** | Checkout | Hệ thống không trừ tồn kho sau khi đặt đơn hàng có 1 sản phẩm | High | High | Open |
| **BUG-035** | Checkout | Hệ thống không trừ tồn kho của sản phẩm cuối cùng khi đặt đơn hàng nhiều sản phẩm | High | High | Open |
| **BUG-036** | Payment | Hệ thống không chấp nhận thẻ có Expiry Date là tháng/năm hiện tại | High | High | Open |
| **BUG-037** | Order Management | Tồn kho không được hoàn trả sau khi hủy đơn hàng | High | High | Open |
| **BUG-038** | Order Management | Hệ thống vẫn cho phép hủy đơn hàng đã ở trạng thái Shipped | High | High | Open |
| **BUG-039** | Order Management | Người dùng có thể xem và hủy đơn hàng của người dùng khác | Critical | Highest | Open |

---

## 5. Đánh Giá Tiêu Chí Kết Thúc (Exit Criteria Status)

- [x] **100% test cases đã được thực thi đầy đủ:** ĐẠT (319/319 cases).
- [x] **Test Summary Report đã được hoàn thiện:** ĐẠT.

---
