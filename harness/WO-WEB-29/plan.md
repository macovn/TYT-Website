# WO-WEB-29: Sửa 3 lỗi Accessibility theo PageSpeed Insights

## Nguồn gốc
- Maco gửi ảnh PageSpeed Insights (Desktop) ngày 02/12/2026: Accessibility 89, ba audit đỏ:
  button-name, color-contrast, heading-order. Maco duyệt mở WO ngày 02/12/2026.
- Đối chiếu mã nguồn + HTML thật của trang chủ ngày 02/12/2026 (API chi tiết của
  PageSpeed hết hạn mức trong ngày, danh sách phần tử lỗi chốt bằng phân tích mã
  và tính tỷ lệ tương phản theo công thức WCAG).

## Phạm vi sửa (chỉ các thành phần công khai, không đổi bố cục/màu chủ đạo)

### 1. Nút không có tên truy cập (button-name)
- Header.tsx: nút mở menu di động và nút đóng menu (chỉ có biểu tượng) → thêm
  aria-label "Mở menu" / "Đóng menu".
- ShareButtons.tsx: 3 nút chia sẻ (Facebook, X, sao chép liên kết) mới có title,
  chưa có aria-label → bổ sung aria-label tương ứng.
- tin-tuc/page.tsx: nút phân trang trước/sau đã có sẵn aria-label (kiểm chứng
  trong mã), không phải sửa.

### 2. Thứ tự thẻ tiêu đề (heading-order)
- Header.tsx: tiêu đề ngăn menu di động đang là h3 ngay sau h1 của thương hiệu
  (nhảy cấp) → đổi thành thẻ p giữ nguyên class (nhãn giao diện, không phải
  tiêu đề tài liệu).
- tin-tuc/page.tsx: h1 trang → tiêu đề bài nổi bật h3 và 3 tiêu đề sidebar h3
  (nhảy cấp) → các thẻ h3 này thành h2; thẻ tiêu đề từng bài trong lưới giữ h3
  vì đã có h2 đứng trước trong thứ tự tài liệu.
- PostDetailClient.tsx: "Bài viết liên quan" h3 → h2, tiêu đề bài liên quan
  h4 → h3, "Bạn cần hỗ trợ?" h3 → h2.
- Trang chủ: đã kiểm chứng toàn bộ dãy thẻ, ngoài điểm Header ở trên là đúng thứ tự.
- Footer.tsx: tên Trạm ở chân trang đang là h3 (nhãn thương hiệu, không phải
  tiêu đề tài liệu) → đổi thành thẻ p giữ nguyên class, tránh nhảy cấp ở các
  trang nội dung mỏng.
- Footer.tsx: 4 tiêu đề cột chân trang đang là h4, sẽ nhảy cấp ở trang mà nội
  dung kết thúc ở h2 → đổi thành h2 (từ bất kỳ cấp nội dung nào về h2 đều
  không nhảy cấp).
- Cùng lỗi nhảy cấp h1 → h3/h4 trong nội dung các trang công khai, sửa cơ học
  theo đúng thứ tự tài liệu từng trang: gioi-thieu (h3→h2, h4→h3), lien-he
  (h4→h2, h3→h2), suc-khoe (tiêu đề nhóm h3→h2, tiêu đề bài giữ h3), dich-vu
  (tên dịch vụ h3→h2), tai-lieu (tên tài liệu h3→h2, hộp cuối trang h4→h3),
  thong-bao (dòng trạng thái trống h3→h2), thu-vien (tên mục h3→h2). Riêng hộp cuối trang tai-lieu để h2 (không phải h3) vì khi danh sách tài liệu trống, hộp này là tiêu đề nội dung đầu tiên sau h1.

### 3. Tương phản màu (color-contrast, chuẩn AA: chữ thường ≥ 4.5)
- Màu của hệ thiết kế Trạm đều đạt (đã tính: --gray-500 #5A6E65 trên trắng 5.45;
  trắng trên --primary 6.44; 4 thẻ qa đạt 4.63–5.75; chân trang white/80 đạt 6.98).
- Điểm hỏng duy nhất: chữ nhỏ dùng Tailwind text-gray-400 (#9CA3AF, chỉ 2.54)
  tại ShareButtons ("Chia sẻ:"), NewsSection (nút "Thu gọn"), SupportChat (dòng
  ghi chú cuối khung chat), PostDetailClient (ngày bài liên quan), page.tsx
  (dòng "Đang cập nhật...") → đổi sang text-[var(--gray-500)].
- Các chỗ dùng text-[var(--gray-400)]: biến --gray-400 KHÔNG tồn tại trong
  globals.css (khai báo nhảy từ --gray-300 sang --gray-500) nên màu hiện rơi về
  màu chữ kế thừa gần đen; đổi các chỗ này (tin-tuc/page.tsx, NewsSection.tsx)
  sang var(--gray-500) để đúng ý đồ chữ phụ và đạt chuẩn.
- Footer.tsx: dòng chữ 12px opacity-60 lồng trong text-white/80 (tương phản
  hiệu dụng khoảng 3.4) → bỏ opacity-60, giữ text-white/80 (6.98).

## Ngoài phạm vi
- Khu vực /admin (PageSpeed không đo, không thuộc lỗi Maco gửi).
- Không đổi màu chủ đạo, không đổi bố cục, không đổi nội dung chữ hiển thị.
- Hai PR cũ của Vercel bot (#1, #2) không liên quan.

## Kiểm chứng
- Cổng build: npx tsc --noEmit và build sạch (rm -rf .next && npm run build).
- Kiểm tra cục bộ trên dữ liệu thật: dãy thẻ tiêu đề của trang chủ, /tin-tuc và
  một bài viết không còn nhảy cấp; các nút nêu trên có aria-label trong HTML.
- Sau khi lên Production: chạy lại PageSpeed Insights (Maco hoặc Marley khi hạn
  mức API khôi phục) để xác nhận điểm Accessibility tăng và 3 audit hết đỏ;
  nếu còn phần tử lỗi ngoài danh sách phân tích, báo Maco và xử lý bổ sung.
