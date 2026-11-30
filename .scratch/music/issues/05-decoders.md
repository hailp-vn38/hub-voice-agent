# 05 — Giải mã Opus/WebM, AAC/MP4, HLS AAC

Status: ready-for-agent
Blocked by: 04
Spec: [../spec.md](../spec.md) §4 (`decode/`)

## Việc

- `decode/mod.rs`: trait private `Decode { fn next(&mut self) -> Option<&[f32]>; fn seek(&mut self, to: Duration) -> Result<()>; fn rate(&self) -> u32; fn channels(&self) -> u16; }`. `open(reader, codec, segments)` chọn bộ giải mã phù hợp.
- `decode/opus.rs`: Symphonia `MkvReader` tách gói, crate `opus` (libopus, Hub đã dùng) giải mã ở 48 kHz.
  - Tua: bắt đầu sớm hơn 80 ms rồi bỏ phần đó (preroll).
  - Cắt mẫu thừa ở gói cuối theo phần tử `DiscardPadding` (ID `0x75A2`, nanosecond) của WebM. Symphonia bỏ qua phần tử này, nên tự đọc khoảng 8 KiB cuối file để tìm nó.
- `decode/aac.rs`: Symphonia `isomp4` + `aac` (chỉ AAC-LC; ticket 03 đã loại HE-AAC). Đọc danh sách `elst` trong `moov` để cắt phần im lặng đầu (~36 ms) và padding cuối.
- `decode/hls.rs`: segment là ADTS có thẻ ID3 timestamp ở đầu; tách frame ADTS → `AacDecoder` của Symphonia. Tua theo thời điểm bắt đầu của segment.
- Thêm feature Symphonia `mkv`, `isomp4`, `aac` cho crate `music`, dưới dạng phụ thuộc `optional` của feature `player`. Toàn bộ `decode/` nằm sau `#[cfg(feature = "player")]`.

## Nghiệm thu

- [ ] File mẫu nhỏ (≤ 200 KB) trong `crates/music/tests/data/`: một WebM Opus, một M4A AAC, hai segment ADTS. Ghi lệnh `ffmpeg` tạo ra chúng trong một README cạnh đó.
- [ ] Số mẫu giải mã ra khớp thời lượng (Opus khớp đúng sau khi cắt `DiscardPadding`; AAC khớp sau khi cắt `elst`).
- [ ] Tua tới 1,0 s → mẫu đầu tiên trả ra nằm trong khoảng ±10 ms quanh 1,0 s.
- [ ] Đọc qua `Reader` của ticket 04, có server cục bộ, chạy được.
