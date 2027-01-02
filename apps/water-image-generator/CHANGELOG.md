# CHANGELOG — WATER IMAGE GENERATOR

## 2.16.1 (build 57) — 2027-01-02

- **Sửa lỗi chọn Instant / Light mà ChatGPT vẫn chạy Medium:** app không mở được menu chọn mức của ChatGPT. Nay app mở menu như bấm chuột thật, đọc lại nhãn để chắc đã đổi, và kiểm lại trước **mỗi** shot.
- Nếu vẫn không đổi được, nhật ký ghi rõ ChatGPT đang ở mức nào và menu có những mục gì.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/tag/water-image-generator-v2.16.1

## 2.16.0 (build 56) — 2027-01-02

- **Tiết kiệm lượt tạo ảnh** (mục 2. Thiết lập → Tiết kiệm lượt), 3 mức: **Hơi tiết kiệm** (giữ tối đa 75% shot), **Tiết kiệm trung bình** (50%), **Cực tiết kiệm** (30%). Mặc định tắt.
  - Ưu tiên giữ shot có số liệu, rồi shot phức tạp / khó tìm tư liệu; loại trước các cảnh chung chung dễ tìm video (người đi đường, văn phòng, gõ máy tính, họp…).
  - App tự phân tích trên máy, không tốn lượt AI. Shot bị loại chỉ bỏ tick và ghi lý do; tick lại từng shot hoặc bấm **Tick lại shot đã loại** nếu còn lượt.
- **Sửa ảnh bị lạc sang Trung Quốc:** trước đây prompt nào cũng kèm luật cờ Trung Quốc và ví dụ Đài Loan, kể cả tin châu Âu, nên AI dễ vẽ luôn cờ và người Trung Quốc. Nay luật này chỉ gửi khi bản tin có liên quan Trung Quốc. Mọi prompt có thêm luật: người, kiến trúc, quốc kỳ phải đúng nước trong tin. Prompt lưu trong app không bị sửa.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/tag/water-image-generator-v2.16.0

## 2.15.2 (build 55) — 2026-12-26

- **Quay lại như 2.15.0** (hết lượt hôm 26/12 là do dùng Codex tạo ảnh song song, không phải do prompt):
  - Prompt "2: Prompt thường" mặc định trở lại đúng mẫu 2.15.0 (xác minh lãnh đạo đương nhiệm bằng nguồn cập nhật, đáng tin cậy; 6 352 ký tự), không sửa thêm. Máy đang dùng prompt mặc định được tự cập nhật; máy đã tự sửa thì app hỏi.
  - Bỏ "mỗi shot một chat mới": mỗi WebKit lại dùng một chat cho cả lô như trước (5 WebKit → 5 chat).

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/tag/water-image-generator-v2.15.2

## 2.15.1 (build 54) — 2026-12-26

- **Giảm hao hạn mức ChatGPT.** Từ 12/2026 gói Plus tính mỗi ảnh vào hạn mức chung (5 giờ + tuần); lô thử với prompt mới chỉ được 29 ảnh.
  - **Mỗi shot một chat mới:** trước đây mỗi WebKit dồn cả lô vào một chat, chat càng dài mỗi lần gửi ChatGPT càng phải đọc lại nhiều prompt + ảnh cũ. Nay mỗi shot mở chat mới; các lượt sửa QC của shot đó vẫn trong chat của nó. Nhật ký ghi "mở chat mới cho shot". Cuối lô app vẫn tự xoá các chat tạm.
  - **Prompt thường:** kiểm tra lãnh đạo đương nhiệm bằng hiểu biết sẵn có, **không tìm kiếm web, không suy nghĩ dài**; không chắc thì bỏ chân dung. Máy đang dùng prompt mặc định được tự cập nhật; máy đã tự sửa thì app hỏi.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/tag/water-image-generator-v2.15.1

## 2.15.0 (build 53) — 2026-12-26

- **Prompt "2: Prompt thường" mặc định thay bằng mẫu mới bạn gửi.** Mẫu mới thêm:
  - Chân dung lãnh đạo / người giữ chức vụ phải xác minh đúng người **đương nhiệm** (đúng thời điểm của đoạn tin), không dùng người tiền nhiệm; không chắc thì bỏ chân dung.
  - Số viết bằng **chữ số** (`45.000`, không "45 nghìn"); chỉ giữ "triệu"/"tỷ" khi số quá dài.
  - Tiền tệ ghi đúng **mã** (`USD`, `VND`, `EUR`), không ghi chung chung "đô la".
  - Mỗi từ trong nhãn **viết hoa chữ cái đầu**.
  - Vẫn giữ luật ảnh thật, cờ Trung Quốc úa màu, che mờ nội dung nhạy cảm.
- Máy đang dùng prompt thường mặc định (chưa tự sửa) được **tự cập nhật**; máy đã tự sửa prompt thì app hỏi "Giữ prompt của tôi" / "Dùng prompt mặc định mới" (có sao lưu). Bộ "1: Prompt né AI marker" không đổi.
- **QC hiểu số đã đổi cách viết:** ảnh ghi `45.000` cho đoạn tin "45 nghìn", `1.500.000` cho "1,5 triệu", `14.000.000.000 USD` cho "14 tỷ USD" không còn bị coi là "số lạ".
- Mẫu mới dài hơn (6 352 ký tự), nên giới hạn prompt gửi đi nâng từ 7 000 lên 7 500 ký tự. App vẫn tự bớt ngữ cảnh các shot liền kề để không vượt giới hạn, nên thường chỉ còn 0–1 shot trước/sau.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/tag/water-image-generator-v2.15.0

## 2.14.2 (build 52) — 2026-12-21

- **ChatGPT báo giới hạn tạo ảnh → app tự chờ rồi gửi lại.** Lô 21/12: 5 shot (24–28) gửi cùng lúc rồi treo ~7 phút không có ảnh, phải dừng lô chạy lại. Nay khi ChatGPT trả lời kiểu "You've hit the image generation limit / try again in N minutes / bạn tạo ảnh quá nhanh…", app ghi **BÁO GIỚI HẠN** vào nhật ký, cho **mọi cửa sổ WebKit** cùng nghỉ (theo số phút ChatGPT báo; không ghi thì 3 phút, tối đa 30 phút) rồi gửi lại, tối đa 3 lần mỗi shot, không tính vào số lần thử lại.
- Chờ ảnh quá 90 giây mà ChatGPT không xử lý: nhật ký ghi kèm câu ChatGPT trả lời (nếu có) để biết lý do.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/tag/water-image-generator-v2.14.2

## 2.14.1 (build 51) — 2026-12-21

- **Sửa chọn mức phản hồi theo giao diện ChatGPT mới (12/2026).** ChatGPT gộp chọn model và mức suy nghĩ vào một nút trong ô nhập ("6.3 Astra Light", "6 Luna Medium"); mức nhanh nhất nay tên **Light** thay cho Instant. App cũ không tìm thấy "Instant" nên để nguyên mức ChatGPT đang chọn (thường là Medium) → tạo ảnh chậm và tốn hạn mức 5 giờ. Nay mục **Phản hồi = Instant / Light** chọn đúng mức Light, kiểm lại nhãn sau khi chọn, và nhật ký ghi nhãn ChatGPT đang dùng (vd "W1 sẵn sàng · Instant / Light (ChatGPT: 6.3 Astra Light)"); chưa đặt được thì ghi **CẢNH BÁO** kèm mức hiện tại.
- App không đổi phiên bản model (Latest / GPT-6.2 …), chỉ đổi mức suy nghĩ.
- Nếu ChatGPT đang ở chế độ **Work**, app chuyển về **Chat** trước khi gửi (Work là chế độ tác vụ, tốn hạn mức).

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/tag/water-image-generator-v2.14.1

## 2.14.0 (build 50) — 2026-12-19

- **Hai bộ prompt dùng song song**, chọn ở mục **3. Prompt gửi AI** (luôn hiện, khoá khi đang chạy lô):
  - **1: Prompt né AI marker** — **mặc định mới**: ảnh infographic / đồ họa phẳng kiểu bản tin truyền hình, tuyệt đối không giống ảnh chụp; người chỉ là pictogram/silhouette, không chân dung người thật; không dựng cảnh bắt giữ, xét xử, tai nạn, bạo lực như thật; tối đa 8 từ nhãn khi có số liệu, không có số liệu thì 0 số và tối đa 3 từ nhãn. Có prompt sửa ảnh đi kèm cùng phong cách đồ họa.
  - **2: Prompt thường** — prompt cũ (ảnh thật / ảnh ghép báo chí photorealistic), giữ nguyên file `master-prompt.md` / `correction-prompt.md`, kể cả phần bạn đã tự sửa.
- Mỗi bộ có file riêng trong Workspace (bộ 1: `master-prompt-ne-ai-marker.md`, `correction-prompt-ne-ai-marker.md`). Sửa và **Lưu prompt** chỉ ghi vào bộ đang chọn; nút **Mặc định** nạp mặc định của bộ đang chọn. Đổi bộ thì prompt đang soạn được lưu vào bộ cũ trước, không mất chỉnh sửa.
- Máy đã cài bản cũ được chuyển sang bộ 1 một lần (nhật ký có ghi); muốn quay lại thì chọn **2: Prompt thường**.
- QC chữ trên ảnh theo bộ đang dùng: bộ 1 cho tối đa 8 từ nhãn (có số liệu) / 3 từ nhãn và không số (không có số liệu); bộ 2 giữ như cũ (6 từ / không chữ). Nhật ký đầu lô ghi bộ prompt đang dùng.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/tag/water-image-generator-v2.14.0

## 2.13.0 (build 49) — 2026-11-29

- **Prompt mặc định thêm luật bắt buộc che mờ nội dung nhạy cảm:** nội tạng, máu, vết thương, thi thể, cảnh tai nạn hoặc bạo lực phải làm mờ mạnh đúng vùng đó (chỉ còn gợi hình, không thấy chi tiết); mặt nạn nhân (người bị hại, bị thương, tử vong, trẻ em trong vụ việc) phải che mờ, không nhận dạng được. Prompt sửa ảnh cũng giữ/che mờ các vùng này. Luật cờ Trung Quốc được viết gọn lại (nội dung không đổi).
- Máy đang dùng prompt mặc định được tự cập nhật. Máy có prompt **tự sửa**: luật che mờ được nối thêm vào cuối prompt một lần (có sao lưu bản cũ), và app hỏi có muốn dùng prompt mặc định mới không.
- **Tự động cập nhật bật sẵn:** thêm ô **Tự cài bản mới** cạnh **Tự kiểm tra cập nhật**, cả hai mặc định bật (máy đã cài được bật một lần). App tự tải bản mới và cài khi thoát app, không cắt ngang lô đang chạy. Bỏ tick để tắt; lựa chọn được giữ.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/tag/water-image-generator-v2.13.0

## 2.12.6 (build 48) — 2026-11-28

- **Sửa tiếp lỗi Gemini chỉ giữ dòng đầu prompt.** Log 2.12.5 cho thấy app nhập đủ prompt (4 595/4 595 ký tự) nhưng nửa giây sau ô nhập Gemini tự dựng lại nội dung và chỉ còn dòng đầu (49 ký tự), nên shot đi Gemini không bao giờ gửi được. Nay app thử lần lượt nhiều cách nhập, mỗi cách chờ rồi kiểm lại: nhập thường → nhập qua bộ soạn thảo của Gemini → dựng từng đoạn → gõ từng dòng → cuối cùng gộp prompt thành **một dòng** (Gemini luôn giữ dòng đầu). Cách nào chạy được sẽ được dùng trước cho các shot sau.
- Log ghi từng cách đã thử, ví dụ "nhập bằng insertText 4595/4595 ký tự, sau 450 ms còn 49 | nhập bằng editorAPI 4595/4595 ký tự OK".

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/tag/water-image-generator-v2.12.6

## 2.12.5 (build 47) — 2026-11-27

- **Sửa lỗi Gemini chỉ nhận dòng đầu của prompt** ("TẠO MỘT ẢNH MINH HỌA HOÀN CHỈNH CHO ĐOẠN TIN SAU.") rồi hỏi lại "Bạn vui lòng gửi nội dung đoạn tin…" thay vì tạo ảnh. Nguyên nhân: ô nhập của Gemini bỏ mất phần sau chỗ xuống dòng đầu tiên khi app nhập prompt nhiều dòng. Nay app kiểm tra ô nhập đã có đủ prompt chưa; thiếu thì nhập lại theo từng dòng.
- App **không gửi prompt bị cụt** nữa: nếu ô nhập vẫn thiếu nội dung, lượt gửi được tính là lỗi nhập, app mở lại chat và tự thử lại. Log ghi cách nhập và số ký tự (ví dụ "nhập bằng paragraphs 3 812/3 812 ký tự").

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/tag/water-image-generator-v2.12.5

## 2.12.4 (build 46) — 2026-11-27

- **Khung "1. KB mới" mặc định thu gọn còn 5 dòng** để thấy ngay các nút bên dưới mà không phải cuộn. Bấm **Mở rộng** (cạnh số shot) để xem/sửa toàn bộ KB, bấm **Thu gọn** để thu lại. Khi thu gọn vẫn cuộn được bên trong khung.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/tag/water-image-generator-v2.12.4

## 2.12.3 (build 45) — 2026-11-26

- **Sửa lỗi app tự thoát ("quit unexpectedly") khi đang chạy lô trên macOS 27.** Nguyên nhân (từ báo cáo crash): bước QC đọc chữ trên ảnh (OCR của macOS) gặp lỗi và trên macOS 27 báo lỗi hai lần cho cùng một ảnh; app xử lý cả hai lần nên Swift dừng app ngay. Nay lần báo thứ hai bị bỏ qua, app không còn thoát.
- OCR lỗi thì tự thử lại một lần; vẫn lỗi thì shot được đánh dấu "Cần xem lại" (ảnh vẫn lưu trong folder ngày, tag đỏ) như trước, và log ghi rõ lý do lỗi QC.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/tag/water-image-generator-v2.12.3

## 2.12.2 (build 44) — 2026-11-22

- **Không còn bị macOS đòi mật khẩu Keychain** ("WATER IMAGE GENERATOR wants to use … Khóa chính WebCrypto … in your keychain") sau khi cập nhật. Nguyên nhân: khung ChatGPT/Gemini/Grok (WebKit) cất khoá mã hoá trong Keychain, mà app chưa có chữ ký cố định nên mỗi bản cập nhật macOS coi là app khác và hỏi lại mật khẩu. Nay app tự cấp khoá này cho WebKit (lưu trong `~/Library/Application Support/local.newsvisual.ImageChatGPTApp/webcrypto-master-key.bin`, chỉ tài khoản máy đọc được), WebKit không đụng Keychain nữa.
- Lần đầu mở bản này có thể phải đăng nhập lại ChatGPT/Gemini/Grok trong app một lần. Khoá cũ trong Keychain không còn dùng; có thể xoá trong Keychain Access (tìm "WebCrypto").

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/tag/water-image-generator-v2.12.2

## 2.12.1 (build 43) — 2026-11-22

- **Sửa lỗi gấp: ChatGPT đã trả ảnh nhưng app báo "không trả ảnh sau 2 lần gửi".** Nguyên nhân: prompt mặc định 2.12.0 dài hơn ~1 700 ký tự, đẩy prompt gửi đi (kèm đoạn tin và ngữ cảnh liền kề) vượt khoảng 8 000 ký tự. Với tin nhắn dài như vậy ChatGPT thu gọn nội dung, app không nhận ra tin nhắn vừa gửi nên không ghép được ảnh (log: mọi prompt ≥ 8 083 ký tự đều kẹt "Chờ ChatGPT xác nhận yêu cầu", prompt ≤ 7 832 ký tự chạy bình thường).
- Rút gọn prompt mặc định (vẫn bắt buộc ảnh thật, cấm tranh vẽ/hoạt hình/vector/icon). Máy đang dùng prompt mặc định 2.12.0 được tự cập nhật; máy có prompt tự sửa được hỏi giữ hay dùng bản mới.
- Prompt gửi đi luôn ≤ 7 000 ký tự: nếu dài hơn, app bớt dần số shot trước/sau trong ngữ cảnh liền kề (không cắt đoạn tin hay prompt của bạn). Log ghi độ dài prompt mỗi lần gửi và cảnh báo nếu prompt tự sửa vẫn quá dài.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/tag/water-image-generator-v2.12.1

## 2.12.0 (build 42) — 2026-11-19

- **Prompt mặc định chuyển sang ảnh thật:** ảnh minh họa phải là ảnh chụp / ảnh ghép báo chí photorealistic (chân dung người thật tả thực, bối cảnh và vật thể biểu tượng như ảnh chụp, ghép lớp mềm). Cấm tranh vẽ, minh họa vẽ tay, hoạt hình, cartoon, comic, anime, vector, flat design, line art, icon phẳng, bong bóng thoại. Ý tưởng trừu tượng (AI, tăng trưởng, rủi ro, pháp lý) thể hiện bằng vật thể thật thay vì icon. Prompt sửa ảnh chuyển ảnh dạng vẽ sang ảnh thật, giữ bố cục và số liệu đúng.
- **Thông báo khi prompt mặc định có bản mới:** máy đang dùng prompt mặc định (chưa tự sửa) được cập nhật luôn. Máy có prompt **tự sửa** sẽ hiện thông báo cho chọn **Giữ prompt của tôi** (không đổi gì) hoặc **Dùng prompt mặc định mới** (prompt cũ được sao lưu thành `*.backup-<thời gian>.md` trong `Workspace`). Chỉ hỏi một lần cho mỗi lần prompt mặc định thay đổi; đổi lại sau bằng nút **Mặc định**.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/tag/water-image-generator-v2.12.0

## 2.11.0 (build 41) — 2026-11-16

- **Sửa QC đánh trượt nhầm ảnh lượt đầu có số liệu đúng.** Nguyên nhân: QC so số theo chuỗi ký tự (`12,300` ≠ `12.300`, `42 600` bị tách đôi, `15%` ≠ "15 phần trăm", `12,3 nghìn tỷ` ≠ `12.300 tỷ`), coi nhãn đơn vị nhỏ cạnh số lớn là "chữ quá nhỏ", tính cả "tỷ/đồng" vào ngân sách 6 từ, so từ khoá có dấu sai (chữ "đ"). Báo lỗi đó khiến prompt sửa ảnh xoá luôn số — ảnh không chữ qua mọi kiểm tra OCR nên lại "đạt".
- QC nay so số theo giá trị, bỏ qua nhiễu OCR một chữ số, không tính đơn vị vào ngân sách nhãn, chỉ đánh lỗi chữ thật sự li ti, và **thêm kiểm tra "Có số liệu cốt lõi"**: đoạn tin có dữ liệu định lượng mà ảnh bị xoá hết số thì không còn được tính là đạt.
- Prompt sửa ảnh thêm luật **GIỮ NGUYÊN SỐ LIỆU ĐÚNG**: lỗi lề/vùng nguồn/cỡ chữ thì dời hoặc phóng to, không xoá số. Prompt tùy chỉnh đang dùng được nối luật này một lần (có sao lưu bản cũ).
- **AI dự phòng khi tạo ảnh thất bại** (mặc định **Gemini**, chọn được ChatGPT/Gemini/Grok hoặc Không dùng trong Thiết lập): shot mà AI chính không trả ảnh sau số lần thử sẽ được làm tiếp bằng AI dự phòng ở vòng chạy lại, luân phiên giữa hai AI tới khi có ảnh hoặc bấm Dừng. Shot bị AI chính từ chối vì chính sách cũng được thử một lần bằng AI dự phòng; cả hai cùng từ chối mới bỏ qua.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/tag/water-image-generator-v2.11.0

## 2.10.1 (build 40) — 2026-11-14

- Mỗi lần phát hành nay có **2 bản**: bản chính cho **macOS 14+** và bản **macOS 12+** cho máy cũ (đều chạy Apple Silicon + Intel), cùng nội dung và cùng version.
- Bản macOS 12+ cũng có **cập nhật một chạm** (nút Kiểm tra cập nhật) qua feed riêng, nên chỉ nhận bản macOS 12+, không bị đẩy sang bản macOS 14+.
- Gồm toàn bộ thay đổi của 2.10.0: prompt mặc định có sẵn trong app (cài sang máy khác không còn mất prompt) và luật cờ Trung Quốc úa màu, nhạt.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/tag/water-image-generator-v2.10.1

## 2.10.0 (build 39) — 2026-11-14

- Sửa lỗi cài app sang máy khác (hoặc đặt app ở thư mục khác) thì mất prompt sẵn và không chạy được lô: prompt tạo ảnh và prompt sửa ảnh mặc định nay được đóng gói trong app. Khi `Workspace` chưa có `master-prompt.md`/`correction-prompt.md`, app tự tạo từ prompt mặc định.
- Thêm luật bắt buộc: **mọi lá cờ Trung Quốc trong ảnh phải úa màu, nhạt** (nền nâu đỏ xỉn, sao trắng ngà, không đỏ tươi/vàng tươi), áp dụng cho cả prompt tạo ảnh và prompt sửa ảnh.
- Prompt tùy chỉnh đang dùng không bị ghi đè: app chỉ nối thêm luật cờ Trung Quốc vào cuối một lần (nếu chưa có), sau khi sao lưu bản cũ thành `*.backup-<thời gian>.md` trong `Workspace`.
- Thêm nút **Mặc định** trong trình chỉnh sửa prompt để nạp lại prompt mặc định của app (chỉ ghi file khi bấm **Lưu prompt**).

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/download/water-image-generator-v2.10.0/water-image-generator-2.10.0.zip

## 2.9.0 (build 38) — 2026-11-14

- Thêm **cập nhật một chạm** (Sparkle 2): nút **Kiểm tra cập nhật** và công tắc **Tự kiểm tra cập nhật** ngay dưới tên app, mục **Kiểm tra cập nhật…** trong menu app. Khi có bản mới mà app đang làm việc nền, header hiện **Có bản x.y.z · Cập nhật** thay vì bật cửa sổ đè lên.
- Nút cập nhật bị khoá khi đang chạy lô, để việc cài bản mới (khởi động lại app) không cắt ngang shot.
- Cập nhật chỉ thay app; không đụng tới thư mục `Workspace` cạnh app (settings, prompt tùy chỉnh, run dở), phiên đăng nhập WebKit hay ảnh trong Downloads.
- Version/build lấy từ một nguồn duy nhất là file `VERSION`; bản phát hành được build Universal (Apple Silicon + Intel), ký và đăng tự động bằng GitHub Actions.

Tải về: https://github.com/Water-dev-AI/App-Updates/releases/download/water-image-generator-v2.9.0/water-image-generator-2.9.0.zip
