# Spec: Nghe nhạc (YouTube Music, không đăng nhập)

Status: ready-for-agent

## Mục tiêu

Hub phát nhạc từ YouTube Music bằng giọng nói và chạm. Không cần tài khoản. Trong lúc phát, màn Đang phát có **lyrics chạy theo bài**, **nền động** lấy từ ảnh bìa, và **theme** chọn được.

Xong spec này thì:

- "Hey Jarvis, mở bài Nơi này có anh" → tìm, phát, mở màn Đang phát; "tạm dừng", "bài tiếp", "bài trước" chạy được.
- Hàng đợi tự nối tiếp bằng radio của bài đầu ("up next").
- Lyrics có đồng bộ (theo dòng hoặc theo chữ) hiện kiểu karaoke; bài chỉ có lời thường thì hiện lời tĩnh; không có thì hiện ảnh bìa lớn.
- Màn Đang phát phủ toàn màn hình (ADR 0017); nền động và màu nhấn đổi theo ảnh bìa, chuyển mượt giữa hai bài, giữ ≥ 30 fps trên Fujitsu Q5010.
- Đăng nhập **chưa làm**, nhưng thêm sau không phải đổi interface của hub-core (xem §8).

Tham khảo: `reference/ytm-rs-main` (ghi chú khám phá trong hội thoại 2026-11-30). Chỉ lấy đường ẩn danh của nó.

## 1. Quyết định cần chốt trước khi code

1. **ytm-rs chỉ để tham khảo** (đã chốt 2026-11-30). Hub tự viết code; mọi chỗ ghi "theo ytm-rs" nghĩa là theo cách làm (hình dạng request InnerTube, itag, chiến lược buffer), không chép hoặc dịch sát code của nó (ytm-rs là GPL-3.0). `reference/` không được commit vào repo, nên mọi hằng số và quy tắc agent cần (profile client, `params` tìm kiếm, cách suy host dự phòng…) được ghi thẳng trong ticket; ticket không bắt mở ytm-rs.
2. **Crate thứ tư** `crates/music`: đã chốt ở [ADR 0016](../../docs/adr/0016-music-crate.md) (sửa ADR 0001).
3. **Nhạc và wake word khi không có AEC** (ADR 0005). Loa phát nhạc làm wake word khó nghe và STT thu cả nhạc. Spec chọn: giảm nhạc khi nghe, xem §6. Phải đo trên máy thật trước khi chốt mức giảm ([ticket 15](issues/15-device-measurements.md)).

## 2. Phạm vi

**Có:** tìm bài/album/playlist/nghệ sĩ; phát, tạm dừng, tiếp, trước, tua; hàng đợi + radio; lyrics LRCLib + lời thường của YouTube Music; nền động từ ảnh bìa; màu nhấn từ ảnh bìa; 4 theme dựng sẵn; giảm nhạc khi trò chuyện; chuẩn hoá âm lượng theo `loudnessDb`.

**Chưa có:** đăng nhập, thư viện cá nhân, tải về, video nhạc, ảnh bìa động dạng video (Apple Music clip: cần giải mã H.264 trên CPU, quá nặng cho Q5010), gapless/crossfade, cast/AirPlay, EQ.

**Không lấy từ ytm-rs:** `webmusic.rs`, `jsc.rs`, `ytdlp.rs`, `node.rs`, Safari HLS, nguồn Better Lyrics (cần token Cloudflare Turnstile qua webview), shader Kawarp (ADR 0003 cấm blur toàn màn trên GPU tích hợp).

## 3. Bố cục module

```
voice-client ← hub-core ← apps/hub
music        ←─┘   ↑         │
  └──────────────── PcmOut ──┘   (main.rs nối dây, như voice-client)
```

| Module | Nằm ở | Trách nhiệm | Vì sao ở đây |
|---|---|---|---|
| `music` (crate mới) | `crates/music` | YouTube Music ẩn danh: catalog, chọn luồng, tải, giải mã → PCM | Thuần Rust + HTTP, test được trên Mac; tách để hub-core không biết tới itag, container, codec |
| ↳ feature `player` | `crates/music` | Player: buffer, giải mã, `PcmOut` (Symphonia, libopus, rubato, rtrb) | Tắt khi hub-core dùng crate, để hub-core không build thư viện giải mã |
| `features::music` | `hub-core` | Hàng đợi, tool giọng nói, lyrics, ảnh bìa → palette, theme, giảm nhạc | Luật nghiệp vụ, test qua interface của hub-core |
| mixer + màn | `apps/hub` | Trộn PCM nhạc với TTS/chuông; màn Slint | Thiết bị âm thanh và UI |

**Feature `player`** (mặc định bật). Không có nó, crate chỉ còn `Catalog` (reqwest, serde_json: hub-core đã có sẵn) và các kiểu dữ liệu, kể cả `MusicCommand`/`MusicEvent`/`PlaybackClock`. `hub-core` khai báo `music = { path = "../music", default-features = false }`; `apps/hub` bật `player`. Nhờ vậy `cargo test -p hub-core` không build Symphonia hay libopus (ADR 0001).

**Phương án đã bỏ:**

- *Hub-core phụ thuộc cả crate `music`:* kéo libopus (thư viện C) và Symphonia vào hub-core, đúng điều ADR 0001 cấm.
- *Crate kiểu riêng `music-types`:* thêm crate thứ năm chỉ để chứa kiểu; feature `player` làm cùng việc mà không thêm crate.
- *Đặt luôn trong hub-core:* hub-core sẽ kéo theo Symphonia, Opus, buffer đa luồng; mọi test hub-core build chậm hơn, và ranh giới "hub-core không giải mã âm thanh" mất.
- *Đặt trong `apps/hub/src/audio`:* phần lớn không cần phần cứng, đặt ở app thì mất test trên Mac và vi phạm nguyên tắc §1 của codebase.md.
- *Tách hai crate `ytmusic` + `player`:* resolver và player đổi cùng nhau (URL hết hạn → player phải hỏi lại resolver), hai crate làm lộ seam đó ra ngoài. Giữ một crate, seam nằm bên trong.

## 4. `crates/music`: interface

Hai cửa: **`Catalog`** (hỏi/đáp, async) và **`spawn`** (máy phát chạy nền, nói qua kênh, giống `voice-client`).

```rust
// ---- Catalog: tìm và mở
pub struct Catalog;
impl Catalog {
    pub fn new(http: reqwest::Client, cache_dir: PathBuf) -> Self;
    pub async fn search(&self, query: &str, kind: SearchKind) -> Result<Vec<Item>, CatalogError>;
    /// Album, playlist, nghệ sĩ, trang chủ, bảng xếp hạng: một hàm cho mọi trang.
    pub async fn open(&self, target: &Target) -> Result<Page, CatalogError>;
    /// "Up next" của một bài: hàng đợi radio.
    pub async fn radio(&self, seed: &TrackId) -> Result<Vec<Track>, CatalogError>;
    /// Lời thường từ tab Lyrics của YouTube Music (không đồng bộ).
    pub async fn lyrics_text(&self, id: &TrackId) -> Result<Option<String>, CatalogError>;
}

pub enum SearchKind { Songs, Albums, Playlists, Artists, All }
pub enum Target { Album(String), Playlist(String), Artist(String), Home, Charts }
pub struct Track { pub id: TrackId, pub title: String, pub artists: Vec<String>,
                   pub album: Option<String>, pub duration: Option<Duration>, pub cover_url: Option<String> }
pub enum Item { Track(Track), Album(Card), Playlist(Card), Artist(Card) }
pub struct Page { pub title: String, pub items: Vec<Item>, pub continuation: Option<String> }
pub enum CatalogError { Offline, Unavailable /* vùng không có YTM */, Api(String) }

// ---- Player: phát (feature `player`)
pub fn spawn(rt: tokio::runtime::Handle, catalog: Arc<Catalog>) -> MusicIo;
/// Máy không có loa (`audio::disabled()`): không tải, không giải mã; mọi `Play` trả `Failed { NoOutput }`.
pub fn disabled() -> MusicIo;

/// Định dạng cố định của `PcmOut`: mixer tự resample sang rate của thiết bị (như TTS 24 kHz).
pub const PCM_RATE: u32 = 48_000;   // mono, f32
pub struct MusicIo {
    pub commands: mpsc::Sender<MusicCommand>,
    pub events: mpsc::Receiver<MusicEvent>,
    pub clock: watch::Receiver<PlaybackClock>,   // vị trí phát, cho lyrics
    pub pcm: PcmOut,                             // audio thread kéo mẫu từ đây
}

pub enum MusicCommand {
    Play { generation: u64, track: TrackId, at: Duration },
    Preload { track: TrackId },   // tải sẵn ~10 s đầu bài kế
    Pause, Resume, Seek(Duration), Stop,
}
pub enum MusicEvent {
    Started { generation: u64, duration: Duration },
    Buffering { generation: u64, on: bool },
    Ended { generation: u64 },
    Failed { generation: u64, reason: PlayFailure },
}
pub enum PlayFailure { NotPlayable(String) /* playabilityStatus.reason */, NeedsAccount, Network, NoOutput }
/// Vị trí tại thời điểm `at`. Người đọc tự ngoại suy: đang phát thì `position + (now − at)`.
pub struct PlaybackClock { pub generation: u64, pub position: Duration, pub at: Instant, pub playing: bool }

/// Đầu đọc lock-free (ring `rtrb`, 48 kHz mono). Hết mẫu → trả 0 (im lặng), không chặn, không cấp phát.
pub struct PcmOut;
impl PcmOut { pub fn pull(&mut self, out: &mut [f32]) -> usize; }
```

**`PcmOut` bỏ mẫu cũ ngay ở phía đọc.** Ring giữ ~0,5 s và phía ghi của `rtrb` không xoá được mẫu đã đẩy, nên `PcmOut` chia với player hai atomic:

- `paused`: `pull` trả im lặng và không lấy mẫu khỏi ring.
- `epoch`: `Pause` không đổi epoch; `Play`, `Seek`, `Stop` tăng epoch. Thứ tự phía player: dừng thread giải mã cũ → tăng `epoch` → chờ `pull` báo đã thấy epoch mới (`acked_epoch`) → mới đẩy mẫu mới. Phía `pull`: kiểm epoch **trước** cờ `paused` (để `Seek` lúc đang tạm dừng không bị treo), thấy epoch đổi thì bỏ hết mẫu đang có trong ring, ghi `acked_epoch`. Phía đọc không bao giờ chờ; phía ghi chờ tối đa một lượt kéo của audio worker (~5 ms).

**Bất biến:**

1. Sự kiện và `clock` mang `generation` của lệnh `Play`; hub-core bỏ mọi thứ của generation cũ. Lệnh `Play` mới huỷ bài đang tải.
2. Mỗi `Play` kết thúc bằng đúng một `Ended` hoặc `Failed`, trừ khi bị `Play`/`Stop` sau thay thế.
3. `PcmOut::pull` không bao giờ chặn audio callback; thiếu dữ liệu thì phát im lặng và player gửi `Buffering { on: true }`.
4. Âm lượng đã chuẩn hoá theo `loudnessDb` trước khi vào `PcmOut`; mixer không cần biết.
5. `Catalog` không giữ trạng thái người dùng; chỉ cache client version + visitor ID (24 giờ, trên đĩa).
6. Sau `Pause`, `Seek`, `Stop` hoặc `Play` mới, loa phát tối đa ~50 ms âm thanh cũ (ring 2048 mẫu của audio worker), không phát phần còn trong `PcmOut`.

**Giấu bên trong** (theo cách làm của ytm-rs, viết lại):

| Submodule | Làm gì | Ứng với ytm-rs |
|---|---|---|
| `innertube/api.rs` | POST `music.youtube.com/youtubei/v1/*` client `WEB_REMIX`; đọc client version + visitor ID từ trang chủ; cookie consent; retry 403 ẩn danh 3 lần | `ytmapi.rs` (bỏ toàn bộ phần session) |
| `innertube/parse/` | JSON renderer → `Item`/`Page`/`Track`; chia theo trang (search, album, playlist, artist, home, radio) | `ytm.rs` phần đọc |
| `resolve.rs` | Chuỗi chọn luồng (xem dưới); itag 251 → 140 (không dùng 139/233: HE-AAC cần SBR, Symphonia 0.5 chỉ giải AAC-LC); `loudnessDb` | `innertube.rs` + `backend::resolve` rút gọn |
| `buffer.rs` | Block 64 KiB đầu + 256 KiB, 4 worker Range, ưu tiên block reader đang chờ, retry 6 lần, stall 20 s, làm mới URL khi 403 (≤ 2 lần), host googlevideo thứ hai | `stream.rs` |
| `decode/` | WebM/Opus (Symphonia `MkvReader` + `opus`), MP4/AAC (Symphonia, cắt `elst`), HLS AAC (ADTS) | `opus.rs`, `stream::decoder`, `hls.rs` phần `HlsSource` |
| `output.rs` | Resample (rubato) + downmix về 48 kHz mono, gain loudness, ring, `epoch`/`paused` | mới |

Chuỗi chọn luồng (không đăng nhập):

```
VisionOS /player ── OK ──► file (Opus 251 / AAC 140)
   │ lỗi khác "cần tài khoản" → visitor ID mới, thử lại 1 lần
   │ "không khả dụng"        → iOS Producer (AAC; bài Made for Kids)
   │ LOGIN_REQUIRED/Premium  → Failed(NeedsAccount)
file bị từ chối sau 1 MiB (403 sau khi làm mới) → VisionOS HLS (itag 234) cho bài này và cả phiên
```

**Seam bên trong:** `resolve` sau trait `Resolver` (adapter YouTube + adapter giả trỏ tới server HTTP cục bộ trong test). Đây là seam thật: player test được với file Opus/AAC mẫu mà không gọi YouTube.

**Phụ thuộc:** luôn có `reqwest`, `serde_json`, `tokio`. Chỉ khi bật `player`: `symphonia` (`mkv`, `isomp4`, `aac`), `opus` (libopus, Hub đã dùng), `rubato`, `rtrb`, `bytes`.

Giải mã chạy trên một `std::thread` riêng cho mỗi bài (đọc `Reader` chặn trong lúc chờ tải), không dùng `spawn_blocking`.

## 5. `hub-core::features::music`

Theo khuôn [adding-a-feature.md](../../docs/adding-a-feature.md): `Screen::Music`, một hàng registry, tiền tố tool `hub_music_`, job `music:`.

```
features/music/
  mod.rs       # JOB_PREFIX = "music:", re-export
  feature.rs   # điều phối: tool, job, MusicEvent, chuyển trạng thái hội thoại → Vec<Effect>
  queue.rs     # luật thuần: hàng đợi, generation, tiếp/trước, nối radio
  lyrics.rs    # luật thuần: parse LRC, chọn nguồn, cursor(lyrics, position)
  art.rs       # luật thuần: ảnh bìa → palette + nền 64×64 đã làm mờ
  theme.rs     # theme dựng sẵn (dữ liệu)
  store.rs     # cache lyrics, cache palette
  tools.rs
  tests.rs     # (+ queue_tests.rs, lyrics_tests.rs, art_tests.rs)
```

### Port và kênh mới

```rust
pub struct Ports { /* … */ pub music: Arc<dyn MusicCatalog>, pub lyrics: Arc<dyn LyricsSource> }
pub struct Io    { /* … */ pub music_tx: mpsc::Sender<MusicCommand>, pub music_rx: mpsc::Receiver<MusicEvent> }
pub(crate) enum Effect { /* … */ Music(MusicCommand) }   // runtime/effects.rs gửi qua Io.music_tx

// `BoxFuture<'_, T>` dưới đây là viết tắt; code viết dạng đầy đủ
// `Pin<Box<dyn Future<Output = T> + Send + '_>>` như các port hiện có.

pub trait MusicCatalog: Send + Sync {        // adapter: sources/ytmusic.rs bọc music::Catalog; fake trong tests/support
    fn search(&self, q: String, kind: SearchKind) -> BoxFuture<'_, anyhow::Result<Vec<Item>>>;
    fn open(&self, t: Target) -> BoxFuture<'_, anyhow::Result<Page>>;
    fn radio(&self, seed: TrackId) -> BoxFuture<'_, anyhow::Result<Vec<Track>>>;
    fn lyrics_text(&self, id: TrackId) -> BoxFuture<'_, anyhow::Result<Option<String>>>;
}
pub trait LyricsSource: Send + Sync {        // adapter: sources/lrclib.rs; fake
    fn synced(&self, q: LyricsQuery) -> BoxFuture<'_, anyhow::Result<Option<String>>>;  // LRC thô
}
```

Ảnh bìa dùng lại `ImageFetcher` hiện có. Đổi kiểu dữ liệu nhạc trong hub-core dùng thẳng kiểu của crate `music` (như hub-core dùng `voice_client::ToolCall`).

### Luật

- **`queue.rs`**: `Queue { items, index, generation, origin }`. `play_now(tracks, start)`, `next()`, `previous(position)` (> 3 s thì về đầu bài), `on_ended()`, `needs_radio()` (còn ≤ 2 bài và nguồn là bài lẻ → nạp radio), `preload_target()`. Mỗi lần đổi bài tăng `generation`.
- **`lyrics.rs`**:
  - `parse_lrc(text, duration) -> Lyrics { sync: Word | Line | None, lines: Vec<Line { start, dur, text, words }> }`: hỗ trợ `[mm:ss.xx]` và word-sync `<mm:ss.xx>` (Enhanced LRC); chèn dòng "♪" cho khoảng lặng > 5 s.
  - `choose(synced, plain) -> Option<Lyrics>`: LRCLib có đồng bộ > lời thường YouTube > không có.
  - `cursor(&Lyrics, position) -> Cursor { line, word, word_progress }`: hàm thuần; `word` là chỉ số chữ đang hát (chữ trước nó sáng hẳn), `word_progress` 0..=1 trong chữ đó. Hiển thị trước 150 ms (word) / 115 ms (line). **Bridge gọi hàm này ~30 Hz**, với vị trí ngoại suy từ `PlaybackClock` (`position + (now − at)` khi `playing`); hub-core không tick nhanh.
  - Truy vấn LRCLib theo tên bài đã bỏ "(Official Video)", "feat." và chỉ lấy nghệ sĩ đầu. Gọi `GET /api/get` có `duration` trước (LRCLib tự khớp thời lượng); không có thì `GET /api/search` và chỉ nhận kết quả lệch ≤ 3 s so với thời lượng.
- **`art.rs`**: `analyse(image) -> Art { accent, accent_on_dark, backdrop_png_64 }`. Thu về 64×64, chọn màu nhấn theo nhóm hue chiếm ≥ 1,5 % ảnh (bỏ điểm lẻ), ảnh xám giữ palette xám, kéo vùng tối về màu nhấn ~45 %, rồi box-blur. Chạy **một lần mỗi bài** trên CPU; kết quả cache theo URL ảnh.
- **`theme.rs`**: theme là **dữ liệu**, không có code rẽ nhánh theo id (nguyên tắc của `preset.rs` trong ytm-rs).

```rust
pub struct MusicTheme { pub id: &'static str, pub name: &'static str,
    pub background: Background,   // Aurora | CoverMotion | CoverStill | Solid
    pub accent: AccentFrom,       // Cover | Aurora
    pub lyrics: LyricsStyle,      // Karaoke | Line
    pub motion: f32,              // tốc độ nền động, 0 = đứng yên
    pub dim: f32 }                // làm tối nền để chữ đọc được
```

| id | Nền | Màu nhấn | Lyrics | Ghi chú |
|---|---|---|---|---|
| `cover-motion` (mặc định) | ảnh bìa mờ, chuyển động chậm | từ ảnh bìa | karaoke | |
| `cover-still` | ảnh bìa mờ, đứng yên | từ ảnh bìa | karaoke | tiết kiệm GPU |
| `aurora` | ảnh nền Aurora của Hub | Aurora | theo dòng | hợp với các màn khác |
| `minimal` | màu tối đặc | từ ảnh bìa | theo dòng, chữ lớn | đọc từ xa |

### Tool giọng nói

| Tool | Tham số | Làm gì |
|---|---|---|
| `hub_music_play` | `query`, `kind?` (song/album/playlist/artist) | Tìm, lấy kết quả đầu, phát, mở màn Đang phát |
| `hub_music_control` | `action`: pause/resume/next/previous/stop, `seek_seconds?` | Điều khiển |
| `hub_music_queue_add` | `query` | Thêm vào sau bài hiện tại |
| `hub_music_theme` | `theme` | Đổi theme |
| `hub_music_now` | — | Trả bài đang phát (để trợ lý trả lời "bài gì đây?") |

`hub_music_play` dùng `Effect::Spawn` với job `music:search`; job xong mới `Reply`. Tìm không thấy → reply lỗi để trợ lý nói lại.

### Dữ liệu (migration mới)

- `music_lyrics(track_id, source, lrc, fetched_at)`: cache 30 ngày; "không có" cũng cache 7 ngày để không hỏi lại.
- `music_art(cover_url, accent, backdrop_png)`: cache, giữ 200 mục gần nhất.
- `config.toml` `[music]`: `theme`, `duck_listening`, `duck_speaking`.

Hàng đợi không lưu: khởi động lại thì trống.

Hai bảng trên chỉ là cache dữ liệu công khai, không phải dữ liệu người dùng, nên không thêm `DataKind` ở Setting "Xoá dữ liệu"; cache tự hết hạn.

### Present

`present/music.rs` → `MusicView { now: Option<NowPlaying>, state, progress_label, queue, lyrics: LyricsView, theme: ThemeView, art_serial }`. `LyricsView` mang dòng + chữ kèm `start_ms`/`dur_ms` để Slint tô màu; `ThemeView` mang màu đã tính và ảnh nền 64×64.

## 6. Trộn với giọng nói

Luật nằm trong `features::music::feature.rs`, chạy khi `conversation` đổi trạng thái; mixer chỉ đổi gain có ramp.

| Hội thoại | Nhạc | Lệnh |
|---|---|---|
| Idle | 100 % | `AudioCommand::MusicGain(1.0)` |
| Listening (sau wake word / chạm Orb) | `duck_listening`, mặc định 0,1 | `MusicGain(0.1)` |
| Thinking / Speaking | `duck_speaking`, mặc định 0,25 | `MusicGain(0.25)` |
| Báo hẹn giờ / Reminder | 0,1 | |
| Người dùng nói "tạm dừng" | `MusicCommand::Pause` | |

Thêm vào `AudioCommand`: `MusicGain(f32)`. `apps/hub/audio/mixer.rs` thêm kênh nhạc: kéo từ `PcmOut` (48 kHz mono), resample sang rate thiết bị nếu khác 48 kHz (như TTS), nhân gain có ramp (giảm trong 150 ms, tăng lại trong 600 ms), trộn với TTS và chuông, rồi nhân `volume` chung. Năng lượng nhạc **không** tính vào `Levels.tts` (Orb không nhảy theo nhạc).

**Rủi ro (ADR 0005, không có AEC):** wake word phải nghe được "Hey Jarvis" **trước** khi nhạc được giảm. Nếu nhạc lớn thì wake word trượt. Cần đo trên Q5010: tỉ lệ nhận wake word theo âm lượng nhạc. Phương án dự phòng: giới hạn âm lượng nhạc tối đa, và luôn còn chạm Orb.

## 7. Giao diện (`apps/hub`)

- `ui/contract/music.slint`: `MusicData` (bài, trạng thái, hàng đợi, lyrics, theme, callback `play-pause`, `next`, `previous`, `seek(float)`, `play-item(key)`), và `MusicClock` (tần số cao, như `VoiceLevels`): `position-ms`, `duration-ms`, `line`, `word`, `word-progress`.
- `ui/screens/music.slint`: màn Đang phát, **toàn màn** (§7.1, ADR 0017). Ngang: ảnh bìa + tên + điều khiển bên trái, lyrics bên phải. Không lyrics: ảnh bìa lớn ở giữa.
- `ui/screens/music-browse.slint`: kết quả tìm, hàng đợi, kệ trang chủ/bảng xếp hạng (chạm để phát).
- `ui/components/music/`:
  - `backdrop.slint`: **nền động**, xem §7.1.
  - `lyrics.slint`: danh sách dòng. Dòng đang hát phóng 0,95 → 1 và sáng; dòng khác mờ. **Karaoke**: mỗi chữ có bản sáng chồng lên bản mờ, cắt theo `word-progress`. Cuộn: đổi `viewport-y` có `animate` easing 750 ms.
  - `transport.slint`, `progress.slint`: điều khiển và thanh tiến độ (Slint nội suy giữa hai lần cập nhật).
- `src/ui/bridge/music.rs`: `apply_music`; một `slint::Timer` ~30 Hz đọc `watch<PlaybackClock>`, ngoại suy vị trí, gọi `hub_core::music::cursor(...)`, ghi `MusicClock`. Bridge không có luật nào khác.
- `src/main.rs`: mở audio trước. Có thiết bị → `music::spawn(...)` và chuyển `pcm` vào audio; `audio::disabled()` → `music::disabled()`. `commands`/`events` vào `Io`, `clock` vào bridge.

Theme đổi màu nhấn chỉ trong màn nhạc (`MusicData.theme.accent`); token `Theme` chung không đổi.

### 7.1 Màn Đang phát toàn màn

Quyết định nền: [ADR 0017](../../docs/adr/0017-full-screen-now-playing.md). Màn phủ hết màn hình như một tấm tranh động nhìn từ xa; không thanh trạng thái, không cột trái (thanh điều hướng + ô Voice).

**Vào và ra**

| | Cách |
|---|---|
| Vào | `hub_music_play` xong; chạm bài đang phát ở màn duyệt; chạm ô "Nghe nhạc" ở Menu khi đang có bài |
| Ra | Nút thu nhỏ (chevron xuống) góc trên trái; vuốt xuống; vuốt phải (về `BackNav.origin` như màn tính năng khác); nói "mở …" một màn khác |
| Ra màn duyệt | Nút hàng đợi góc trên phải → `music-browse` |

**Giữ màn khi đang phát** (hub-core, `view.rs`): `tick` hiện đưa màn tính năng về Màn trung tâm sau 60 s không chạm và vào Ambient theo cài đặt. Khi `Screen::Music` đang hiện và nhạc đang phát, cả hai luật này bỏ qua. Tạm dừng hoặc hết hàng đợi thì luật cũ chạy lại, tính từ lần chạm cuối.

**Các lớp, từ dưới lên** (tối đa 4 lớp phủ toàn màn; thêm 2 trong 800 ms crossfade, ADR 0017):

1. Hai lớp ảnh nền: `Image` dùng chung ảnh 64×64 của `ThemeView`, phóng lên khoảng 1,6 lần đường chéo màn, nội suy tuyến tính nên mờ sẵn. Lớp A xoay thuận chiều, chu kỳ 90 s, đồng thời zoom 1,0 ↔ 1,15 chu kỳ 37 s. Lớp B xoay ngược chiều, chu kỳ 70 s, lệch tâm khoảng 12 % và trôi theo vòng elip chu kỳ 53 s, opacity 0,6. Chu kỳ là số nguyên tố cùng nhau để hai lớp không lặp lại khớp nhau. Mọi chu kỳ chia cho `theme.motion`.
2. Vầng sáng: một `@radial-gradient` màu `accent`, alpha 0,35 ở tâm về 0 ở rìa, đường kính khoảng 0,8 chiều rộng, trôi chậm giữa góc trên trái và giữa màn (chu kỳ 41 s).
3. Tối + vignette: gradient phủ đậm theo `theme.dim`, đậm thêm ở cạnh trái (sau ảnh bìa) và ở đáy (sau thanh tiến độ).
4. Nội dung và chrome (bên dưới).

Overlay của Shell vẫn nằm trên cùng: báo hẹn giờ/Reminder, phụ đề Voice, thanh âm lượng, thẻ nổi.

**Chuyển động chỉ chạy khi cần.** Góc xoay, độ dịch, zoom tính thẳng từ `animation-tick()` (không dùng `animate` lặp vô hạn), và chỉ khi `playing && màn đang hiện && motion > 0`. Ngoài điều kiện đó, biểu thức không đọc `animation-tick()`, các lớp giữ nguyên góc hiện tại (cộng dồn qua một `offset`), và Slint không vẽ lại. Tạm dừng thì nền đứng yên tại chỗ, không giật về góc 0.

**Bố cục** (đơn vị `u`, canvas `cw × ch`, lề `Theme.pad`):

- **Có lyrics** (`cw ≥ 1,3 ch`): cột trái rộng 0,40 cw, căn giữa theo chiều dọc: ảnh bìa vuông cạnh `min(0,52 ch, 0,30 cw)`, bo `radius-lg`, đổ bóng; dưới là tên bài (`type-title`, một dòng, cuộn chữ nếu dài), nghệ sĩ (`type-body`, opacity 0,7), thanh tiến độ, hàng điều khiển. Cột phải từ 0,44 cw tới mép phải trừ `pad`: lyrics; dòng đang hát đứng ở khoảng 1/3 chiều cao.
- **Không lyrics:** ảnh bìa giữa màn, cạnh `min(0,62 ch, 0,40 cw)`; tên, nghệ sĩ, tiến độ, điều khiển xếp dưới, căn giữa.
- **Màn hẹp/dọc** (`cw < 1,3 ch`): xếp dọc, ảnh bìa nhỏ + tên ở trên, lyrics ở dưới, điều khiển ở đáy.
- Lyrics không dùng mask: độ mờ mỗi dòng theo khoảng cách tới dòng đang hát (0 → 1; ±1 → 0,55; ±2 → 0,35; xa hơn → 0,2), nên mép trên/dưới tự nhạt dần trên nền chuyển động.

**Ảnh bìa có chuyển động riêng**

- Đang phát: tỉ lệ 1,0, bóng đậm. Tạm dừng: thu về 0,88, bóng nhạt, trong 400 ms ease-out (như tay đặt đĩa xuống).
- Đổi bài: ảnh cũ mờ đi và thu 0,96 trong 250 ms; ảnh mới phóng 0,94 → 1,0 và hiện dần trong 350 ms. Nền crossfade 800 ms (ticket 12) chạy cùng lúc.
- Đang tải (`Buffering`): vòng tiến độ mảnh quanh nút phát, không che ảnh bìa.

**Chrome tự ẩn**

- Chrome gồm: nút thu nhỏ (trên trái), giờ hiện tại (trên phải, `type-caption`), nút hàng đợi và nút theme (trên phải), nút mic (cạnh hàng điều khiển; giống chạm Orb), hàng điều khiển (trước / phát-tạm dừng / tiếp) và thanh tiến độ có nhãn thời gian.
- Sau 6 s không chạm: chrome mờ đi trong 600 ms, chỉ còn ảnh bìa, tên, lyrics và một vạch tiến độ mảnh (2 u) ở đáy màn. Chạm bất kỳ đâu: chrome hiện lại trong 200 ms; chạm đầu tiên này không kích hoạt nút bên dưới.
- Đang tạm dừng: chrome không tự ẩn.
- Mọi nút ≥ 56 u vùng chạm, có phản hồi `anim-tap`.

**Voice khi toàn màn**

- Wake word và chạm nút mic vẫn mở hội thoại như thường; nhạc giảm theo §6.
- Không có ô Voice ở cột trái, nên trong hội thoại: phụ đề Voice nổi ở góc dưới trái như các màn khác, và viền dưới màn có một dải sáng mảnh màu trạng thái Voice (nghe / nghĩ / nói). Dải này thay cho Orb, không thêm lớp toàn màn.
- Overlay báo hẹn giờ/Reminder hiện đè như ở mọi màn.

**Theme** (§5) áp vào màn này: `cover-motion` dùng đủ 4 lớp; `cover-still` bỏ chuyển động (lớp 1 đứng yên, không vầng sáng trôi); `aurora` thay lớp 1–2 bằng ảnh nền Aurora; `minimal` chỉ còn màu tối đặc và lyrics chữ lớn.

## 8. Đăng nhập sau này

Không đổi interface của hub-core, chỉ thêm:

- `music::Catalog::sign_in(Credentials)` / `sign_out()`. Bên trong: `innertube/api.rs` ký request (`SAPISIDHASH`) và rotate cookie như ytm-rs khi có cookie; `resolve.rs` thêm nhánh cho bài `NeedsAccount`.
- `Target::Library(..)` cho thư viện cá nhân. Nếu đi đường OAuth thiết bị + YouTube Data API v3 thì đó là một adapter `MusicCatalog` thứ hai cho riêng thư viện.
- Setup web: trang nhập cookie / mã thiết bị.

Lúc đó `PlayFailure::NeedsAccount` mới có hướng xử lý; hiện tại UI hiện "Bài này cần đăng nhập" và bỏ qua sang bài kế.

## 9. Test

| Tầng | Cách test |
|---|---|
| `music::innertube::parse` | Fixture JSON thật (ghi một lần từ API) trong `crates/music/tests/fixtures/` |
| `music` buffer + decode | Server HTTP cục bộ phục vụ file Opus/AAC mẫu nhỏ; kiểm số mẫu, seek, 403 → làm mới URL, host chết → host thứ hai, drop reader → dừng tải |
| `music` player | `Resolver` giả; kiểm thứ tự sự kiện, generation, `Buffering` khi tắc |
| `music` live | `#[ignore]`: tìm + phát 5 s một bài thật. Chạy tay khi YouTube đổi API |
| `features::music` luật | Unit test `queue`, `lyrics` (LRC mẫu, Enhanced LRC, khoảng lặng, cursor), `art` (ảnh xám, ảnh có logo nhỏ, điểm lẻ) |
| `features::music` luồng | `crates/hub-core/tests/music.rs`: `ToolCall` → kiểm `MusicCommand`, `MusicEvent` → kiểm `UiState`; wake word → kiểm `MusicGain` |
| Slint | Demo fixture cho màn nhạc; đo fps `cover-motion` + karaoke trên Q5010 |

## 10. Ticket

Mỗi ticket một file trong [issues/](issues/). Sau ticket 08, nghe nhạc bằng giọng nói đã chạy được.

| # | Ticket | Chặn bởi |
|---|---|---|
| 01 | [Khung crate `music` + InnerTube API](issues/01-music-crate-innertube-api.md) | — |
| 02 | [Catalog: tìm, mở trang, radio, lời thường](issues/02-catalog-parse.md) | 01 |
| 03 | [Chọn luồng: VisionOS, iOS Producer, HLS](issues/03-resolve-stream.md) | 01 |
| 04 | [Buffer tải song song](issues/04-stream-buffer.md) | 01 |
| 05 | [Giải mã Opus/WebM, AAC/MP4, HLS AAC](issues/05-decoders.md) | 04 |
| 06 | [Player, `PcmOut`, `PlaybackClock`](issues/06-player.md) | 03, 05 |
| 07 | [Kênh nhạc trong mixer + nối dây](issues/07-mixer-wiring.md) | 06 |
| 08 | [`features::music`: hàng đợi, tool, giảm nhạc](issues/08-feature-music.md) | 02, 06 |
| 09 | [Lyrics: LRCLib, parse LRC, cursor, cache](issues/09-lyrics.md) | 08 |
| 10 | [Ảnh bìa → palette, theme](issues/10-art-themes.md) | 08 |
| 11 | [Màn Đang phát + bridge](issues/11-now-playing-screen.md) | 07, 08 |
| 12 | [Nền động từ ảnh bìa](issues/12-animated-backdrop.md) | 10, 11 |
| 13 | [Lyrics karaoke trên màn](issues/13-lyrics-ui.md) | 09, 11 |
| 14 | [Màn duyệt: kết quả, hàng đợi, trang chủ](issues/14-browse-screen.md) | 11 |
| 15 | [Đo trên Q5010](issues/15-device-measurements.md) | 12, 13 |

## 11. Câu hỏi mở

- Độ phủ lyrics đồng bộ cho nhạc Việt trên LRCLib chưa rõ. Nếu thấp: thêm Unison (`unison.betterlyrics.org`, GET không cần token) làm `LyricsSource` thứ hai sau khi kiểm điều khoản dùng.
- LRCLib yêu cầu client tự giới thiệu qua User-Agent: chọn chuỗi định danh của Hub.
- Loa Q5010 có stereo không. Spec downmix mono vì mixer hiện là mono.
- Client VisionOS là điểm phụ thuộc duy nhất cho phát nhạc ẩn danh. Cần người theo dõi thay đổi của yt-dlp (client `visionos`) để cập nhật.
- Giả làm client VisionOS/iOS để lấy luồng ẩn danh đi ngược điều khoản của YouTube. YouTube có thể chặn bất cứ lúc nào (không chỉ khi đổi API), và đây là lý do Hub không nên phân phối tính năng này rộng rãi khi chưa có đăng nhập chính thức.
