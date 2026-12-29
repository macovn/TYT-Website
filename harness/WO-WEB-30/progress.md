# WO-WEB-30: Tiến độ

- 29/12/2026: Maco lệnh mở tính năng. Đã đối chiếu form thêm bài và cột created_at,
  bản local của src/app/admin/page.tsx khớp nguyên văn main (blob 36a7040c).
- Kiểm chứng Preview lần 1 phát hiện form thêm bài thực tế nằm trong Dashboard
  (/admin/dashboard, hộp thoại "Thêm bài viết mới", src/app/admin/dashboard/page.tsx),
  form tại /admin là form cũ không còn là đường đăng chính. Đã bổ sung ô Ngày giờ
  đăng vào cả hộp thoại Dashboard, mặc định đặt lại thời điểm hiện tại mỗi lần mở
  hộp thoại. Phạm vi WO mở rộng thêm đúng một tệp này, vẫn chỉ tính năng chọn ngày
  giờ đăng bài mới.
- Maco chốt bỏ qua kiểm chứng Preview vòng 2 (mỗi bản Preview một địa chỉ tạm,
  đăng nhập đã lưu chỉ áp cho tramytecaibau.com), gộp luôn và kiểm chứng trên
  website chính. PR 94 đã gộp, merge commit 3668e79a, triển khai Production
  8926037720 thành công ngày 29/12/2026.
- Kiểm chứng live trên tramytecaibau.com đạt toàn bộ: ô Ngày giờ đăng hiện cuối
  hộp thoại "Thêm bài viết mới", mặc định 29/12/2026 15:42 đúng thời điểm kiểm tra,
  đổi thử sang 01/01/2026 08:00 nhận giá trị, đóng bằng Hủy bỏ, không tạo bài thử.
  WO-WEB-30 đóng ngày 29/12/2026.
