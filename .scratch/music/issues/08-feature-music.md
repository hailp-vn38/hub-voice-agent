# 08 — `features::music`: hàng đợi, tool, giảm nhạc

Status: ready-for-agent
Blocked by: 02, 06
Spec: [../spec.md](../spec.md) §5, §6

Theo checklist [adding-a-feature.md](../../../docs/adding-a-feature.md) phần A.

## Việc

- `Screen::Music` (+ `Screen::ALL`), một hàng `Spec` trong registry (tiền tố tool `hub_music_`, từ khoá server tool "music"/"nhạc", job `music:`), impl `Feature` trong `dispatch.rs`, field `music` trong `Hub`.
- `crates/hub-core/Cargo.toml`: `music = { path = "../music", default-features = false }` (không kéo player; ADR 0016).
- Port `MusicCatalog` trong `ports.rs` (future viết dạng `Pin<Box<dyn Future…>>` như các port hiện có); adapter `sources/ytmusic.rs` bọc `music::Catalog`; fake trong `tests/support`. `Ports.music`.
- `Io` thêm `music_tx: mpsc::Sender<MusicCommand>`, `music_rx: mpsc::Receiver<MusicEvent>`; nhánh mới trong `runtime/run.rs`. Nối hai kênh trong `main.rs`.
- `runtime/effects.rs`: thêm `Effect::Music(MusicCommand)`, gửi qua `Io.music_tx`. Feature trả effect này, không giữ sender riêng.
- `features/music/queue.rs` (luật thuần): `play_now`, `next`, `previous(position)` (> 3 s thì về đầu bài), `on_ended`, `needs_radio`, `preload_target`, `generation`.
- `features/music/tools.rs`: `hub_music_play`, `hub_music_control`, `hub_music_queue_add`, `hub_music_now` như spec. `hub_music_theme` để ticket 10.
- `feature.rs`:
  - Tool tìm bài → `Effect::Spawn` job `music:search` → reply sau khi đã gửi `Play`.
  - `Started` → gửi `Preload` bài kế. `Ended` → bài kế. Hết hàng đợi mà bài nguồn là bài lẻ → nạp radio.
  - `Failed` → bỏ qua sang bài kế; `NeedsAccount` → ghi lý do vào `UiState` ("Bài này cần đăng nhập").
  - `Failed { NoOutput }` → không chuyển bài (mọi bài đều sẽ lỗi), dừng hàng đợi, `UiState` ghi "Không có loa"; tool `hub_music_play` reply lỗi để trợ lý nói lại.
- Giảm nhạc: khi `conversation` hoặc `alerts` đổi trạng thái → `AudioCommand::MusicGain` theo bảng spec §6. Giá trị mặc định nằm trong `config.toml` `[music]`.
- `UiState.music`; `present/music.rs` → `MusicView` (bài, nghệ sĩ, ảnh bìa, trạng thái, nhãn thời lượng, hàng đợi), chưa có lyrics và theme.
- Tài liệu: `GLOSSARY.md` (Màn tính năng: Nghe nhạc / Đang phát), `docs/codebase.md` (bảng module, cây thư mục, crate `music`).

## Nghiệm thu

- [ ] Unit test `queue`: tiếp/trước, trước khi > 3 s, hết hàng đợi, nạp radio một lần.
- [ ] `crates/hub-core/tests/music.rs` qua `run()` với fake catalog:
  - `ToolCall hub_music_play` → `MusicCommand::Play` → reply có tên bài → `UiState.view` là màn Nhạc.
  - `Ended` → `Play` bài kế với `generation + 1`; sự kiện mang generation cũ bị bỏ.
  - Wake word khi đang phát → `MusicGain(0.1)`; về Idle → `MusicGain(1.0)`.
  - `Failed { NoOutput }` → không có `Play` nào tiếp theo; `UiState` có thông báo.
- [ ] `cargo test -p hub-core` không build `symphonia`/`opus`.
- [ ] `every_defined_tool_routes_back_to_its_own_feature` và test round-trip `Screen` đều qua.
