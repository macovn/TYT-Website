# WO-WEB-30: Tiến độ

- 29/12/2026: Maco lệnh mở tính năng. Đã đối chiếu form thêm bài và cột created_at,
  bản local của src/app/admin/page.tsx khớp nguyên văn main (blob 36a7040c).
- Kiểm chứng Preview lần 1 phát hiện form thêm bài thực tế nằm trong Dashboard
  (/admin/dashboard, hộp thoại "Thêm bài viết mới", src/app/admin/dashboard/page.tsx),
  form tại /admin là form cũ không còn là đường đăng chính. Đã bổ sung ô Ngày giờ
  đăng vào cả hộp thoại Dashboard, mặc định đặt lại thời điểm hiện tại mỗi lần mở
  hộp thoại. Phạm vi WO mở rộng thêm đúng một tệp này, vẫn chỉ tính năng chọn ngày
  giờ đăng bài mới.
