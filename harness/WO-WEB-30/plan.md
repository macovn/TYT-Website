# WO-WEB-30: Chọn ngày giờ đăng khi thêm bài viết mới

## Nguồn gốc
- Maco lệnh ngày 29/12/2026: "Anh muốn cho phép chọn ngày tháng đăng bài khi lên bài mới".
- Hiện trạng: form "Thêm bài viết" tại /admin (src/app/admin/page.tsx) chỉ có tiêu đề,
  nội dung, nút đăng. Ngày đăng lấy mặc định thời điểm tạo bản ghi (cột created_at
  của bảng posts), và created_at cũng là ngày hiển thị, tiêu chí sắp xếp ở trang
  tin tức, trang chủ và trang chi tiết bài.

## Phạm vi
- Chỉ sửa src/app/admin/page.tsx, đúng điểm Maco chỉ: thêm ô chọn ngày giờ đăng
  (datetime-local) vào form thêm bài mới, mặc định thời điểm hiện tại.
- Khi đăng, ghi created_at theo ngày giờ đã chọn (chuyển sang ISO, giữ đúng múi giờ
  máy người đăng). Để trống ô thì không gửi created_at, giữ mặc định của cơ sở dữ liệu.
- Không sửa trang sửa bài, không đổi bố cục, màu, thứ tự trường hiện có.
- Không phải hẹn giờ đăng: bài chọn ngày tương lai vẫn hiển thị ngay với ngày đó.
  Hẹn giờ ẩn bài đến thời điểm chọn là việc riêng, chỉ làm khi Maco lệnh.

## Kiểm chứng
- npx tsc --noEmit và build sạch.
- Preview: mở /admin, xác nhận ô ngày giờ đăng hiện đúng mặc định, đổi được giá trị.
- Không tạo bài thử trên dữ liệu thật khi chưa có xác nhận riêng của Maco; việc ghi
  created_at kiểm chứng bằng mã và bằng lần đăng thật đầu tiên của Maco sau khi gộp,
  hoặc bài thử có xóa ngay nếu Maco duyệt.
