# 10 — Ảnh bìa → palette, theme

Status: ready-for-agent
Blocked by: 08
Spec: [../spec.md](../spec.md) §5 (`art.rs`, `theme.rs`)

## Việc

- Khi `Started`: tải ảnh bìa qua `ImageFetcher` hiện có (job `music:art:<url>`), rồi `art::analyse`.
- `features/music/art.rs` (thuần, crate `image` hub-core đã có). Quy tắc đủ dùng đã ghi dưới đây; không chép code từ ytm-rs:
  - Thu về 64×64, chỉ đọc hình vuông ở giữa.
  - Chọn màu nhấn theo nhóm hue (12 nhóm × 30°) chiếm ≥ 1,5 % ảnh; điểm lẻ không được thắng.
  - Ảnh xám giữ palette xám.
  - `accent_on_dark`: nâng độ sáng có giới hạn để đọc được trên nền tối.
  - Nền: kéo vùng tối về màu nhấn ~45 % (nhắm độ sáng ~110), rồi box-blur nhiều lượt, ra PNG 64×64.
- Cache SQLite `music_art(cover_url, accent, accent_on_dark, backdrop_png)`, giữ 200 mục mới nhất.
- `features/music/theme.rs`: `MusicTheme` và 4 theme dựng sẵn như bảng spec. Không có `match` theo id.
- `config.toml` `[music] theme`; tool `hub_music_theme { theme }`; Setting chọn theme (một dòng chọn).
- `present` → `ThemeView { background, accent, accent_on_dark, backdrop: image, motion, dim, lyrics_style, art_serial }`. `art_serial` tăng mỗi lần đổi ảnh bìa.

## Nghiệm thu

- [ ] Test `art`: ảnh xám → màu nhấn trung tính; nền đen có logo màu nhỏ (≥ 1,5 %) → màu nhấn theo logo; một điểm lẻ không đổi màu nhấn; ảnh hai màu → chọn một trong hai, không trộn.
- [ ] `accent_on_dark` đủ tương phản với `Theme.background` (tỉ lệ ≥ 3:1).
- [ ] Đổi theme bằng tool → `UiState` và config đổi; tên theme lạ → reply lỗi kèm danh sách theme.
- [ ] Ảnh lỗi hoặc không có ảnh bìa → palette mặc định Aurora, không chặn phát nhạc.
