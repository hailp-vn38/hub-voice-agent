# 02 — Catalog: tìm, mở trang, radio, lời thường

Status: ready-for-agent
Blocked by: 01
Spec: [../spec.md](../spec.md) §4

## Việc

- `Catalog::new`, `search(query, SearchKind)`, `open(&Target)`, `radio(&TrackId)`, `lyrics_text(&TrackId)` cùng các kiểu `Track`, `TrackId`, `Item`, `Card`, `Page`, `Target`, `SearchKind` như spec §4.
- `innertube/parse/`, mỗi trang một file:
  - `search`: endpoint `search`, body `{ "query", "params" }`. `params` theo `SearchKind` (`All` không gửi `params`):

    | `SearchKind` | `params` |
    |---|---|
    | `Songs` | `EgWKAQIIAWoQEAMQBBAJEAoQBRAREBAQFQ%3D%3D` |
    | `Albums` | `EgWKAQIYAWoQEAMQBBAJEAoQBRAREBAQFQ%3D%3D` |
    | `Artists` | `EgWKAQIgAWoQEAMQBBAJEAoQBRAREBAQFQ%3D%3D` |
    | `Playlists` | `EgeKAQQoADgBahIQAxAEEAkQDhAKEAUQERAQEBU%3D` |

  - `album`, `playlist` (có `continuation`), `artist`, `home` (`browseId` `FEmusic_home`), `charts` (`FEmusic_charts`).
  - `radio`: endpoint `next` với `videoId` của bài gốc → danh sách "up next".
  - `lyrics_text`: `next` → tab có `browseId` bắt đầu `MPLY` → `browse` → `musicDescriptionShelfRenderer`.
- Đọc chung: `runs`, `text`, ảnh bìa (chọn ảnh lớn nhất, đổi đuôi kích thước `=w544-h544`), thời lượng `m:ss`, nghệ sĩ có link.
- Bài chỉ có video nhạc (không có bản audio) vẫn là `Track`; chưa ghép bản audio/video.

## Nghiệm thu

- [ ] Fixture JSON thật cho từng trang trong `crates/music/tests/fixtures/`, ghi một lần bằng test `#[ignore]` hoặc script. Test parse chạy offline.
- [ ] Mỗi parser có ít nhất một fixture tiếng Việt (tên có dấu).
- [ ] Trường lạ hoặc thiếu không làm panic: mục hỏng bị bỏ, phần còn lại vẫn trả về.
- [ ] Test live `#[ignore]`: tìm "Sơn Tùng" ra ≥ 1 bài có `TrackId` 11 ký tự.
