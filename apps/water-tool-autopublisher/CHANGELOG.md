# CHANGELOG — Water Tool Autopublisher

## 2.11.2 — Build 49 — 2026-12-30

- **Tự đổi model Codex khi tài khoản ChatGPT không còn được dùng model đã chọn** (ví dụ GPT-5.6 Terra), thay vì lỗi mãi. Danh sách model trong Cài đặt đọc trực tiếp từ Codex.
- **Thử lại không còn tạo hàng loạt bài trùng**: bài đã đủ nội dung và ảnh thì chỉ gửi lại; bài lỗi khác thì chuyển sang nước và mẫu khác, thời gian chờ giãn dần đến 3 giờ.
- **Tránh đăng trùng**: mọi lỗi sau khi đã bấm gửi chuyển thành “Cần kiểm tra Meta”, app không tự gửi lại.
- Báo lỗi Codex ngắn gọn, và trang Lịch đăng hiện nội dung lỗi ngay dưới bài thất bại.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/download/water-tool-autopublisher-v2.11.2/water-tool-autopublisher-2.11.2.zip

## 2.11.1 — Build 48 — 2026-12-26

- **Hết lượt Codex/ChatGPT thì chờ đúng giờ mở lại rồi tự chạy tiếp**, không còn thử lại nhiều lần rồi lỗi. App đọc giờ mở lại trực tiếp từ Codex; hạn mức tuần thì hiện cả ngày.
- **Kiểm tra hạn mức trước khi tạo bài/ảnh** (không tốn lượt), nên biết ngay thay vì chờ vài phút mới báo lỗi. Tắt mở lại app vẫn nhớ giờ chờ.
- **Bài đã viết xong mà thiếu ảnh** được làm nốt ảnh khi có lượt lại, không viết lại nội dung.
- Báo lỗi tạo ảnh kèm câu trả lời thật của Codex.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/download/water-tool-autopublisher-v2.11.1/water-tool-autopublisher-2.11.1.zip

## 2.11.0 — Build 47 — 2026-12-26

- **6 mẫu bài luân phiên** thay cho một kiểu: Kể chuyện, Mẹo du lịch, Quảng cáo SIM, Đố vui, Hỏi đáp eSIM, So sánh lựa chọn. Mỗi mẫu có lời văn, ảnh, lời mời và hashtag riêng; bật/tắt trong Cài đặt, sửa lời trong Prompts.
- **10 bài/ngày trong khung 8:00–22:00** thay cho mỗi giờ một bài. Đổi số bài và khung giờ trong Cài đặt. Ngày đã có đủ lịch cũ sẽ không bị thêm bài.
- **Giá và link sản phẩm thật** từ muaesim.com cho mẫu Quảng cáo và So sánh; AI không tự viết giá.
- **Trang Thống kê**: lượt xem, tiếp cận, cảm xúc, bình luận, chia sẻ, so sánh hiệu quả từng mẫu.
- **Báo bình luận mới** bằng thông báo trên Mac và mail, kèm nội dung bình luận và link mở bài. Cần nhập Gmail gửi, Mật khẩu ứng dụng và mail nhận trong Cài đặt.
- **Nhãn nội dung AI** của Meta cho bài dùng ảnh AI (tắt được trong Cài đặt).
- **Tự cài bản mới** bật sẵn, tắt được trong Cài đặt.
- Sau khi cập nhật, hãy chạy **Kiểm tra tự động · không đăng** một lần.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/download/water-tool-autopublisher-v2.11.0/water-tool-autopublisher-2.11.0.zip

## 2.10.1 — Build 46 — 2026-11-15

- **Không còn đụng vào clipboard**: khi điền caption vào Meta, app không ghi caption vào clipboard của macOS nữa, nên bạn không bị dán nhầm caption và trình quản lý clipboard không lưu caption.
- Caption được điền thẳng vào ô soạn bài. Nếu Meta không nhận, app dừng bài đó và báo lỗi thay vì gửi bài thiếu nội dung.
- Sau khi cập nhật, hãy chạy **Kiểm tra tự động · không đăng** một lần để chắc Meta nhận cách điền mới.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/download/water-tool-autopublisher-v2.10.1/water-tool-autopublisher-2.10.1.zip

## 2.10.0 — Build 45 — 2026-11-14

- **Cập nhật một chạm**: nút **Kiểm tra cập nhật** ở thanh bên, Cài đặt (mục *Phiên bản & cập nhật*) và menu bar; tự kiểm tra mỗi ngày (có thể tắt).
- Khi có bản mới, thanh bên hiện **Có bản x.y.z · Cập nhật**; nếu app đang tạo/gửi lịch Facebook, việc khởi động lại để cài được hoãn tới khi xong.
- Cập nhật chỉ thay app; dữ liệu, bài đã lên lịch và phiên đăng nhập Facebook được giữ nguyên.
- Bản build universal (Apple Silicon + Intel), phát hành tự động qua GitHub Actions.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/download/water-tool-autopublisher-v2.10.0/water-tool-autopublisher-2.10.0.zip
