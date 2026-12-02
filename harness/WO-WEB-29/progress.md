# WO-WEB-29 — Progress

- 02/12/2026: Maco gửi ảnh PageSpeed Insights Desktop (Accessibility 89, đỏ 3 audit
  button-name, color-contrast, heading-order) và duyệt mở WO.
- Phân tích: chốt danh sách lỗi bằng mã nguồn + HTML thật + tính tỷ lệ tương phản
  WCAG (API chi tiết PageSpeed hết hạn mức trong ngày). Phát hiện thêm cùng họ lỗi:
  biến --gray-400 không tồn tại trong globals.css; nhảy cấp thẻ ở Footer và nội dung
  7 trang công khai; hộp cuối trang /tai-lieu nhảy cấp khi danh sách trống.
- Sửa trên nhánh dot-2/wo-web-29-accessibility (2 commit: 3bb48bba, 0c95d754),
  PR #92. Cổng build đạt. Kiểm chứng Preview trên DOM đã dựng: /thong-bao, bài viết
  và /tai-lieu (sau sửa bổ sung) đều không nhảy cấp, 0 nút thiếu nhãn.
- Maco duyệt gộp; PR #92 đã gộp vào main (021f6bc7), triển khai Production thành
  công; kiểm chứng trực tiếp trên tramytecaibau.com: 7 trang không nhảy cấp,
  0 nút thiếu nhãn, nhãn menu đã lên, không còn gray-400.
- Còn mở: T6 đo lại điểm PageSpeed sau khi hạn mức API khôi phục.
- Trạng thái: ĐÓNG (trừ T6 là việc theo dõi đo lại, không chặn đóng WO).
