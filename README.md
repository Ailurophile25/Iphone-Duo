# iPhone Duo — chiến lược và chính sách giá

Bài thuyết trình web gồm 27 slide tiếng Việt cho môn Nguyên lý Marketing. Mục lục nằm sau trang mở đầu; phần bài học tổng hợp nằm sau bốn câu hỏi, trước trang cảm ơn. Nhấp một mục trong mục lục để chuyển đến phần đó.

[Yêu cầu bài tập](docs/requirement.md) và [bản tham chiếu](docs/reference-plan.pdf): tài liệu gốc.

## Chạy dự án

Dùng Node.js 20.19+ hoặc 22.12+.

```sh
npm install
npm run dev
```

`npm run build` tạo bản sản phẩm trong `dist/`; `npm run preview` mở bản build.

## Sửa nội dung

Toàn bộ chữ của các slide nằm trong `src/data.ts`, ở danh sách `slides` (mỗi slide là một khối `{ ... }`):

- `part`: tên phần lớn, hiện ở góc phải thanh trên (ví dụ `1. Phân tích quyết định định giá`).
- `chapter`: số đề mục nhỏ phía trên tiêu đề (ví dụ `1.1 · Giới thiệu sản phẩm`).
- `title`, `intro`, `note`: tiêu đề và các đoạn chữ phụ.
- `points`, `stats`, `columns`, `rows`, `phases`: nội dung chính, tùy kiểu slide.
- `sources`: nguồn ở chân slide; danh sách nguồn đầy đủ ở đầu file (`sources`).

Không đổi `id` của slide có sẵn: hiệu ứng điện thoại 3D gắn theo `id` trong `src/choreography.ts`. Slide mới không có điện thoại 3D trừ khi thêm cảnh tương ứng vào `choreography.ts`. Sửa xong, chạy `npm run dev` để xem, hoặc đẩy lên GitHub để Vercel tự cập nhật.

## Trình chiếu

Dùng phím mũi tên, Page Up/Down, Space hoặc các nút điều hướng. Với câu hỏi, lần tiến đầu hiện đáp án, lần tiếp theo chuyển slide. Nút toàn màn hình đổi giữa mở và thoát. In từ trình duyệt để lưu bản PDF đủ 27 slide, có đáp án và nguồn.

Ở slide “Câu hỏi”, nhấp vào số `15` trong phần giới thiệu để đổi thời gian mỗi câu (1–999 giây), nhấn Enter hoặc nhấp ra ngoài để lưu. Mỗi câu bắt đầu đếm ngược sau khi nội dung hiện ra; hết giờ vẫn chờ người dẫn công bố đáp án. Mặc định được đặt tại `DEFAULT_QUIZ_SECONDS` trong `src/QuizTiming.tsx`.

Màn hình chuẩn bị đợi model, texture và shader sẵn sàng trước khi mở bài. Các model dùng chung một canvas xuyên suốt; chuyển động giảm khi người dùng bật chế độ giảm chuyển động. Nội dung HTML vẫn dùng được nếu WebGL hoặc model gặp lỗi.

So sánh bản 512 GB gồm iPhone Duo, Galaxy Z Fold8, Huawei Mate X7 và OPPO Find N6. Mate X7 dùng giá niêm yết 54,990 triệu đồng theo công bố mở bán của CellphoneS; chênh lệch và tỷ lệ được tính từ cùng dữ liệu giá.
