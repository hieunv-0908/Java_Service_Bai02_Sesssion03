Các thành phần trong request
POST: Là phương thức HTTP tượng trưng cho thao tác tạo dữ liệu mới
/api/sanpham: đường dẫn URL
HTTP/1.1: phiên bản HTTP sử dụng
Host: example.com: Tên miền của máy chủ
Content-Type: application/json: application là kiểu dữ liệu, json là cấu trúc dữ liệucụ thể
Content-Length: độ dài của dữ liệu
Authorization: Bearer abc..: token dùng để xác thực người quyền người dùng
{
Dữ liệu
}
Các thành phần response
201: mã thông báo thành công tạo dữ liệu
Date: thời gian thực hiện thao tác dữ liệu thành công
Location: đường dẫn kèm theo để có thể chuyển trang nếu cần
{
Dữ liệu đã được thêm để đối chiếu lại
}

Nếu client tìm kiếm 1 sản phẩm id không tồn tại thì HTTP status được trả về là 404 not found nghĩa là không tìm thấy dữ liệu, hoặc đường dẫn sai
Khi server gặp lỗi không xác định sẽ gửi lỗi 500 lỗi không xác định
