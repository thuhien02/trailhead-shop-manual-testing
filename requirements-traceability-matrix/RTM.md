# REQUIREMENT TRACEABILITY MATRIX (RTM)

## Module 1 – Registration

| Requirement ID | Requirement | Linked test cases | Test results | Defect |
| --- | --- | --- | --- | --- |
| R1_REG | Người dùng có thể đăng ký tài khoản với thông tin hợp lệ. | REG-001 | Passed | - |
| R2_REG | Name, Email, Password và Confirm Password là các trường bắt buộc khi đăng ký. | REG-002 → REG-004, REG-014, REG-022, REG-031 | Passed | - |
| R3_REG | Hệ thống phải kiểm tra Name có độ dài từ 2 đến 30 ký tự và chỉ gồm chữ Latin (kể cả chữ có dấu như é, ü, ñ), chữ Cyrillic, dấu cách và dấu gạch nối (-). | REG-005 → REG-013 | REG-010 failed; others passed | BUG-001 |
| R4_REG | Hệ thống phải kiểm tra Email đúng định dạng. | REG-015 → REG-018 | Passed | - |
| R5_REG | Hệ thống loại bỏ khoảng trắng ở đầu và cuối Email. | REG-019 | Passed | - |
| R6_REG | Hệ thống không cho phép đăng ký bằng Email đã tồn tại, không phân biệt chữ hoa/thường. | REG-020, REG-021 | REG-021 failed; others passed | BUG-002 |
| R7_REG | Hệ thống phải kiểm tra Password có độ dài từ 8 đến 20 ký tự và chứa ít nhất một chữ cái, một chữ số. | REG-023 → REG-028 | REG-026 failed; others passed | BUG-003 |
| R8_REG | Người dùng có thể hiển thị hoặc ẩn mật khẩu đã nhập bằng nút Show/Hide. | REG-029, REG-030 | Passed | - |
| R9_REG | Hệ thống phải kiểm tra Confirm Password khớp với Password. | REG-001, REG-032 | Passed | - |
| R10_REG | Người dùng phải chấp nhận Điều khoản sử dụng trước khi đăng ký tài khoản. | REG-002, REG-033 | Passed | - |

## Module 2 – Login

| Requirement ID | Requirement | Linked test cases | Test results | Defect |
| --- | --- | --- | --- | --- |
| R1_LOGIN | Người dùng có thể đăng nhập bằng Email và Password hợp lệ. | LOGIN-001 | Passed | - |
| R2_LOGIN | Hệ thống không cho phép đăng nhập khi Email hoặc Password bị bỏ trống. | LOGIN-002 → LOGIN-005 | Passed | - |
| R3_LOGIN | Hệ thống phải hiển thị thông báo “Incorrect email or password” khi Email hoặc Password không chính xác. | LOGIN-006, LOGIN-007 | LOGIN-006, LOGIN-007 failed | BUG-004, BUG-005 |
| R4_LOGIN | Hệ thống loại bỏ khoảng trắng ở đầu và cuối Email trước khi đăng nhập. | LOGIN-008 | Passed | - |
| R5_LOGIN | Người dùng có thể hiển thị hoặc ẩn Password đã nhập bằng nút Show/Hide. | LOGIN-009, LOGIN-010 | Passed | - |
| R6_LOGIN | Hệ thống duy trì trạng thái đăng nhập sau khi đóng tab. | LOGIN-012 | Passed | - |
| R7_LOGIN | Người dùng có thể đăng xuất khỏi tài khoản bằng nút Sign out. | LOGIN-013 | Passed | - |

## Module 3 – Profile

| Requirement ID | Requirement | Linked test cases | Test results | Defect |
| --- | --- | --- | --- | --- |
| R1_PROF | Người dùng đã đăng nhập có thể xem thông tin hồ sơ của mình trên trang My account. | PROF-001 | Passed | - |
| R2_PROF | Người dùng chưa đăng nhập truy cập trang My account sẽ được chuyển hướng đến trang Sign in. | PROF-002 | Passed | - |
| R3_PROF | Hệ thống không cho phép người dùng chỉnh sửa Email trong Profile. | PROF-003 | Passed | - |
| R4_PROF | Người dùng đã đăng nhập có thể cập nhật Name trong Profile. | PROF-004 | Passed | - |
| R5_PROF | Hệ thống phải kiểm tra Name có độ dài từ 2 đến 30 ký tự và chỉ gồm chữ cái, dấu cách và dấu gạch nối (-). | PROF-005 → PROF-012 | Passed | - |
| R6_PROF | Hệ thống phải loại bỏ khoảng trắng ở đầu và cuối Name trước khi lưu. | PROF-013 | Passed | - |
| R7_PROF | Hệ thống phải yêu cầu nhập đủ Current password, New password và Confirm password để đổi mật khẩu. | PROF-014 → PROF-017 | Passed | - |
| R8_PROF | Hệ thống phải kiểm tra mật khẩu hiện tại của người dùng trước khi cho phép đổi mật khẩu. | PROF-018 | PROF-018 failed | BUG-006 |
| R9_PROF | Hệ thống phải kiểm tra New password có độ dài từ 8 đến 20 ký tự và chứa ít nhất một chữ cái, một chữ số. | PROF-019 → PROF-024 | PROF-022 failed; others passed | BUG-007 |
| R10_PROF | Hệ thống phải kiểm tra Confirm password khớp với New password. | PROF-025 | Passed | - |
| R11_PROF | Người dùng có thể đăng nhập bằng mật khẩu mới sau khi đổi mật khẩu. | PROF-026 | Passed | - |
| R12_PROF | Người dùng không thể đăng nhập bằng mật khẩu cũ sau khi đổi mật khẩu. | PROF-027 | Passed | - |

## Module 4 – Search & Filter

| Requirement ID | Requirement | Linked test cases | Test results | Defect |
| --- | --- | --- | --- | --- |
| R1_SF | Người dùng có thể tìm kiếm sản phẩm theo tên. | SF-001 | Passed | - |
| R2_SF | Tìm kiếm không phân biệt chữ hoa, chữ thường. | SF-002 | Passed | - |
| R3_SF | Hệ thống loại bỏ khoảng trắng ở đầu và cuối từ khóa trước khi tìm kiếm. | SF-003, SF-004 | SF-004 failed; others passed | BUG-008 |
| R4_SF | Tìm kiếm chỉ được thực hiện khi từ khóa có từ 2 ký tự trở lên. | SF-005, SF-006 | SF-006 failed; others passed | BUG-009 |
| R5_SF | Khi tìm kiếm không có kết quả, hệ thống hiển thị thông báo "Nothing found". | SF-007, SF-028 | Passed | - |
| R6_SF | Người dùng có thể lọc sản phẩm theo một hoặc nhiều danh mục. | SF-008 → SF-011 | Passed | - |
| R7_SF | Người dùng có thể lọc sản phẩm theo khoảng giá From/To. | SF-012 | Passed | - |
| R8_SF | Giá trị From và To phải là số nguyên từ 0 trở lên. | SF-013 → SF-015 | Passed | - |
| R9_SF | Giá trị From không được lớn hơn giá trị To. | SF-016 | Passed | - |
| R10_SF | Kết quả lọc bao gồm sản phẩm có giá bằng From hoặc To. | SF-017 → SF-019 | SF-018, SF-019 failed; others passed | BUG-010, BUG-011 |
| R11_SF | Khi chọn "In stock only", hệ thống chỉ hiển thị sản phẩm còn hàng. | SF-020, SF-021 | Passed | - |
| R12_SF | Search, filters và sorting hoạt động kết hợp với nhau. | SF-022 → SF-027 | Passed | - |
| R13_SF | Khi người dùng quay lại Catalog từ trang sản phẩm, hệ thống giữ nguyên Filter, Sorting và số trang. | SF-029 | SF-029 failed | BUG-012 |

## Module 5 – Product Listing

| Requirement ID | Requirement | Linked test cases | Test results | Defect |
| --- | --- | --- | --- | --- |
| R1_PLP | Catalog có 64 sản phẩm thuộc 8 danh mục. | PLP-001, PLP-002, PLP-003 | PLP-002, PLP-003 failed; others passed | BUG-013, BUG-014 |
| R2_PLP | Thẻ sản phẩm hiển thị ảnh, tên, giá bán, giá gốc gạch ngang khi giảm giá, rating, nút Add to cart và nút Wishlist. | PLP-004 → PLP-006 | PLP-005 failed; others passed | BUG-015 |
| R3_PLP | Sản phẩm hết hàng hiển thị nhãn “Out of stock” và không thể thêm vào giỏ hàng. | PLP-007, PLP-020 | Passed | - |
| R4_PLP | Người dùng có thể sắp xếp sản phẩm theo Popularity (mặc định), giá thấp đến cao, giá cao đến thấp, tên A–Z hoặc rating. | PLP-009 → PLP-013 | PLP-010 failed; others passed | BUG-016 |
| R5_PLP | Catalog hiển thị 12 sản phẩm mỗi trang và số trang bên dưới danh sách. | PLP-003, PLP-014 | PLP-003 failed; others passed | BUG-014 |
| R6_PLP | Người dùng có thể chuyển trang bằng số trang hoặc nút Previous/Next. | PLP-015 → PLP-017 | Passed | - |
| R7_PLP | Danh sách sản phẩm giữ thứ tự sắp xếp đã chọn khi chuyển trang. | PLP-018 | Passed | - |
| R8_PLP | Người dùng có thể mở trang chi tiết sản phẩm từ thẻ sản phẩm. | PLP-008 | Passed | - |
| R9_PLP | Người dùng có thể thêm sản phẩm còn hàng vào giỏ từ Catalog. | PLP-019 | Passed | - |
| R10_PLP | Hệ thống không cho phép thêm sản phẩm vào giỏ với số lượng vượt tồn kho. | PLP-021 | Passed | - |
| R11_PLP | Mỗi khách hàng chỉ được thêm tối đa 10 sản phẩm cùng loại vào giỏ hàng. | PLP-022 | PLP-022 failed | BUG-017 |
| R12_PLP | Người dùng chưa đăng nhập nhấn nút Add to cart sẽ được chuyển hướng đến trang Sign in; sau khi đăng nhập thành công, hệ thống đưa người dùng trở lại trang Catalog ban đầu. | PLP-023 | Passed | - |
| R13_PLP | Người dùng có thể thêm sản phẩm vào Wishlist từ Catalog. | PLP-024 | Passed | - |
| R14_PLP | Người dùng có thể xóa sản phẩm khỏi Wishlist từ Catalog. | PLP-025 | Passed | - |

## Module 6 – Product Details

| Requirement ID | Requirement | Linked test cases | Test results | Defect |
| --- | --- | --- | --- | --- |
| R1_PDP | Breadcrumb hiển thị Catalog → Category → Product; liên kết Catalog và Category mở đúng trang tương ứng. | PDP-001, PDP-002 | PDP-002 failed; others passed | BUG-018 |
| R2_PDP | Trang sản phẩm hiển thị ảnh, tên, danh mục, giá, mô tả và thông số kỹ thuật. | PDP-003 | Passed | - |
| R3_PDP | Trang sản phẩm hiển thị “In stock: N pcs” hoặc “Out of stock” theo tồn kho. | PDP-004 | Passed | - |
| R4_PDP | Số lượng mua từ 1 đến 10 và không vượt quá tồn kho. | PDP-006 → PDP-019 | PDP-013 failed; others passed | BUG-019 |
| R5_PDP | Người dùng chưa đăng nhập nhấn nút Add to cart sẽ được chuyển hướng đến trang Sign in; sau khi đăng nhập thành công, hệ thống đưa người dùng trở lại trang sản phẩm ban đầu. | PDP-020 | PDP-020 failed | BUG-020 |
| R6_PDP | Người dùng có thể thêm sản phẩm vào Wishlist và xóa sản phẩm bằng cách nhấn lại nút. | PDP-021, PDP-022 | Passed | - |
| R7_PDP | Hệ thống chỉ cho phép người dùng đã đăng nhập gửi đánh giá cho sản phẩm; khách chưa đăng nhập sẽ được yêu cầu đăng nhập. | PDP-023 | Passed | - |
| R8_PDP | Trang sản phẩm hiển thị danh sách đánh giá, điểm trung bình với một chữ số thập phân và tổng số lượt đánh giá. | PDP-024 | Passed | - |
| R9_PDP | Người dùng phải chọn số sao đánh giá từ 1 đến 5 để gửi đánh giá. | PDP-025 → PDP-027 | Passed | - |
| R10_PDP | Nội dung đánh giá là bắt buộc, dài 10–500 ký tự; khoảng trắng ở đầu và cuối không được tính vào độ dài. | PDP-028 → PDP-034 | PDP-034 failed; others passed | BUG-021 |
| R11_PDP | Hệ thống chỉ cho phép người dùng gửi một đánh giá cho mỗi sản phẩm. | PDP-035 | Passed | - |

## Module 7 – Wishlist

| Requirement ID | Requirement | Linked test cases | Test results | Defect |
| --- | --- | --- | --- | --- |
| R1_WL | Người dùng có thể thêm sản phẩm vào Wishlist. | WL-001 → WL-003 | WL-002 failed; others passed | BUG-022 |
| R2_WL | Wishlist hiển thị danh sách sản phẩm người dùng đã thêm. | WL-004 | Passed | - |
| R3_WL | Người dùng chưa đăng nhập truy cập trang Wishlist sẽ được chuyển hướng đến trang Sign in. | WL-005 | Passed | - |
| R4_WL | Người dùng có thể mở trang chi tiết sản phẩm từ Wishlist. | WL-006 | Passed | - |
| R5_WL | Người dùng có thể xóa sản phẩm khỏi Wishlist. | WL-007, WL-008 | Passed | - |
| R6_WL | Biểu tượng Wishlist trên Header hiển thị số lượng sản phẩm và cập nhật khi thêm hoặc xóa sản phẩm. | WL-001, WL-009 | WL-009 failed; others passed | BUG-023 |
| R7_WL | Người dùng có thể thêm sản phẩm từ Wishlist vào Cart; sản phẩm hết hàng không thể thêm vào Cart. | WL-010, WL-011 | Passed | - |

## Module 8 – Cart

| Requirement ID | Requirement | Linked test cases | Test results | Defect |
| --- | --- | --- | --- | --- |
| R1_CART | Cart phải hiển thị ảnh, tên, đơn giá, số lượng (nút −/+, ô nhập), thành tiền và nút Remove cho mỗi sản phẩm. | CART-001, CART-002 | Passed | - |
| R2_CART | Người dùng chưa đăng nhập truy cập trang Cart sẽ được chuyển hướng đến trang Sign in. | CART-003 | Passed | - |
| R3_CART | Người dùng có thể xóa sản phẩm khỏi Cart. | CART-004 | Passed | - |
| R4_CART | Hệ thống phải kiểm tra số lượng là số nguyên từ 1 đến 10 và không vượt quá tồn kho. | CART-005 → CART-018 | Passed | - |
| R5_CART | Hệ thống phải cộng dồn số lượng khi người dùng thêm sản phẩm đã có trong Cart. | CART-019 | Passed | - |
| R6_CART | Cart trống phải hiển thị thông báo “Your cart is empty” và liên kết “Go to catalog”. | CART-020, CART-021, CHK-003 | Passed | - |
| R7_CART | Phí giao hàng được tính tại Checkout. | CART-001, CART-024 | Passed | - |
| R8_CART | Hệ thống phải làm tròn các giá trị tiền tệ đến cent. | CART-022 → CART-024 | Passed | - |
| R9_CART | Header phải hiển thị tổng số lượng sản phẩm trong giỏ trên biểu tượng Cart. | CART-025 | Passed | - |

## Module 9 – Promo Code

| Requirement ID | Requirement | Linked test cases | Test results | Defect |
| --- | --- | --- | --- | --- |
| R1_PROMO | Mỗi đơn hàng chỉ áp dụng một mã khuyến mãi. | PROMO-001, PROMO-002 | Passed | - |
| R2_PROMO | Mã khuyến mãi không phân biệt chữ hoa, chữ thường. | PROMO-003 | PROMO-003 failed | BUG-024 |
| R3_PROMO | Hệ thống bỏ khoảng trắng ở đầu và cuối mã khuyến mãi trước khi áp dụng. | PROMO-004, PROMO-006 | Passed | - |
| R4_PROMO | TREK10 giảm 10% và chỉ áp dụng cho sản phẩm chưa được giảm giá. | PROMO-007, PROMO-008 | PROMO-008 failed; others passed | BUG-025 |
| R5_PROMO | SAVE15 giảm $15 khi tổng tiền hàng từ $100 trở lên. | PROMO-009 → PROMO-012 | PROMO-012 failed; others passed | BUG-026 |
| R6_PROMO | FREESHIP miễn phí giao hàng Courier, không áp dụng cho Express. | PROMO-013, CHK-049, CHK-051 | CHK-051 failed; others passed | BUG-031 |
| R7_PROMO | Mã SUMMER24 hết hạn không được áp dụng; hệ thống hiển thị “This promo code has expired”. | PROMO-014 | PROMO-014 failed | BUG-027 |
| R8_PROMO | Hệ thống hiển thị “Promo code not found” khi nhập mã không tồn tại. | PROMO-015 | Passed | - |

## Module 10 – Checkout

| Requirement ID | Requirement | Linked test cases | Test results | Defect |
| --- | --- | --- | --- | --- |
| R1_CHK | Người dùng chưa đăng nhập truy cập trang Checkout sẽ được chuyển hướng đến trang Sign in. | CHK-002 | Passed | - |
| R2_CHK | Recipient, Phone, City, Street and house và ZIP code là các trường bắt buộc khi đặt hàng. | CHK-012 → CHK-017 | Passed | - |
| R3_CHK | Hệ thống tự động điền Recipient theo Name trong Profile. | CHK-005 | Passed | - |
| R4_CHK | Hệ thống phải kiểm tra Recipient có độ dài từ 2 đến 30 ký tự và chỉ gồm chữ cái, dấu cách và dấu gạch nối (-). | CHK-006 → CHK-011 | Passed | - |
| R5_CHK | Hệ thống phải kiểm tra Phone đúng định dạng: dấu “+” theo sau bởi 10–15 chữ số. | CHK-018 → CHK-025 | CHK-022 failed; others passed | BUG-028 |
| R6_CHK | Hệ thống phải kiểm tra City có độ dài từ 2 đến 50 ký tự. | CHK-026 → CHK-029 | Passed | - |
| R7_CHK | Hệ thống phải kiểm tra Street and house có độ dài từ 3 đến 100 ký tự. | CHK-030 → CHK-033 | Passed | - |
| R8_CHK | Hệ thống phải kiểm tra ZIP code gồm 5–6 chữ số. | CHK-034 → CHK-039 | CHK-034 failed; others passed | BUG-029 |
| R9_CHK | Người dùng có thể nhập Comment for the courier (tùy chọn, tối đa 200 ký tự). | CHK-040 → CHK-042 | Passed | - |
| R10_CHK | Hệ thống áp dụng phí $0 cho Store pickup. | CHK-043 | Passed | - |
| R11_CHK | Hệ thống tính phí Courier là $10 và miễn phí khi tổng tiền hàng sau giảm giá từ $150 trở lên. | CHK-044 → CHK-048 | CHK-045 failed; others passed | BUG-030 |
| R12_CHK | Hệ thống áp dụng phí cố định $25 cho Express. | CHK-050, CHK-051 | CHK-051 failed; others passed | BUG-031 |
| R13_CHK | Người dùng có thể chọn một trong hai phương thức thanh toán: Card online hoặc Cash on delivery. | CHK-001, CHK-052, CHK-053 | Passed | - |
| R14_CHK | Hệ thống phải hiển thị tóm tắt đơn hàng và tính chính xác tổng tiền thanh toán. | CHK-054, CHK-055 | Passed | - |
| R15_CHK | Hệ thống chỉ tạo một đơn hàng cho mỗi lần nhấn Place order. | CHK-056, CHK-057 | CHK-057 failed; others passed | BUG-032 |
| R16_CHK | Hệ thống tạo mã đơn theo định dạng RB-XXXXX và tăng tuần tự. | CHK-058, CHK-059 | CHK-059 failed; others passed | BUG-033 |
| R17_CHK | Hệ thống phải làm trống giỏ hàng sau khi đặt hàng thành công. | CHK-060 | Passed | - |
| R18_CHK | Hệ thống phải đặt lại mã khuyến mãi sau khi đặt hàng thành công. | CHK-061 | Passed | - |
| R19_CHK | Hệ thống phải giảm tồn kho sau khi đặt hàng thành công. | CHK-062, CHK-063 | CHK-062, CHK-063 failed | BUG-034, BUG-035 |

## Module 11 – Payment

| Requirement ID | Requirement | Linked test cases | Test results | Defect |
| --- | --- | --- | --- | --- |
| R1_PAY | Người dùng có thể thanh toán đơn hàng bằng thẻ hợp lệ khi đơn ở trạng thái Awaiting payment. | PAY-001 | Passed | - |
| R2_PAY | Card number, Expiry date và CVV là các trường bắt buộc để thanh toán. | PAY-002 → PAY-005 | Passed | - |
| R3_PAY | Hệ thống phải kiểm tra Card number gồm đúng 16 chữ số. | PAY-006 → PAY-009 | Passed | - |
| R4_PAY | Hệ thống phải kiểm tra Expiry date đúng định dạng MM/YY. | PAY-010 → PAY-017 | Passed | - |
| R5_PAY | Hệ thống phải kiểm tra Expiry date không thuộc quá khứ. | PAY-018, PAY-019 | PAY-019 failed; others passed | BUG-036 |
| R6_PAY | Hệ thống phải kiểm tra CVV gồm đúng 3 chữ số. | PAY-020 → PAY-023 | Passed | - |
| R7_PAY | Hệ thống không thanh toán trùng lặp khi nhấn Pay nhiều lần. | PAY-024 | Passed | - |

## Module 12 – Order Management

| Requirement ID | Requirement | Linked test cases | Test results | Defect |
| --- | --- | --- | --- | --- |
| R1_ORD | My Orders phải hiển thị mã đơn, ngày đặt, tổng tiền và trạng thái. | ORD-001 | Passed | - |
| R2_ORD | Hệ thống phải hiển thị đơn hàng mới nhất trước. | ORD-002 | Passed | - |
| R3_ORD | Người dùng có thể xem chi tiết đơn hàng đã chọn. | ORD-003 | Passed | - |
| R4_ORD | Chi tiết đơn hàng phải bao gồm: sản phẩm, số lượng, đơn giá, thông tin giao hàng và thanh toán, lịch sử trạng thái kèm ngày giờ, và tổng tiền. | ORD-004 | Passed | - |
| R5_ORD | Hệ thống tạo đơn hàng ở trạng thái Awaiting payment sau khi checkout bằng Card online. | ORD-005 | Passed | - |
| R6_ORD | Hệ thống chuyển trạng thái đơn hàng từ Awaiting payment sang Paid, packing sau khi thanh toán thẻ thành công. | ORD-006 | Passed | - |
| R7_ORD | Hệ thống tạo đơn hàng ở trạng thái Paid, packing sau khi checkout bằng Cash on delivery. | ORD-007 | Passed | - |
| R8_ORD | Hệ thống chuyển trạng thái đơn hàng từ Paid, packing sang Shipped khi đơn rời kho. | ORD-008 | Passed | - |
| R9_ORD | Hệ thống chuyển trạng thái đơn hàng từ Shipped sang Delivered sau khi giao hàng thành công. | ORD-009 | Passed | - |
| R10_ORD | Người dùng có thể hủy đơn ở trạng thái Awaiting payment hoặc Paid, packing. | ORD-010, ORD-011 | Passed | - |
| R11_ORD | Hệ thống phải hoàn trả tồn kho sau khi đơn hàng bị hủy. | ORD-012 | ORD-012 failed | BUG-037 |
| R12_ORD | Hệ thống không cho phép hủy đơn khi đơn ở trạng thái Shipped hoặc Delivered. | ORD-013, ORD-014 | ORD-013 failed; others passed | BUG-038 |
| R13_ORD | Hệ thống không cho phép người dùng hủy đơn hàng của người khác. | ORD-015 | ORD-015 failed | BUG-039 |
