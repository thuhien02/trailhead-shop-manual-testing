# Kiểm Thử Website Trailhead Shop



## 1. Tổng quan dự án
Dự án được thực hiện nhằm kiểm thử thủ công (Manual Testing) website **Trailhead Shop** – một cửa hàng trực tuyến chuyên cung cấp các thiết bị phục vụ hoạt động thám hiểm và dã ngoại (Expedition Gear).

Website cung cấp các chức năng mua sắm trực tuyến, cho phép người dùng đăng ký tài khoản, đăng nhập, tìm kiếm và xem thông tin sản phẩm, quản lý danh sách yêu thích, giỏ hàng, áp dụng mã giảm giá và đặt hàng.

**Thông tin website:**
- **Website:** [Trailhead Shop](https://www.realbugz.com/en/store/)
- **Requirements:** [Requirements for Store](https://www.realbugz.com/en/requirements-for-store)

Dự án tập trung kiểm thử các chức năng của website dựa trên tài liệu yêu cầu, nhằm đánh giá mức độ đáp ứng yêu cầu nghiệp vụ và phát hiện các lỗi trong quá trình kiểm thử.



## 2. Phạm vi kiểm thử
### Trong phạm vi

Dự án tập trung kiểm thử các chức năng chính của website:

| Module           | Phạm vi                               |
| ---------------- | ------------------------------------- |
| Registration     | Đăng ký tài khoản.                    |
| Login            | Đăng nhập tài khoản.               |
| Profile          | Quản lý thông tin hồ sơ người dùng.   |
| Product Listing  | Hiển thị danh sách sản phẩm.          |
| Search & Filter  | Tìm kiếm và lọc sản phẩm.             |
| Product Details  | Xem thông tin chi tiết sản phẩm.      |
| Wishlist         | Quản lý danh sách sản phẩm yêu thích. |
| Cart             | Quản lý giỏ hàng.                     |
| Promo Code       | Áp dụng mã giảm giá.      |
| Checkout         | Thực hiện đặt hàng.         |
| Payment          | Thanh toán đơn hàng.            |
| Order Management | Quản lý và theo dõi đơn hàng.         |

### Ngoài phạm vi

- Kiểm thử hiệu năng (Performance Testing).
- Kiểm thử tự động (Automation Testing).
- Kiểm thử cơ sở dữ liệu (Database Testing).
- Kiểm thử trên ứng dụng di động (Mobile Testing).

## 3. Môi trường và công cụ kiểm thử

###  Môi trường kiểm thử

- Hệ điều hành: Windows 11 
- Trình duyệt: Google Chrome (v156)

### Công cụ kiểm thử

- TestRail / Microsoft Excel: Quản lý test case
- Jira: Quản lý và theo dõi lỗi 

## 4. Kỹ thuật kiểm thử 

- Phân vùng tương đương (Equivalence Partitioning)
- Phân tích giá trị biên (Boundary Value Analysis)
- Bảng quyết định (Decision Table Testing)
- Kiểm thử chuyển đổi trạng thái (State Transition Testing)
- Đoán lỗi (Error Guessing)

## 5. Cấu trúc thư mục

```text
trailhead-shop-manual-testing/
├── bug-report/                      # Báo cáo chi tiết lỗi
├── requirements-traceability-matrix/
│   └── RTM.md                       # Ma trận truy vết yêu cầu
├── screenshots/                     # Ảnh chụp bằng chứng lỗi
├── test-cases/
│   └── TestCases.xlsx               # Kịch bản kiểm thử
├── test-plan/
│   └── Test_Plan.docx               # Kế hoạch kiểm thử
├── test-summary-report/
│   └── test_summary_report.md       # Báo cáo tổng kết kiểm thử
└── README.md                        # Tổng quan dự án
```

## 6. Kết quả kiểm thử

###  Thống kê tổng quan

| Trạng thái | Số lượng | Tỷ lệ (%) |
|:---|:---:|:---:|
| **Passed** | 280 | 87.77% |
| **Failed** | 39 | 12.23% |
| **Tổng cộng** | **319** | **100%** |

###  Kết quả thực thi theo module

| Module | Tổng TC | Passed | Failed | Tỷ lệ đạt |
|:---|---:|---:|---:|:---:|
| Cart | 27 | 27 | 0 | 🟢 **100.00%** |
| Payment | 24 | 23 | 1 | 🟢 **95.83%** |
| Profile | 27 | 25 | 2 | 🟢 **92.59%** |
| Registration | 34 | 31 | 3 | 🟢 **91.18%** |
| Product Details | 35 | 31 | 4 | 🟡 **88.57%** |
| Checkout | 63 | 55 | 8 | 🟡 **87.30%** |
| Login | 13 | 11 | 2 | 🟡 **84.62%** |
| Search & Filter | 30 | 25 | 5 | 🟡 **83.33%** |
| Wishlist | 11 | 9 | 2 | 🟡 **81.82%** |
| Product Listing | 25 | 20 | 5 | 🟡 **80.00%** |
| Order Management | 15 | 12 | 3 | 🟡 **80.00%** |
| Promo Code | 15 | 11 | 4 | 🟠 **73.33%** |
| **Tổng cộng** | **319** | **280** | **39** | 🟡 **87.77%** |


### Phân loại lỗi theo mức độ nghiêm trọng

| Mức độ | Số lượng | Tỷ lệ (%) |
|:---|:---:|:---:|
| 🔴 **Critical** | 1 | 2.56% |
| 🟠 **High** | 14 | 35.90% |
| 🟡 **Medium** | 18 | 46.15% |
| 🟢 **Low** | 6 | 15.38% |
| **Tổng cộng** | **39** | **100%** |


## 7. Thông tin dự án

- **Tên dự án:** Trailhead Shop Manual Testing 
- **Người thực hiện:** Nguyễn Thu Hiền
- **Loại dự án:** Personal Project
- **Hình thức kiểm thử:** Manual Testing
