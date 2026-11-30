# 07 — Kênh nhạc trong mixer + nối dây

Status: ready-for-agent
Blocked by: 06
Spec: [../spec.md](../spec.md) §6, §7

## Việc

- `hub-core/src/audio.rs`: thêm `AudioCommand::MusicGain(f32)`, giá trị 0..=1.
- `apps/hub/src/audio/mixer.rs`: thêm kênh nhạc.
  - Kéo mẫu từ `PcmOut` (48 kHz mono). Rate thiết bị khác 48 kHz thì resample bằng `resample::sinc`, theo đúng cách mixer đang làm với TTS 24 kHz.
  - Nhân gain có ramp tuyến tính. Thời lượng ramp tính theo hướng: giảm 150 ms, tăng 600 ms.
  - Trộn chung với TTS và chuông, rồi nhân `volume` chung, rồi clamp.
  - Nhạc **không** tính vào `level` (Orb không nhảy theo nhạc).
- `apps/hub/Cargo.toml`: `music = { path = "../../crates/music" }` (feature `player` mặc định bật).
- `audio::spawn` nhận `Option<PcmOut>` và chuyển vào audio worker.
- `main.rs`: gọi `music::spawn(...)` trên tokio runtime hiện có, đưa `pcm` vào `audio::spawn`. `audio::spawn` lỗi (máy không có loa, dùng `audio::disabled()`) → bỏ `MusicIo` vừa tạo, dùng `music::disabled()`. Kênh lệnh/sự kiện nối ở ticket 08.

## Nghiệm thu

- [ ] `mixer_tests`: có `music::pcm::ring` chứa mẫu hằng 0,5, gain 1,0 → ra 0,5 × volume; `MusicGain(0.1)` → sau 150 ms ra 0,05 × volume, giữa ramp ra giá trị trung gian.
- [ ] Nhạc + TTS cùng lúc không vượt [−1, 1]; `level` chỉ phản ánh TTS.
- [ ] `PcmOut` rỗng → mixer vẫn chạy, ra im lặng.
- [ ] Mixer ở 44,1 kHz: 1 s mẫu nhạc 48 kHz ra khoảng 44 100 mẫu (± độ trễ của resampler).
- [ ] `cargo tree -p hub-core` không có `symphonia`/`opus` (kiểm feature `player` không lọt vào hub-core).
- [ ] `cargo build -p hub` với cả `desktop` và `kiosk`.
