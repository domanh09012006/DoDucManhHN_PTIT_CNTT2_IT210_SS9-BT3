1. Xác định công cụ: Sử dụng Cookie
   Tại sao dùng Cookie: Cookie được lưu trữ trực tiếp trên trình duyệt của khách hàng và có thuộc tính Max-Age. Điều này
   cho phép dữ liệu "sống sót" ngay cả khi trình duyệt bị đóng hoặc máy tính khởi động lại.

Tại sao không dùng Session: Session được lưu trữ trên RAM của Server và định danh qua một Session ID tạm thời. Khi trình
duyệt đóng, mối liên kết này bị ngắt (Session chết), do đó không thể đáp ứng yêu cầu "nhớ 30 ngày".

2. Giải pháp chống XSS (Cross-Site Scripting)
   Để ngăn chặn hacker dùng lệnh document.cookie để đánh cắp hoặc sửa đổi cấu hình, chúng ta phải bật cờ HttpOnly.

Cơ chế: Khi một Cookie được đánh dấu là HttpOnly, trình duyệt sẽ cấm mọi mã JavaScript truy cập vào nó. Chỉ có các
Request gửi lên Server mới có quyền mang theo Cookie này. Điều này vô hiệu hóa hoàn toàn các cuộc tấn công đánh cắp
Cookie qua thẻ <script>.