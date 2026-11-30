<p align="center">
  <img src="docs/hub-voice-logo.png" alt="AI Hub" width="160">
</p>

# AI Hub

Hub AI cá nhân chạy toàn màn hình (kiosk) trên máy tính bảng Linux có màn cảm ứng. Hub là **Physical Device client** của vela-server: nói chuyện với voice agent qua Voice Protocol, đồng thời hiển thị đồng hồ, thời tiết, lịch, hẹn giờ, ngày đặc biệt, Reminder, ảnh và điều khiển nhà (demo).

- Gọi bằng wake word **"hey jarvis"** (openWakeWord chạy cục bộ qua ONNX Runtime) hoặc chạm Orb.
- Agent điều khiển màn hình qua tool Device MCP (`hub_open_screen`, `hub_timer_start`, `hub_calendar_create`…).
- Dữ liệu cục bộ (hẹn giờ, Reminder, ngày đặc biệt) lưu bằng SQLite; widget có cache khi mất mạng.
- Setup web nhỏ trong cùng process, mở cho LAN tại `http://<máy>:8080`.

Ý tưởng sản phẩm đầy đủ: [docs/concept.md](docs/concept.md).

## Kiến trúc

Workspace Rust ba crate, phụ thuộc một chiều `voice-client ← hub-core ← apps/hub` ([ADR 0001](docs/adr/0001-three-crate-workspace.md)):

| Crate | Vai trò |
|---|---|
| [`crates/voice-client`](crates/voice-client) | Kết nối Voice Protocol tới vela-server: OTA, WebSocket, frame Opus, MCP, reconnect. Không UI, không thiết bị âm thanh. |
| [`crates/hub-core`](crates/hub-core) | Toàn bộ hành vi của hub: actor giữ trạng thái, hội thoại, điều hướng, các tính năng, nguồn dữ liệu (Open-Meteo, Google Calendar, Home Assistant), Setup web, SQLite. Không Slint, không audio, không lời gọi OS. |
| [`apps/hub`](apps/hub) | App Slint (binary `ai-hub`) và adapter phần cứng: audio (`cpal`, libopus), wake word (`ort`), backlight, mạng. |

UI chỉ đọc `UiState` từ actor ([ADR 0002](docs/adr/0002-single-process-actor-ui-reads-snapshot.md)). Thiết kế chi tiết: [docs/codebase.md](docs/codebase.md).

## Yêu cầu

- Rust 1.98 (ghim trong [`rust-toolchain.toml`](rust-toolchain.toml); rustup tự cài).
- macOS: `brew install opus`.
- Một vela-server để nói chuyện (chạy cục bộ bằng compose của repo `AI_Agent_Voice_rust`).

## Chạy trên máy phát triển (Mac / Linux desktop)

```bash
cp .env.example .env
```

```bash
scripts/run.sh
```

`scripts/run.sh` dùng backend `desktop` (winit), nạp `.env`, và đặt `SLINT_SCALE_FACTOR` để layout 1920×1080 vừa màn hình; chỉnh bằng biến này nếu cửa sổ quá to. Lần đầu mở, app tự tải model wake word (~3,7 MB) vào `models/`.

Kết nối voice: mở **Settings → Kết nối voice**, nhập OTA URL (vd. `http://localhost:<port>/voice/ota`), lưu rồi nhập mã kích hoạt trên admin web của vela-server.

Mac không có khử vọng cho app, nên **đeo tai nghe** khi thử nói chuyện. Chi tiết: [docs/development.md](docs/development.md).

### Biến môi trường

| Biến | Ý nghĩa |
|---|---|
| `AI_HUB_DATA_DIR` | Thư mục dữ liệu (`config.toml`, SQLite, cache). Mặc định `STATE_DIRECTORY`, rồi `.data/` |
| `AI_HUB_MODELS_DIR` | Thư mục model ONNX wake word. Mặc định `models/` |
| `AI_HUB_GOOGLE_CLIENT_ID`, `AI_HUB_GOOGLE_CLIENT_SECRET` | OAuth client (loại Desktop app) cho Google Calendar |
| `SLINT_SCALE_FACTOR` | Tỉ lệ hiển thị cửa sổ desktop |

## Test

```bash
scripts/test.sh
```

In một dòng tóm tắt khi pass, chỉ in lỗi khi fail. Nhận tham số của `cargo test`, vd. `scripts/test.sh -p hub-core`. Mọi worktree dùng chung `target/` của checkout chính.

## Cài lên máy tính bảng

Thiết bị đích: Fujitsu Q5010 (x86_64, Debian 13 trixie, không desktop). Build ngay trên máy, không cross-compile ([ADR 0014](docs/adr/0014-debian-tablet-native-build.md)); backend Slint `linuxkms` + FemtoVG vẽ thẳng ra DRM/KMS ([ADR 0003](docs/adr/0003-slint-linuxkms-femtovg.md)).

Lần đầu (cài thư viện, Rust, user `hub`, bật service):

```bash
scripts/install-linux.sh --init
```

Các lần sau:

```bash
git pull && scripts/install-linux.sh
```

Script build với `--no-default-features --features kiosk`, chép binary vào `/opt/ai-hub` và khởi động lại [`ai-hub.service`](deploy/ai-hub.service). Xem log:

```bash
journalctl -u ai-hub -f
```

## Tài liệu

| Tài liệu | Nội dung |
|---|---|
| [docs/concept.md](docs/concept.md) | Ý tưởng, luồng voice, từng màn hình |
| [docs/codebase.md](docs/codebase.md) | Thiết kế module và cấu trúc thư mục |
| [docs/development.md](docs/development.md) | Phát triển trên Mac, build cho máy tính bảng |
| [docs/limitations.md](docs/limitations.md) | Những gì hub chưa làm được |
| [docs/adding-a-feature.md](docs/adding-a-feature.md) | Checklist thêm tính năng ([ADR 0015](docs/adr/0015-feature-registry-and-trait.md)) |
| [docs/adr/](docs/adr/) | Các quyết định kiến trúc đã chốt |
| [GLOSSARY.md](GLOSSARY.md) | Từ vựng của dự án |
| [AGENTS.md](AGENTS.md) | Quy ước code cho người và agent |
