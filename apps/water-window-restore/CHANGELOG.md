# CHANGELOG — WATER WINDOW RESTORE

## 0.1.8 (build 9) — 2026-12-26

- Sửa lỗi Claude (và app tương tự) không được chuyển Desktop: app có cửa sổ ẩn "gán cho mọi Desktop" to hơn cửa sổ
  thật, nên cửa sổ thật bị xếp thành "cửa sổ 3" và bị coi là cửa sổ phụ (để nguyên). Nay bỏ qua các cửa sổ gán cho
  mọi Desktop khi chọn cửa sổ chính; chạy ngầm cũng nhận ra đúng cửa sổ đang lệch.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/download/water-window-restore-v0.1.8/water-window-restore-0.1.8.zip

## 0.1.7 (build 8) — 2026-12-25

- Thêm cách đổi Desktop KHÔNG dùng chuột/phím (mẹo "compat workspace" như yabai trên macOS 15+), thử trước khi kéo
  chuột. Chạy được thì chuột không động đậy; macOS chặn thì quay về cách kéo như cũ. Kết quả ghi rõ "(đổi Desktop
  không dùng chuột)" hoặc "(đổi Desktop bằng kéo chuột)". Chạy ngầm và cửa sổ phụ cũng dùng được cách này.
- Thanh tiêu đề bị cửa sổ nổi của app khác che (vd. Helium luôn nằm trên cùng): dời tạm cửa sổ xuống cho thanh tiêu
  đề lộ ra rồi mới nắm; xong đặt lại đúng kích thước. Không đụng tới app đang che.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/download/water-window-restore-v0.1.7/water-window-restore-0.1.7.zip

## 0.1.6 (build 7) — 2026-12-14

- Sửa lỗi "Không tìm được chỗ an toàn trên thanh tiêu đề" ở Claude, ChatGPT: sau khi đưa sang màn hình đích, cửa sổ
  có thể nằm dưới cửa sổ app khác nên mọi điểm nắm đều rơi vào app khác. Nay luôn đưa cửa sổ lên trên cùng trước khi
  nắm, dò nhiều điểm hơn (chỉ dò, không bấm — vẫn bấm tối đa 3 lần), chưa thấy thì đưa lên lại và dò thêm lần nữa.
  Thông báo lỗi ghi lý do các điểm bị loại (vd. "bị Final Cut Pro che: 20", "Button: 4") để dễ sửa tiếp.
- Sửa báo nhầm "Bạn vừa dùng chuột" (vd. Spark Desktop): chỉ coi là bạn đang dùng chuột khi con trỏ đang di chuyển
  ngay trước lúc kéo (đo 2 lần cách 0,3 s), không còn so với chỗ con trỏ lúc bấm "Khôi phục".

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/download/water-window-restore-v0.1.6/water-window-restore-0.1.6.zip

## 0.1.5 (build 6) — 2026-12-08

- Chuột không còn "chạy qua chạy về, bấm lung tung": tối đa 3 điểm nắm (trước 8 điểm × 2 lượt), chỉ bấm vào chỗ trống
  trên thanh tiêu đề của đúng cửa sổ đó (bỏ nút, ô nhập, ảnh, ô danh sách…); không tìm được chỗ an toàn thì không bấm.
  Thử lại chỉ ở đúng điểm đã nắm được.
- Không còn bị macOS hiểu nhầm là nhấp đúp thanh tiêu đề (= phóng to/thu nhỏ cửa sổ — nguyên nhân cửa sổ bị sai cỡ).
- Bạn đụng chuột giữa chừng → app dừng thao tác chuột ngay, không bấm tiếp, không kéo con trỏ về chỗ cũ.
- Chạy ngầm "tự sửa khi rảnh tay" KHÔNG còn di chuột / bấm phím / giành focus: chỉ đổi vị trí + kích thước; cửa sổ cần
  đổi Desktop được báo để bạn bấm "Khôi phục bố cục". App sửa ngầm không được sẽ không bị thử lại mỗi 10 phút nữa
  (thử lại khi bạn bấm Khôi phục hoặc mở lại app). Cửa sổ phụ không bao giờ bị kéo bằng chuột.
- Cửa sổ "chuyển xong mà không full": chờ cửa sổ đứng yên sau khi đổi Desktop rồi mới đặt cỡ, đặt lại tối đa 4 lần và
  kiểm tra theo kích thước thật của hệ thống. Chỉ ghi "app giới hạn kích thước" khi app thật sự giữ một cỡ cố định;
  còn lại báo lỗi rõ "chưa đúng kích thước" thay vì báo thành công.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/download/water-window-restore-v0.1.5/water-window-restore-0.1.5.zip

## 0.1.4 (build 5) — 2026-12-02

- Sửa lỗi lúc được lúc không "Không chuyển được sang Desktop đích" (Claude, ChatGPT, WhatsApp, Photos, Water Tool
  Autopublisher…): kéo đủ xa để macOS nhận là đang kéo cửa sổ, thử nhiều điểm nắm trên thanh tiêu đề (bỏ qua nút / ô
  nhập), chỉ bấm ⌃←/⌃→ khi đã chắc nắm được cửa sổ, và chờ macOS chuyển Desktop xong rồi mới kiểm tra.
- Thông báo lỗi nói đúng nguyên nhân: không nắm được thanh tiêu đề / phím không chuyển Desktop / cửa sổ không đi theo.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/download/water-window-restore-v0.1.4/water-window-restore-0.1.4.zip

## 0.1.3 (build 4) — 2026-11-29

- Mặc định bật tự động cập nhật (tắt được trong bảng luật: "Tự kiểm tra cập nhật", "Tự cài bản mới").
- Menu bar có nút nhanh "Thêm “app đang dùng” (vị trí hiện tại)" — hoặc "Cập nhật vị trí…" nếu app đã có luật.
- ⌘W đóng được cửa sổ bảng luật (thêm menu chính: ⌘W, ⌘Q, ⌘H, ⌘M, cắt/chép/dán).

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/download/water-window-restore-v0.1.3/water-window-restore-0.1.3.zip

## 0.1.2 (build 3) — 2026-11-28

- Kích thước mặc định của luật mới là "Giữ nguyên cỡ" (trước là Full). Luật đã có giữ nguyên như cũ.
  "Chụp bố cục" vẫn nhận ra cửa sổ đang đúng 1/2, 1/4, 1/3… ; không khớp mẫu nào → Giữ nguyên cỡ.
- Thêm ô "Tự tải bản cập nhật", bật sẵn: app tự tải bản mới và cài khi thoát app.
- Chạy ngầm (chọn trong bảng luật hoặc menu bar): dò app lệch luật mỗi 30 giây — chỉ đọc danh sách cửa sổ, không
  đụng chuột/phím. Hai chế độ: "chỉ báo app lệch" (menu bar hiện "N lệch") và "tự sửa khi rảnh tay" (mặc định: chỉ sửa
  khi không chạm chuột/phím ≥ 60 giây, bỏ qua app đang dùng, mỗi app tối đa 1 lần / 10 phút). Có thể tắt.
- Mở một app có luật → tự đưa app đó về chỗ sau ~3 giây (khi chạy ngầm đang bật).
- Máy thức dậy sau khi ngủ → tự khôi phục (theo ô "Tự khôi phục khi cắm màn hình / máy thức dậy").
- "Thêm app" lấy luôn vị trí hiện tại của app (màn hình, Desktop, kích thước) thay vì để mặc định.
- Mỗi dòng luật có nút 📷 "Lấy vị trí hiện tại" để cập nhật một app mà không phải chụp lại toàn bộ.
- "Giữ nguyên cỡ": cửa sổ đã nằm gọn trong màn hình đích thì để nguyên vị trí (trước đây bị kéo vào giữa).

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/download/water-window-restore-v0.1.2/water-window-restore-0.1.2.zip

## 0.1.1 (build 2) — 2026-11-28

- Sửa lỗi "Không điều khiển được cửa sổ" với cửa sổ đang bị app khác che (vd. nằm dưới Final Cut Pro): tìm cửa sổ thêm theo vị trí + kích thước khi app không trả số cửa sổ.
- Cửa sổ ở Desktop khác: dò lâu hơn một chút (tối đa 0,8 giây, chỉ khi cần) và thử lại sau khi đưa app lên trước.
- Cửa sổ phụ/ẩn của app (vd. cửa sổ thứ 2 của Photoshop) không còn báo lỗi — ghi "Bỏ qua cửa sổ phụ".
- Thông báo lỗi ghi rõ cửa sổ đang ở đâu và app đã thử những gì.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/download/water-window-restore-v0.1.1/water-window-restore-0.1.1.zip

## 0.1.0 (build 1) — 2026-11-28

- Bản đầu tiên: ghi nhớ mỗi app ở màn hình nào, Desktop thứ mấy, kích thước nào (Full, 1/2, 1/4, 1/3, 2/3, giữa, giữ nguyên).
- "Chụp bố cục hiện tại": tự tạo luật từ vị trí các cửa sổ ở mọi Desktop của mọi màn hình.
- "Khôi phục bố cục" một nút trên menu bar hoặc phím tắt ⌃⌥⌘R; app không có luật được để nguyên.
- Tự khôi phục khi cắm lại màn hình (chờ 6 giây cho macOS ổn định), có thể tắt.
- Báo kết quả từng app (đã về chỗ / lỗi và lý do).
- Mở cùng máy, cập nhật một chạm (Sparkle).

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/download/water-window-restore-v0.1.0/water-window-restore-0.1.0.zip
