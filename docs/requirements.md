# Mô tả yêu cầu dự án - Đặc Sản Tây Nguyên

## 1. Mục tiêu dự án
Xây dựng một website giới thiệu các đặc sản tiêu biểu của vùng Tây Nguyên,
giúp người dùng tìm hiểu và tham khảo thông tin sản phẩm.

## 2. Các chức năng dự kiến

### 2.1. Trang chủ (index.html)
- Hiển thị tiêu đề và phần giới thiệu tổng quan về Tây Nguyên.
- Hiển thị danh sách sản phẩm mẫu dưới dạng thẻ (card).

### 2.2. Danh sách sản phẩm
- Đọc dữ liệu sản phẩm từ file `data/products.json`.
- Hiển thị tên, mô tả, giá và hình ảnh của từng sản phẩm.
- (Dự kiến mở rộng) Cho phép lọc/sắp xếp sản phẩm theo giá hoặc loại.

### 2.3. Trang chi tiết sản phẩm (dự kiến)
- Hiển thị thông tin chi tiết của một sản phẩm khi người dùng nhấp vào.

### 2.4. Tìm kiếm sản phẩm (dự kiến)
- Cho phép người dùng tìm kiếm sản phẩm theo tên.

### 2.5. Giỏ hàng đơn giản (dự kiến, mở rộng)
- Cho phép thêm sản phẩm vào giỏ hàng tạm thời (lưu trong bộ nhớ trình duyệt).

## 3. Yêu cầu kỹ thuật
- HTML5, CSS3, JavaScript thuần (Vanilla JS).
- Dữ liệu sản phẩm lưu dưới dạng JSON tĩnh (`data/products.json`).
- Giao diện responsive, hiển thị tốt trên cả desktop và mobile.

## 4. Cấu trúc thư mục
```
dac-san-tay-nguyen/
├── assets/images/     - Hình ảnh sản phẩm
├── css/style.css      - Định dạng giao diện
├── js/main.js         - Xử lý logic JavaScript
├── data/products.json - Dữ liệu sản phẩm
├── docs/requirements.md - Tài liệu mô tả yêu cầu
├── index.html         - Trang chủ
├── README.md          - Hướng dẫn sử dụng dự án
├── .gitignore
└── package.json
```
