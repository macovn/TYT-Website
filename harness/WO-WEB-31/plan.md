# WO-WEB-31: Chọn ngày giờ đăng khi sửa bài viết đã đăng

## Nguồn gốc
- Maco gửi ảnh trang "Chỉnh sửa bài viết" ngày 29/12/2026: thêm mới chọn ngày được
  (WO-WEB-30), sửa bài đã đăng thì chưa.
- Trang sửa bài: src/app/admin/posts/edit/[id]/page.tsx, hiện chỉ sửa tiêu đề,
  nội dung, trạng thái; ngày đăng created_at không hiện và không sửa được.

## Phạm vi
- Chỉ sửa src/app/admin/posts/edit/[id]/page.tsx: thêm ô Ngày giờ đăng
  (datetime-local) cuối form, giá trị ban đầu là ngày giờ đăng hiện tại của bài.
- Khi lưu, ghi created_at theo giá trị trong ô; ô trống thì không gửi created_at,
  giữ nguyên ngày đăng cũ.
- Không đổi bố cục, trường hiện có, đường dẫn sau khi lưu.

## Kiểm chứng
- npx tsc --noEmit và build sạch.
- Theo chốt của Maco ở WO-WEB-30, bỏ qua kiểm chứng Preview, gộp rồi kiểm chứng
  live trên tramytecaibau.com: mở trang sửa một bài, ô hiện đúng ngày giờ đăng
  hiện tại của bài, đổi thử giá trị được, thoát không lưu, không sửa dữ liệu thật.
