# 15 — Đo trên Q5010

Status: ready-for-human
Blocked by: 12, 13
Spec: [../spec.md](../spec.md) §6 (rủi ro), §11

Cần máy thật (Fujitsu Q5010, Debian 13, build `kiosk`).

## Việc

- fps màn Đang phát **toàn màn** với từng theme, có và không có lyrics karaoke, đo trong 60 s; đo riêng lúc crossfade đổi bài (6 lớp) và lúc chrome hiện/ẩn.
- GPU/CPU khi tạm dừng ở màn Đang phát: xác nhận không còn vẽ lại (ADR 0017).
- CPU của thread giải mã: Opus 251 và AAC 140.
- Wake word khi đang phát nhạc: nói "Hey Jarvis" 20 lần ở mỗi mức âm lượng 30 %, 60 %, 90 %, đứng cách 1 m và 3 m.
- STT khi nhạc đã giảm: kiểm tra transcript có lẫn lời bài hát không, ở mức `duck_listening` 0,1 và 0 (tạm dừng hẳn).
- Loa Q5010 là mono hay stereo.

## Nghiệm thu

- [ ] Bảng kết quả ghi trong Comments.
- [ ] Chốt giá trị mặc định của `duck_listening`, `duck_speaking` và giới hạn âm lượng nhạc; sửa spec §6.
- [ ] Theme nào dưới 30 fps thì tắt `motion` mặc định hoặc bỏ theme đó; `cover-motion` dưới 30 fps thì theme mặc định thành `cover-still` (ADR 0017), bố cục toàn màn giữ nguyên. Ghi lại quyết định (ADR mới nếu đổi cách làm nền động).
- [ ] Crossfade dưới 30 fps: rút xuống chỉ crossfade lớp A (bỏ lớp B trong 800 ms), sửa spec §7.1.
- [ ] Nếu wake word dưới 80 % ở mức 60 %: mở ticket xử lý (vd. tạm dừng nhạc khi nghe, hoặc lọc tín hiệu nhạc đã biết khỏi mic).
