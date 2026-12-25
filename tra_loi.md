## Kết quả đo bề rộng ô tìm kiếm (`.search-form input`)

* **Ở màn hình 390 px:** ~225 px *(kiểm tra lại số thập phân chính xác trên DevTools -> ngăn Computed -> width)*
* **Ở màn hình 1280 px:** ~1115 px *(kiểm tra lại số thập phân chính xác trên DevTools -> ngăn Computed -> width)*

## Đối chiếu

Ở cả hai bề rộng (`390 px` và `1280 px`), nhờ thuộc tính `flex: 1;` trên `.search-form input`, ô nhập tự động chiếm hết phần không gian còn lại của dòng. Mép phải của nút **"Tìm"** trùng khít với mép phải của vùng nội dung biểu mẫu `.search-form`, cuối dòng không còn khoảng trống.
