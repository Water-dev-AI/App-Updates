# CHANGELOG — Water Bar

## 1.4.5 (build 28) — 2026-11-29

- macOS 27: sửa lỗi thu gọn mà icon bên trái vạch │ (vd BetterDisplay, Water Data Mirror) vẫn hiện khi thanh menu thiếu chỗ. Bản 1.4.4 ghi nhớ sai mọi app là "bên phải"; giờ chỉ ghi nhớ khi đọc được vị trí thật, và làm mới trí nhớ (vài lần thu gọn đầu có thể chưa ẩn hết khi │ nằm trong », cho tới khi Water Bar thấy lại vị trí thật).
- Cập nhật tự động bật sẵn: tự kiểm tra và **tự cài bản mới** (cài khi thoát/mở lại app). Tắt được trong Cài đặt (ô "Tự kiểm tra cập nhật", "Tự cài bản mới").

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/download/water-bar-v1.4.5/water-bar-1.4.5.zip

## 1.4.4 (build 27) — 2026-11-28

- macOS 27: sửa lỗi bấm 💧 mà không thu gọn được khi thanh menu thiếu chỗ. Lúc đó macOS dồn cả vạch │ vào nút », Water Bar không đọc được vị trí │. Giờ Water Bar vẫn thu gọn: icon đang hiện trên thanh menu được giữ, icon nằm trong » ẩn/hiện theo vị trí đã nhớ (bên trái │ thì ẩn).

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/download/water-bar-v1.4.4/water-bar-1.4.4.zip

## 1.4.3 (build 26) — 2026-11-24

- macOS 27: sửa lỗi chú thích (tooltip) bị kẹt trên màn hình sau khi thu gọn. Vạch │ và giọt nước 💧 không còn tooltip trên macOS 27; với app khác (vd KDE Connect), Water Bar chờ tooltip tắt rồi mới ẩn, và nếu vẫn kẹt thì cho app đó hiện lại chốc lát để tự tắt.
- macOS 27: sửa lỗi một số app bên phải vạch │ bị ẩn. Water Bar chờ macOS xếp xong thanh menu rồi mới đọc vị trí icon, đọc lại nếu vạch │ đè lên icon khác, và nhớ app nằm bên nào của │ (khi icon tạm thời không thấy).

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/download/water-bar-v1.4.3/water-bar-1.4.3.zip

## 1.4.2 (build 25) — 2026-11-23

- macOS 27: sửa lỗi icon "ẩn rồi lại hiện". Khi mở rộng, macOS dồn icon thiếu chỗ vào nút »; Water Bar không thấy các icon đó nên trước đây để chúng hiện lại sau khi thu gọn. Giờ chỉ app có icon nằm **bên phải** vạch │ được hiện, mọi icon còn lại (kể cả trong ») đều ẩn.
- macOS 27: đọc vị trí icon của các app song song (thu gọn nhanh hơn); app tắt Trợ năng luôn được hiện.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/download/water-bar-v1.4.2/water-bar-1.4.2.zip

## 1.4.1 (build 24) — 2026-11-23

- macOS 27: sửa lỗi lần thu gọn thứ hai đọc sai vị trí vạch │ nên không ẩn được gì.
- macOS 27: chờ lâu hơn với app trả lời chậm; nhật ký `hide27.txt` ghi đầy đủ danh sách icon ở lần thu gọn đầu tiên (để chẩn đoán).

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/download/water-bar-v1.4.1/water-bar-1.4.1.zip

## 1.4.0 (build 23) — 2026-11-23

- **Sửa lỗi macOS 27**: Water Bar ẩn được icon trở lại. macOS 27 không cho kéo dài vạch │ nữa, nên Water Bar dùng cơ chế giới hạn thanh menu có sẵn của macOS.
  - Cách dùng như cũ: ⌘-kéo icon sang bên trái vạch │ để ẩn, bấm 💧 để hiện/ẩn.
  - Ẩn theo **từng app** (app có icon nằm cả hai bên │ sẽ luôn hiện); icon hệ thống (Control Center, Wi-Fi, pin, đồng hồ…) luôn hiện.
  - Cần quyền **Trợ năng** và Water Bar phải nằm trong thư mục **Applications**. Lỗi bất kỳ → icon vẫn hiện đủ, ghi nhật ký `~/Library/Logs/WaterBar/hide27.txt`.
  - Trên macOS 27, icon không đủ chỗ được macOS gom vào nút » → Water Shelf tạm tắt.
- macOS 13–26: không thay đổi.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/download/water-bar-v1.4.0/water-bar-1.4.0.zip

## 1.3.1 (build 22) — 2026-11-14

- Bản thử nghiệm luồng **Cập nhật một chạm** từ 1.3.0: tải, kiểm tra chữ ký, thay app và mở lại.
- Không thay đổi chức năng; cài đặt, phím tắt và quyền Trợ năng / Ghi màn hình giữ nguyên.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/download/water-bar-v1.3.1/water-bar-1.3.1.zip

## 1.3.0 (build 21) — 2026-11-14

- **Cập nhật một chạm**: chuột phải giọt nước 💧 → **Kiểm tra cập nhật…**, hoặc nút **Kiểm tra cập nhật** trong Cài đặt. Có bản mới → tải, kiểm tra chữ ký, thay app và mở lại.
- Tự kiểm tra cập nhật mỗi ngày (bật/tắt trong Cài đặt). Có bản mới thì menu hiện **Có bản x.y.z · Cập nhật…**, không bật cửa sổ đè lên việc đang làm.
- Cài đặt, phím tắt và quyền Trợ năng / Ghi màn hình giữ nguyên sau khi cập nhật (bản phát hành ký bằng cùng chứng chỉ "Water Bar Local Signing").

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/download/water-bar-v1.3.0/water-bar-1.3.0.zip
