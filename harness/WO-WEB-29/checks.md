# WO-WEB-29 — Checks

| # | Kiểm tra | Kết quả |
|---|----------|---------|
| T1 | npx tsc --noEmit đạt | ĐẠT (chạy lại sau mỗi đợt sửa) |
| T2 | Build sạch (rm -rf .next && npm run build) đạt | ĐẠT |
| T3 | HTML trang chủ: 2 nút Header có aria-label; không còn h3 trong Header | ĐẠT (kiểm tra trên bản dựng cục bộ) |
| T4 | Dãy thẻ tiêu đề không nhảy cấp: trang chủ, /tin-tuc, /gioi-thieu, /lien-he, /suc-khoe, /dich-vu, /thu-vien | ĐẠT trên HTML máy chủ trả về |
| T4b | /tai-lieu và /thong-bao: HTML máy chủ còn thấy nhảy cấp do danh sách tải phía trình duyệt (h2 của mục tải sau); phải kiểm chứng trên DOM đã dựng tại bản Preview | Chờ Preview |
| T4c | Trang bài viết: dãy thẻ trên DOM đã dựng (nội dung tải phía trình duyệt) | Chờ Preview |
| T5 | Không còn text-gray-400 và var(--gray-400) trong các thành phần công khai đã liệt kê | ĐẠT (grep sạch) |
| T6 | Production: PageSpeed Accessibility tăng, 3 audit hết đỏ | Sau triển khai |
