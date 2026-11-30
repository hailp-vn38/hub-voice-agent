---
status: accepted
---

# Crate thứ tư `music`: YouTube Music ẩn danh, từ catalog tới PCM

Tính năng nghe nhạc ([spec](../../.scratch/music/spec.md)) cần ba việc nặng: gọi InnerTube của YouTube Music, tải luồng âm thanh song song theo byte range, và giải mã Opus/WebM, AAC/MP4, HLS AAC. Ba việc này đổi cùng nhau: URL luồng hết hạn giữa chừng thì phần tải phải hỏi lại phần chọn luồng, và itag quyết định bộ giải mã. Chúng gom vào một crate mới `crates/music`. Crate này nói với `hub-core` qua kênh, giống `voice-client`.

Sửa ADR 0001: workspace thành bốn crate, phụ thuộc vẫn một chiều.

```
voice-client ← hub-core ← apps/hub
music        ←─┘            ↑
  └──────── PcmOut ─────────┘   (main.rs nối dây)
```

Interface của crate gồm hai cửa:

- `Catalog` (async): `search`, `open(Target)`, `radio`, `lyrics_text`.
- `spawn(...) -> MusicIo` (feature `player`): `mpsc` lệnh/sự kiện cho `hub-core`, `watch<PlaybackClock>` cho UI, `PcmOut` (ring lock-free, 48 kHz mono) cho audio thread.

`hub-core` gửi `MusicCommand::Play { generation, track, at }` và không biết itag, URL, container hay codec. `apps/hub` chỉ kéo mẫu từ `PcmOut`, resample sang rate thiết bị và trộn.

Phần player (Symphonia, libopus, rubato, rtrb) nằm sau feature `player`, mặc định bật. `hub-core` dùng `music` với `default-features = false`: chỉ có `Catalog` và các kiểu dữ liệu, nên `cargo test -p hub-core` không build thư viện giải mã. `apps/hub` bật `player`.

ytm-rs (`reference/ytm-rs-main`, GPL-3.0) chỉ để tham khảo cách làm. Code trong `music` tự viết, không chép hay dịch sát.

## Considered Options

- **Đặt trong `hub-core`**: bị loại vì kéo Symphonia, libopus và buffer đa luồng vào mọi lần `cargo test -p hub-core`, và phá quy tắc "hub-core không giải mã âm thanh".
- **Đặt trong `apps/hub/src/audio`**: bị loại vì phần lớn code không cần phần cứng. Đặt ở app thì mất test trên Mac.
- **`hub-core` phụ thuộc cả crate, không có feature**: bị loại vì libopus (thư viện C) và Symphonia đi vào hub-core, phá quy tắc của ADR 0001.
- **Crate kiểu riêng `music-types`**: bị loại vì feature `player` làm cùng việc mà không thêm crate thứ năm.
- **Hai crate `ytmusic` + `player`**: bị loại vì phần chọn luồng và phần tải đổi cùng nhau (làm mới URL khi gặp 403, chuyển sang HLS khi file bị cắt ở 1 MiB). Tách crate sẽ đẩy seam này ra ngoài làm interface công khai. Seam được giữ bên trong crate, dưới dạng trait `Resolver`, và nó có hai adapter: YouTube và server HTTP cục bộ trong test.

## Consequences

- `music` không phụ thuộc `hub-core`. Các kiểu `Track`, `TrackId`, `MusicCommand`, `MusicEvent` thuộc `music` và không nằm sau feature `player`; `hub-core` dùng thẳng, như cách nó dùng `voice_client::ToolCall`.
- Code thêm vào `music` mà cần thư viện giải mã hay âm thanh phải nằm sau `#[cfg(feature = "player")]`. Chạy `cargo build -p music --no-default-features` trước khi merge để giữ quy tắc này.
- `hub-core` thêm port `MusicCatalog`, có adapter `sources/ytmusic.rs` bọc `music::Catalog` và một fake trong test. `Io` thêm `music_tx`/`music_rx`, `Effect` thêm `Music(MusicCommand)`.
- `music` tự chạy task trên tokio `Handle` mà `main.rs` truyền vào, và tự giải mã trên thread riêng. `PcmOut::pull` không bao giờ chặn audio callback; khi `Pause`/`Seek`/`Play` mới, `PcmOut` bỏ mẫu cũ ngay ở phía đọc.
- Máy không có loa: `main.rs` dùng `music::disabled()`, mọi `Play` trả `Failed { NoOutput }`.
- Khi YouTube đổi API, sửa và test chỉ trong `crates/music`. Test gọi API thật đặt `#[ignore]`.
- Đăng nhập sau này thêm vào `Catalog` (`sign_in`) và vào phần chọn luồng bên trong crate. Interface phía `hub-core` không đổi.
