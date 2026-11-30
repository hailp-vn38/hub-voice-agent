# 09 — Lyrics: LRCLib, parse LRC, cursor, cache

Status: ready-for-agent
Blocked by: 08
Spec: [../spec.md](../spec.md) §5 (`lyrics.rs`)

## Việc

- Port `LyricsSource { synced(LyricsQuery) -> Option<String> }`; adapter `sources/lrclib.rs`; fake.
  - Gọi trước `GET https://lrclib.net/api/get?track_name=&artist_name=&duration=<giây>` (LRCLib tự khớp thời lượng; 404 là không có).
  - Không có thì `GET https://lrclib.net/api/search?track_name=&artist_name=`, chỉ nhận kết quả có thời lượng lệch ≤ 3 s so với bài.
  - Ưu tiên `syncedLyrics`, sau đó tới `plainLyrics`. User-Agent định danh Hub (chuỗi chốt ở spec §11).
- Tên tra cứu: bỏ "(Official Video)", "(MV)", "Artist - " ở đầu (khi trùng nghệ sĩ của bài), "(feat. …)"/"ft. …"; chỉ lấy nghệ sĩ đầu.
- `features/music/lyrics.rs` (thuần):
  - `parse_lrc(text, duration) -> Lyrics`: dòng `[mm:ss.xx]`, chữ `<mm:ss.xx>` (Enhanced LRC); bỏ thẻ siêu dữ liệu (`[ar:]`, `[ti:]`…); chèn dòng "♪" cho khoảng lặng > 5 s.
  - `parse_plain(text) -> Lyrics { sync: None }`.
  - `choose(synced, plain)`: LRCLib có đồng bộ > lời thường YouTube (`MusicCatalog::lyrics_text`) > không có.
  - `cursor(&Lyrics, position) -> Cursor { line, word, word_progress }`: `word` là chỉ số chữ đang hát trong dòng (chữ trước nó sáng hẳn), `word_progress` 0..=1. Hiển thị trước 150 ms (theo chữ) / 115 ms (theo dòng). Re-export `hub_core::music::cursor` cho bridge; `position` do bridge ngoại suy từ `PlaybackClock`.
- Khi `Started`: job `music:lyrics:<id>`. Cache SQLite `music_lyrics` (migration mới): có lời giữ 30 ngày, "không có" giữ 7 ngày.
- `UiState.music.lyrics`; `present` → `LyricsView` (dòng, chữ, `start_ms`, `dur_ms`, kiểu đồng bộ).

## Nghiệm thu

- [ ] Test `parse_lrc`: LRC dòng, Enhanced LRC, nhiều mốc giờ trên một dòng, khoảng lặng, dòng rỗng.
- [ ] Test `cursor`: trước dòng đầu, giữa chữ, đúng mốc, sau dòng cuối.
- [ ] Adapter LRCLib parse fixture JSON thật của `/api/get` và `/api/search`; `/api/get` 404 → gọi `/api/search`; kết quả search lệch 5 s thì bị loại.
- [ ] Qua `run()`: `Started` → job → `UiState` có lyrics; lần phát thứ hai cùng bài lấy từ cache, không gọi port.
