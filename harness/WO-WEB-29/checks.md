# WO-WEB-29 — Checks

| # | Kiểm tra | Kết quả |
|---|----------|---------|
| T1 | npx tsc --noEmit đạt | ĐẠT |
| T2 | Build sạch (rm -rf .next && npm run build) đạt | ĐẠT (chạy lại sau từng đợt sửa) |
| T3 | HTML trang chủ: 2 nút Header có aria-label; không còn h3 trong Header | ĐẠT (cục bộ, Preview và Production) |
| T4 | Dãy thẻ tiêu đề không nhảy cấp: trang chủ, /tin-tuc, /gioi-thieu, /lien-he, /suc-khoe, /dich-vu, /thu-vien | ĐẠT (cục bộ và Production) |
| T4b | /tai-lieu và /thong-bao trên DOM đã dựng tại Preview | ĐẠT (đo 02/12/2026; /tai-lieu phải sửa thêm hộp cuối trang h3→h2 cho trạng thái danh sách trống rồi đo lại đạt) |
| T4c | Trang bài viết trên DOM đã dựng tại Preview | ĐẠT (H1,H1,H2,H3×5,H2×5, 0 nút thiếu nhãn) |
| T5 | Không còn text-gray-400 và var(--gray-400) trong các thành phần công khai đã liệt kê | ĐẠT (grep sạch; Production 0 remnant) |
| T6 | Production: PageSpeed Accessibility tăng, 3 audit hết đỏ | CHƯA ĐO ĐƯỢC: API PageSpeed hết hạn mức truy vấn trong ngày 02/12/2026; chờ đo lại khi hạn mức khôi phục hoặc Maco chạy trực tiếp trên pagespeed.web.dev |
