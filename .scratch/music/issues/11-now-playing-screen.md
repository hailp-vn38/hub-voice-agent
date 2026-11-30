# 11 — Màn Đang phát toàn màn + bridge

Status: ready-for-agent
Blocked by: 07, 08
Spec: [../spec.md](../spec.md) §7, §7.1 · [ADR 0017](../../../docs/adr/0017-full-screen-now-playing.md)

Theo checklist [adding-a-feature.md](../../../docs/adding-a-feature.md) phần B. Nền động làm ở ticket 12, lyrics ở ticket 13; ticket này dùng nền tạm là `Theme.background` + ảnh bìa.

## Việc

- `ui/contract/music.slint`:
  - `MusicData`: bài, nghệ sĩ, ảnh bìa, trạng thái (đang phát / tạm dừng / đang tải / lỗi), nhãn thời gian, thông báo lỗi.
  - Callback `play-pause`, `next`, `previous`, `seek(float)`, `minimize`, `open-queue`, `talk`.
  - Global riêng `MusicClock`: `position-ms`, `duration-ms`.
- **Toàn màn** (ADR 0017), `components/shell.slint`:
  - Khi `shown == Screen.music`: `StatusBarView`, `PageDots` và `SideBar` (thanh điều hướng + ô Voice) mờ đi trong `anim-screen` và không nhận chạm.
  - `VoiceCaption`, `Alert`, `VoiceSliderOverlay`, `FloatingCardsView` giữ nguyên trên cùng.
  - Vuốt phải về `BackNav.origin` như màn tính năng khác. Thêm vuốt xuống để thu nhỏ, cùng hành vi với nút `minimize`.
- `ui/screens/music.slint` theo bố cục §7.1: có lyrics (chừa cột phải trống cho ticket 13), không lyrics (ảnh bìa giữa), màn hẹp (`cw < 1,3 ch`, xếp dọc). Kích thước theo `u`, `cw`, `ch`.
- Ảnh bìa: đang phát 1,0, tạm dừng 0,88 (400 ms ease-out); đổi bài: ảnh cũ thu 0,96 + mờ (250 ms), ảnh mới 0,94 → 1,0 + hiện dần (350 ms).
- `components/music/chrome.slint`: nút thu nhỏ (trên trái); giờ, nút hàng đợi, nút theme (trên phải); nút mic. Tự ẩn sau 6 s không chạm (mờ 600 ms), không ẩn khi tạm dừng; chạm bất kỳ hiện lại trong 200 ms và chạm đó không kích hoạt nút bên dưới. Khi ẩn: còn vạch tiến độ 2 u ở đáy.
- `components/music/transport.slint`, `progress.slint`: trước / phát-tạm dừng / tiếp, vòng tải quanh nút phát khi `Buffering`. Thanh tiến độ nội suy giữa hai lần cập nhật bằng `animate` tuyến tính; kéo để tua. Vùng chạm ≥ 56 u, phản hồi `anim-tap`.
- Dải sáng Voice: một dải mảnh ở viền dưới màn, màu theo trạng thái Voice (nghe / nghĩ / nói), chỉ hiện trong hội thoại. Nút mic gọi `talk` → cùng đường với chạm Orb.
- Nav/Menu: ô "Nghe nhạc", icon, `screen-fade.slint`.
- `hub-core` (`view.rs`): `tick` nhận thêm cờ "đang phát nhạc". Khi `Screen::Music` đang hiện và nhạc đang phát: không về Màn trung tâm sau 60 s, không vào Ambient. Tạm dừng / hết hàng đợi thì luật cũ chạy lại, tính từ lần chạm cuối.
- `src/ui/bridge/music.rs`:
  - `apply_music`; callback → `UserInput::Music(MusicInput)` (thêm trong `hub-core`, xử lý trong `features::music`). `minimize` → `UserInput::Focus`/điều hướng về `BackNav.origin` theo cách các màn khác đang làm.
  - `slint::Timer` ~30 Hz đọc `watch<PlaybackClock>` → `MusicClock`. Clock chỉ cập nhật ~10 Hz, nên vị trí ghi ra là `position + (now − at)` khi `playing`, giữ nguyên khi tạm dừng; đổi `generation` thì dùng giá trị mới ngay. Chỉ chạy khi màn Nhạc đang hiện.
- Demo fixture cho màn: có/không lyrics, đang phát/tạm dừng/đang tải, tên bài dài.

## Nghiệm thu

- [ ] `every_hub_core_screen_round_trips_through_slint` qua.
- [ ] Qua `run()`: `UserInput::Music(PlayPause)` → `MusicCommand::Pause`/`Resume`; `Seek` → `MusicCommand::Seek`.
- [ ] Qua `run()`: đang phát ở màn Nhạc, 10 phút không chạm → vẫn ở màn Nhạc; tạm dừng rồi 60 s không chạm → về Màn trung tâm.
- [ ] Demo trên Mac: màn phủ kín (không thanh trạng thái, không cột trái) ở 1280×600, 1024×600, 800×480 và một cửa sổ dọc; không có chữ hay nút bị cắt.
- [ ] Chrome tự ẩn sau 6 s khi đang phát, không ẩn khi tạm dừng; chạm đầu tiên chỉ hiện chrome.
- [ ] Wake word khi đang ở màn: phụ đề Voice và dải sáng hiện; overlay báo hẹn giờ hiện đè lên màn.
- [ ] Vuốt xuống, vuốt phải, nút thu nhỏ đều rời màn; nhạc vẫn phát.
- [ ] Rời màn Nhạc → timer 30 Hz dừng.
