# CHANGELOG — Water Data Mirror

## 1.8.4 (24) — 2027-01-01

- Sửa lỗi **app kẹt "Đang dừng…" / "Đang đồng bộ…" hàng giờ với ~100% CPU và không lượt nào hoàn tất**: ở bước lưu lịch sử phiên bản (`-older`/`-deleted`), mỗi file được lưu lại đọc + kiểm tra + ghi lại toàn bộ chỉ mục lịch sử (hàng nghìn folder). Lượt có nhiều file thay đổi/bị xoá vì thế chạy gần như không dứt. Giờ chỉ mục được cập nhật một lần cho cả lượt — nhanh hơn hàng nghìn lần với mirror lớn. Folder lịch sử vẫn luôn được bảo vệ (chỉ mục được ghi cả khi lỗi giữa chừng); không đổi dữ liệu nào.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/download/water-data-mirror-v1.8.4/water-data-mirror-1.8.4.zip

## 1.8.3 (23) — 2026-12-07

- Sửa lỗi **báo "Đang dừng…" nhưng app vẫn chạy nặng CPU**: bước app tự quét toàn bộ nguồn để nhận ra file đổi tên/di chuyển (chạy khi mở app, khi bấm Đồng bộ ngay, hoặc khi chưa có chỉ mục) trước đây không nghe lệnh dừng nên phải quét hết mới dừng. Giờ bấm **Dừng lượt đồng bộ** hoặc vào **khung giờ không đồng bộ** là dừng ngay; chỉ mục cũ giữ nguyên, lượt sau quét lại.
- Giảm tải CPU khi đồng bộ lâu: biểu tượng menu bar quay 4 hình/giây thay vì 24 (trước đây làm MenuBarAgent và WindowServer tốn nhiều CPU suốt lượt đồng bộ).
- Nhật ký ghi thời gian của các bước chạy lâu (≥ 5 giây): quét nguồn, chuẩn bị lịch sử, dò file đã xoá, rsync sao chép, lưu lịch sử — để biết lượt đồng bộ chậm ở đâu.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/download/water-data-mirror-v1.8.3/water-data-mirror-1.8.3.zip

## 1.8.2 (22) — 2026-12-05

- Sửa lỗi **khung giờ không đồng bộ vẫn để lọt lượt đồng bộ** (vd khung 17:00–19:30 mà task vẫn "Đang đồng bộ…"):
  - Lượt **tự động** bắt đầu trước giờ khung giờ nay **tự dừng** khi vào khung (kiểm mỗi 30 giây) và được **chạy bù một lượt** khi hết khung. rsync dừng an toàn như khi bấm Dừng; lượt bù chạy tiếp phần còn lại.
  - Lượt **xếp hàng** sau lượt trước và lượt **đang chờ ổ đích** (thử lại 10 phút × 3) cũng bị hoãn khi đang trong khung, chạy bù khi hết khung.
  - Lượt bấm **Đồng bộ ngay** vẫn chạy bình thường trong khung giờ, không bị dừng.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/download/water-data-mirror-v1.8.2/water-data-mirror-1.8.2.zip

## 1.8.1 (21) — 2026-11-29

- Sửa lỗi task dừng mãi với **rsync mã 23 — `unlinkat: Directory not empty`** khi một mục ở nguồn đổi loại **thư mục ↔ file** (vd thư mục thành file cùng tên) trong khi thư mục ở đích còn chứa folder lịch sử `-deleted`/`-older`. App giờ chuyển nguyên mục cũ ở đích vào `<đích>/.water-data-mirror-conflicts/<thời-gian-UTC>/<đường-dẫn>` rồi tự chạy lại lượt: **không xoá gì**, lịch sử bên trong được giữ nguyên, nguồn không bị ghi. Nhật ký ghi rõ mục đã chuyển; thư mục xung đột được bảo vệ khỏi lượt dọn mirror.
- Chữ báo lỗi trong Cài đặt **chọn/copy được**, có nút **Sao chép**; menu bar có **Sao chép lỗi**.
- Mặc định bật tự động cập nhật (tắt được trong Cài đặt): app tự kiểm tra mỗi ngày và **tự tải + cài bản mới** khi thoát app/lần mở sau. Cài đặt có thêm công tắc **Tự cài bản mới**. Người đã cài bản cũ được bật một lần khi lên bản này; tắt rồi thì giữ nguyên lựa chọn.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/download/water-data-mirror-v1.8.1/water-data-mirror-1.8.1.zip

## 1.8.0 (20) — 2026-11-27

- Thêm option mỗi task **Không đồng bộ trong khung giờ** (vd 9:00–17:00, hỗ trợ khung qua nửa đêm như 22:00–06:00). Trong khung giờ đó mọi lượt tự động (realtime, mỗi X giờ, giờ cố định, idle, khởi động app) bị hoãn; hết khung giờ app chạy bù **một lượt** nếu có lượt bị hoãn. Nút **Đồng bộ ngay** vẫn chạy bình thường.
- Nút **Tạm dừng** trong menu thành menu con: **1 giờ, 3 giờ, 5 giờ, Hết hôm nay, Vĩnh viễn (tới khi bấm Tiếp tục)**. Tạm dừng có hạn tự tiếp tục; menu hiện **"Tạm dừng tới HH:mm"**, trạng thái task hiện "Khung giờ không đồng bộ — tới HH:mm" khi đang trong khung.
- `settings.json` cũ đọc được bình thường: khung giờ mặc định tắt, task đang tạm dừng giữ nguyên là tạm dừng vĩnh viễn.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/download/water-data-mirror-v1.8.0/water-data-mirror-1.8.0.zip

## 1.7.0 (19) — 2026-11-14

- Thêm **cập nhật một chạm** (Sparkle 2): mục **Kiểm tra cập nhật…** trong menu bar và nút cùng tên trong cửa sổ Cài đặt.
- Thêm công tắc **Tự kiểm tra cập nhật** (mặc định bật, kiểm tra mỗi ngày). Khi có bản mới, menu hiện **Có bản x.y.z · Cập nhật** thay vì bật cửa sổ đè lên công việc.
- Cập nhật chỉ thay app; không đụng tới task, `settings.json`, nhật ký, nguồn hay đích mirror.
- Version/build lấy từ một nguồn duy nhất là file `VERSION`; bản phát hành được build, ký và đăng tự động bằng GitHub Actions.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/download/water-data-mirror-v1.7.0/water-data-mirror-1.7.0.zip
