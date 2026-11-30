# 13 — Lyrics karaoke trên màn

Status: ready-for-agent
Blocked by: 09, 11
Spec: [../spec.md](../spec.md) §7 (`lyrics.slint`), §7.1 (bố cục toàn màn)

## Việc

- `MusicData` thêm `lyrics` (dòng: `key`, chữ, `start-ms`, `dur-ms`, cờ "♪") và `lyrics-style`. `MusicClock` thêm `line`, `word`, `word-progress` (khớp `Cursor { line, word, word_progress }`). Bridge lấy ba giá trị này từ `hub_core::music::cursor` trong timer 30 Hz, với vị trí đã ngoại suy.
- `ui/components/music/lyrics.slint`:
  - Dòng đang hát: phóng 0,95 → 1 trong 166 ms, chữ sáng. Dòng đã qua và dòng sắp tới: nhỏ hơn, độ mờ theo khoảng cách tới dòng đang hát (±1 → 0,55; ±2 → 0,35; xa hơn → 0,2). Không dùng mask: nền chuyển động phía sau nên mép trên/dưới nhạt dần nhờ chính độ mờ này (spec §7.1).
  - Chữ đặt trên nền động nên có bóng chữ nhẹ (hoặc lớp tối của ticket 12 đậm hơn sau cột lyrics) để đọc được ở mọi ảnh bìa.
  - `Karaoke` (đồng bộ theo chữ): mỗi chữ có bản sáng chồng lên bản mờ, bản sáng bị cắt theo `word-progress`. Chữ đã hát giữ sáng cho tới khi sang dòng mới, rồi mờ lại trong 0,5 s.
  - `Line` hoặc lyrics chỉ đồng bộ theo dòng: sáng cả dòng.
  - Cuộn: đặt `viewport-y` có `animate` 750 ms, easing `cubic-bezier(0.86, 0, 0.2, 1)`; dòng đang hát đứng ở khoảng 1/3 chiều cao.
  - Lời thường (`sync: None`): danh sách tĩnh, vuốt để cuộn.
  - Dòng "♪": ba chấm nhấp nháy theo nhịp.
- Bố cục màn (spec §7.1): có lyrics → cột phải từ 0,44 cw, dòng đang hát ở ~1/3 chiều cao; màn hẹp → lyrics dưới ảnh bìa; không có → giữ bố cục ticket 11. Khi chrome tự ẩn, lyrics vẫn hiện.

## Nghiệm thu

- [ ] Demo với LRC mẫu có Enhanced LRC: chữ sáng dần đúng nhịp, cuộn mượt khi sang dòng.
- [ ] Tua → lyrics nhảy đúng dòng ngay, không cuộn chậm qua từng dòng.
- [ ] Chữ tiếng Việt có dấu không bị cắt khi tô sáng một phần.
- [ ] Không có lyrics → không có vùng trống.
