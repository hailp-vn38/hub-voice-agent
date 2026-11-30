# 06 — Player, `PcmOut`, `PlaybackClock`

Status: ready-for-agent
Blocked by: 03, 05
Spec: [../spec.md](../spec.md) §4 (interface + bất biến)

## Việc

- Sau feature `player`: hàm công khai `spawn(rt, catalog) -> MusicIo`, `disabled() -> MusicIo`, hằng `PCM_RATE = 48_000`, cùng `PcmOut`. Các kiểu `MusicCommand`, `MusicEvent`, `PlayFailure` (thêm `NoOutput`), `PlaybackClock` nằm **ngoài** feature để hub-core dùng được.
- Một task điều phối nhận lệnh. Luồng của `Play`: resolve → mở buffer → thread giải mã (`std::thread` riêng mỗi bài, tên `music-decode`) → resample (rubato) + downmix về 48 kHz mono → ring `rtrb` (~0,5 s).
- `generation`: `Play` mới huỷ buffer và thread của bài cũ. Sự kiện và clock của generation cũ không bao giờ được gửi ra.
- Bỏ mẫu cũ ở phía đọc (spec §4): `PcmOut` chia với player hai atomic `paused` và `epoch` (+ `acked_epoch`).
  - `Pause`/`Resume` chỉ đổi `paused`; khi `paused`, `pull` trả im lặng và không lấy mẫu.
  - `Play`, `Seek`, `Stop`: dừng thread giải mã cũ → tăng `epoch` → chờ (async, không chặn thread tokio) tới khi `acked_epoch` bằng epoch mới → mới đẩy mẫu mới.
  - `pull` kiểm `epoch` trước `paused`; thấy `epoch` khác lần trước: bỏ mọi mẫu đang có trong ring, ghi `acked_epoch`.
- Chuẩn hoá âm lượng: gain = 10^(−loudness_db/20), chỉ giảm, không tăng quá 0 dB.
- `Buffering { on }` khi ring cạn mà bài chưa hết, `on: false` khi có mẫu lại. `Ended` khi giải mã xong và ring đã rút hết.
- Buffer báo `refused` → bật chế độ HLS cho cả phiên, resolve lại `Mode::Hls`, phát tiếp từ vị trí đang dừng.
- `Preload`: resolve + mở buffer `head_only` cho bài kế. `Play` bài đó thì dùng lại buffer đã có.
- `PlaybackClock` cập nhật ~10 Hz: vị trí tính theo mẫu đã được `PcmOut` lấy ra, không theo mẫu đã giải mã; `at` là thời điểm đo, để người đọc ngoại suy.
- `PcmOut::pull` không chặn, không cấp phát. Có `music::pcm::ring(capacity)` công khai để `apps/hub` test mixer.
- `disabled()`: không có task tải/giải mã; mọi `Play` trả ngay `Failed { generation, reason: NoOutput }`, lệnh khác bị bỏ.

## Nghiệm thu

Test với `Resolver` giả trỏ server cục bộ phục vụ file của ticket 05:

- [ ] `Play` → `Started` → kéo hết `PcmOut` → `Ended`; tổng mẫu khớp thời lượng sau khi resample về 48 kHz.
- [ ] `Play` lần hai giữa chừng → không có sự kiện nào của generation cũ sau `Started` mới.
- [ ] Ring đang đầy bài A, gửi `Play` bài B → lần `pull` kế tiếp không trả mẫu nào của A (mẫu A và B phân biệt được, ví dụ hai tần số).
- [ ] `Pause` khi ring đầy → `pull` trả im lặng ngay; `Resume` → phát tiếp đúng mẫu đã dừng, không mất mẫu.
- [ ] `Seek` → mẫu đầu sau seek là mẫu ở vị trí mới, không còn mẫu cũ. `Seek` lúc đang `Pause` cũng hoàn tất, không treo.
- [ ] Server ngừng gửi → `Buffering{on:true}`, gửi lại → `on:false`; `pull` luôn trả về ngay.
- [ ] `Seek`, `Pause`/`Resume` cập nhật `PlaybackClock` đúng.
- [ ] Resolver trả `NeedsAccount` → `Failed { reason: NeedsAccount }`.
- [ ] `disabled()`: `Play` → `Failed { reason: NoOutput }` với đúng `generation`.
