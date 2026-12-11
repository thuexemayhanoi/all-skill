# CHECKPOINT — CP00 / 2026-12-11

## Hoàn thành
- Khởi tạo 20 nhóm nghiên cứu và hướng dẫn bàn giao.
- Đưa 19 URL GitHub public vào Master Matrix; xác nhận metadata repo public và chưa archived qua GitHub API ngày 2026-12-11.
- Chỉ lưu tham chiếu và metadata công khai. Không sao chép source, weights, tài sản riêng, hoặc nội dung kho private.
- Audit license đầy đủ: 0. Cài đặt: 0. Kiểm thử runtime: 0. Chưa xác minh commit SHA nguồn và yêu cầu phần cứng.

## Tiếp theo
- Bắt đầu từ 01-director, 02-screenwriter, 03-storyboard và các nhóm còn thiếu ứng viên 13-lip-sync, 19-youtube-seo.
- Tìm thêm nguồn theo từng nhóm; ưu tiên chất lượng và tính độc lập, không chạy theo số lượng.
- Pin SHA và kiểm license trước khi phân phối/cài. Cập nhật Matrix và checkpoint sau mỗi lô.

## CP01 — Lô 1/3 (nhóm 01–07)
- Lưu 41 tệp upstream chọn lọc từ 4 repo public có LICENSE MIT/Apache-2.0; giữ LICENSE, notices/credits, SHA và phạm vi tại từng UPSTREAM.md.
- Bảy nhóm đầu có tài liệu/mã nguồn nghiên cứu hoặc liên kết tới bản lưu chung. Không nhân bản cùng nguồn nhiều thư mục.
- Không sao chép weights, ảnh demo, dữ liệu private; chưa cài đặt, audit bảo mật đầy đủ hay kiểm thử runtime.
- Bổ sung 2 nguồn xác minh metadata; Matrix có 21 repo. Các engine lớn vẫn tham chiếu URL.
- Tiếp theo CP02: nhóm 08–14 (voice, music, SFX, lip-sync, subtitles). CP03: nhóm 15–20 (editing, styles, QA, optimization, YouTube SEO, agents).

## CP02 — Lô 2/3 (nhóm 08–14)
- Lưu thêm 54 tệp chọn lọc từ 7 nguồn public (6 nguồn mới được lưu và mở rộng 1 nguồn CP01). Có LICENSE MIT/Apache-2.0 và thông báo liên quan; SHA nguồn và phạm vi lưu tại UPSTREAM.md. So sánh Git blob SHA: 54/54 khớp; đã giữ mode thực thi của script upstream.
- Tổng CP01+CP02: 95 tệp upstream, 10 repo có bản lưu chọn lọc, 14 nhóm có tài liệu/mã nghiên cứu, Matrix 24 nguồn tham chiếu. Không tải weights, voice samples, model hoặc tài sản riêng; không chạy code/installer, chưa kiểm thử runtime.
- Rhubarb có license upstream MIT, LICENSE.md chứa các thông báo phụ thuộc; không lưu thư viện bên thứ ba. MeloTTS, Rhubarb và faster-whisper được bổ sung Matrix (faster-whisper chỉ tham chiếu).
- Tiếp theo CP03: nhóm 15–20 (hậu kỳ, phong cách phim, QA, tối ưu render, SEO YouTube, tác nhân AI). Chỉ sao chép nguồn được cấp phép; phân biệt bản chọn lọc với bộ cài hoàn chỉnh.
