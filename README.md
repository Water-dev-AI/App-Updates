# App Updates

Kho phát hành bản cập nhật cho các app. **Chỉ chứa file phát hành** (bản build đã ký) và file mô tả bản mới nhất —
**không chứa source code**. Source code của app nằm trong repo private `Water-dev-AI/Claude-Project-all`
(`projects/<ten-app>/`).

## Cách hoạt động (update một chạm)

```
App trên máy người dùng ── hỏi ──▶ apps/<ten-app>/appcast.xml (hoặc latest.json)
                         ◀─ "có bản 1.2.0" ─
Người dùng bấm [Update] ── tải ──▶ GitHub Release  <ten-app>-v1.2.0  (file .zip/.dmg đã ký)
App kiểm tra chữ ký → thay bản cũ → mở lại. Dữ liệu người dùng giữ nguyên.
```

## Cấu trúc

```text
App-Updates/
├── AGENTS.md                 # Quy tắc cho AI khi phát hành
├── README.md
└── apps/
    ├── _template/            # Mẫu cho app mới
    │   ├── appcast.xml       # Dùng cho app macOS + Sparkle
    │   ├── latest.json       # Dùng cho Electron / Tauri / updater tự viết
    │   └── CHANGELOG.md
    └── <ten-app>/            # Mỗi app một thư mục
```

- File phát hành (`.zip`, `.dmg`, `.exe`…) **không commit vào Git** — đặt trong **GitHub Releases**, tag `<ten-app>-v<version>`,
  ví dụ `ghi-chu-nhanh-v1.2.0`.
- Đường dẫn app dùng để kiểm tra bản mới:
  `https://raw.githubusercontent.com/Water-dev-AI/App-Updates/main/apps/<ten-app>/appcast.xml`

## Phát hành bản mới (AI làm theo AGENTS.md)
1. Build + ký app (macOS: ký Developer ID + notarize, ký bản cập nhật bằng khoá EdDSA của Sparkle — khoá nằm trên máy Mac, **không** ở repo).
2. Tạo GitHub Release tag `<ten-app>-v<version>`, đính kèm file.
3. Thêm mục mới vào đầu `appcast.xml` / cập nhật `latest.json`, ghi `CHANGELOG.md` → commit → push.
4. Kiểm tra: mở app bản cũ → Check for Updates → thấy bản mới → cập nhật thành công, dữ liệu còn nguyên.

## Sao lưu
Repo này (kể cả file cài đặt trong Releases) được sao lưu tự động 5 ngày một lần (khoảng 2 giờ sáng) sang Google Drive,
thư mục `GitHub-Backup/App-Updates/`. Script và hướng dẫn: `tools/google-drive-backup/` trong repo Claude-Project-all.

## Ứng dụng có trong repo

| App | Nền tảng | Version mới nhất | Kiểu updater |
|-----|----------|------------------|--------------|
| [water-notif](apps/water-notif/) | macOS 13+ (Apple Silicon) | 0.10.4 (29) | Sparkle 2 |
| [water-quick-copy](apps/water-quick-copy/) | macOS 13+ (Apple Silicon) | 1.2.1 (15) | Sparkle 2 |
| [water-data-mirror](apps/water-data-mirror/) | macOS 13+ (Apple Silicon + Intel) | 1.8.4 (24) | Sparkle 2 |
| [water-image-generator](apps/water-image-generator/) | macOS 14+ và bản macOS 12+ (Apple Silicon + Intel) | 2.16.1 (57) | Sparkle 2 |
| [water-tool-autopublisher](apps/water-tool-autopublisher/) | macOS 13+ (Apple Silicon + Intel) | 2.11.2 (49) | Sparkle 2 |
| [helium-bookmark-sync](apps/helium-bookmark-sync/) | Extension Helium/Chromium (macOS, Linux) | 1.1.0 | updater.sh + latest.json |
| [worldmove-sync](apps/worldmove-sync/) | macOS 14+ (Apple Silicon) | 1.24.1 (122) | Sparkle 2 |
| [water-bar](apps/water-bar/) | macOS 13+ (Universal) | 1.4.5 (28) | Sparkle 2 |
| [simglobe-business](apps/simglobe-business/) | macOS 14+ (Apple Silicon + Intel) | 1.2.0 (4) | Sparkle 2 |
| [water-fcp-backport](apps/water-fcp-backport/) | macOS 12+ (Intel + Apple Silicon) | 0.1.8 (9) | Sparkle 2 |
| [water-window-restore](apps/water-window-restore/) | macOS 13+ (Apple Silicon) | 0.1.8 (9) | Sparkle 2 |
| [muaesim-in](apps/muaesim-in/) | macOS 14+ (Apple Silicon + Intel) | 1.1.1 (102) | Sparkle 2 |
| [water-slidepad](apps/water-slidepad/) | macOS 13+ (Universal) | 0.1.0 (1) | Sparkle 2 |
