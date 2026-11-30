# 01 — Khung crate `music` + InnerTube API

Status: ready-for-agent
Blocked by: —
Spec: [../spec.md](../spec.md) §4 · [ADR 0016](../../../docs/adr/0016-music-crate.md)

## Việc

- Tạo `crates/music` (workspace tự nhận qua `crates/*`): `lib.rs` chỉ khai báo module và re-export, `CatalogError`.
- `Cargo.toml`: `[features] default = ["player"]`, `player = [...]`. Từ ticket này, mọi phụ thuộc giải mã/âm thanh (`symphonia`, `opus`, `rubato`, `rtrb`, `bytes`) là `optional = true` và chỉ bật qua `player`; module player khai báo sau `#[cfg(feature = "player")]` (ADR 0016).
- `innertube/api.rs` (private): gọi `POST https://music.youtube.com/youtubei/v1/<endpoint>?prettyPrint=false` bằng client `WEB_REMIX`.
  - Header: `X-YouTube-Client-Name: 67`, `X-YouTube-Client-Version`, `X-Goog-Visitor-Id`, `Origin`/`Referer` là music.youtube.com, cookie consent `SOCS=CAISAiAD`, timeout 15 s.
  - `context.client`: `clientName`, `clientVersion`, `visitorData`, `hl`/`gl` (mặc định `vi`/`VN`, request được tự đặt `hl`), `timeZone`, `utcOffsetMinutes`.
  - Client version và visitor ID đọc từ trang chủ music.youtube.com: cookie `__Secure-YEC` (giá trị trước dấu `;`), hoặc chuỗi giữa `"VISITOR_DATA":"` và `"` / giữa `"INNERTUBE_CLIENT_VERSION":"` và `"` trong HTML. Cache ra file JSON trong `cache_dir`, dùng 24 giờ. Version dự phòng hằng số: `1.20261006.10.00`.
  - Đọc trang thất bại thì 30 s sau mới đọc lại. Trang ngắn không có `INNERTUBE_CONTEXT_GL` nghĩa là vùng này không có YouTube Music → `CatalogError::Unavailable`.
  - Retry ẩn danh: lỗi 403/429/5xx/mạng thì thử lại tối đa 3 lần, chờ 0,5 / 1,5 / 3 s cộng jitter. Lỗi 400 hoặc lần thử cuối thì đọc lại trang để lấy visitor ID mới.
  - `visitor_data(fresh)` dùng chung trong crate cho ticket 03.

Mọi hằng số cần dùng đã ghi trong ticket. `reference/ytm-rs-main` (GPL-3.0, không commit vào repo, có thể không có trong worktree) chỉ để đọc thêm nếu có; không chép code. Bỏ toàn bộ phần session/đăng nhập.

## Nghiệm thu

- [ ] Test với server HTTP cục bộ, base URL truyền được trong test: hai lần 403 rồi 200 → trả kết quả. Một lần 400 → đọc lại trang trước lần thử sau.
- [ ] Cache: lần chạy thứ hai không đọc lại trang khi file còn hạn; quá 24 giờ thì đọc lại.
- [ ] Trang "not available" → `CatalogError::Unavailable`.
- [ ] `cargo test -p music` không gọi mạng thật. Test live gắn `#[ignore]`.
- [ ] `cargo build -p music --no-default-features` chạy được và không build `symphonia`/`opus` (`cargo tree -p music --no-default-features` không có chúng).
