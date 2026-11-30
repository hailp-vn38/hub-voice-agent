# 14 — Màn duyệt: kết quả, hàng đợi, trang chủ

Status: ready-for-agent
Blocked by: 11
Spec: [../spec.md](../spec.md) §7 (`music-browse.slint`)

## Việc

- `UiState.music` giữ kết quả tìm gần nhất (từ giọng nói) và trang đang mở (`Target::Home`, `Charts`, album, playlist).
- Mở màn duyệt khi chưa có dữ liệu → job `music:open:home` để lấy các kệ trang chủ ẩn danh.
- `ui/screens/music-browse.slint`, ba phần:
  - "Đang chờ": hàng đợi, bài hiện tại được đánh dấu.
  - "Kết quả": danh sách bài/album/playlist từ lần tìm gần nhất.
  - "Khám phá": kệ trang chủ và bảng xếp hạng.
- Chạm một mục → `UserInput::Music(PlayItem(key))`. Album/playlist → `open` rồi phát từ bài đầu.
- Không có ô tìm bằng bàn phím; tìm bằng giọng nói. Màn hiện gợi ý câu nói.
- Ảnh thumbnail qua `ImageFetcher`, giải mã trong Rust (quy tắc hợp đồng 7 của spec hub-ui).

## Nghiệm thu

- [ ] Qua `run()`: mở màn duyệt lần đầu → job trang chủ; `PlayItem` của album → `open` → `Play` bài đầu, hàng đợi là cả album.
- [ ] Demo trên Mac: danh sách cuộn mượt với 50 mục; thumbnail tải dần, không chặn UI.
- [ ] Offline → màn hiện thông báo, không treo.
