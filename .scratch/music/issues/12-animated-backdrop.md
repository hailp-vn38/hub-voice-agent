# 12 — Nền động toàn màn từ ảnh bìa

Status: ready-for-agent
Blocked by: 10, 11
Spec: [../spec.md](../spec.md) §7.1 (các lớp, chuyển động) · [ADR 0017](../../../docs/adr/0017-full-screen-now-playing.md)

## Việc

- `ui/components/music/backdrop.slint`, phủ toàn màn (cả vùng thanh trạng thái và cột trái), đọc `MusicData.theme`. Các lớp và chu kỳ theo spec §7.1:
  - Lớp A, lớp B: hai `Image` dùng chung ảnh nền 64×64, phóng khoảng 1,6 lần đường chéo màn. A xoay thuận (90 s) + zoom 1,0 ↔ 1,15 (37 s); B xoay ngược (70 s), lệch tâm ~12 %, trôi theo elip (53 s), opacity 0,6. Chu kỳ chia cho `motion`.
  - Vầng sáng: `@radial-gradient` màu `accent`, alpha 0,35 → 0, trôi chậm (41 s).
  - Tối + vignette theo `dim`, đậm hơn ở cạnh trái và đáy.
- Theme: `CoverMotion` đủ 4 lớp; `CoverStill` lớp A đứng yên, không B, vầng sáng đứng yên; `Aurora` thay A/B bằng ảnh nền Aurora; `Solid` chỉ `Theme.background` + lớp tối.
- Chuyển động tính từ `animation-tick()`, **không** dùng `animate` lặp vô hạn. Chỉ đọc `animation-tick()` khi `playing && màn Nhạc đang hiện && motion > 0`; ngoài ra giữ góc/độ dịch hiện tại qua một `offset` cộng dồn, để tạm dừng thì nền đứng yên tại chỗ và Slint ngừng vẽ lại.
- Đổi bài (`art-serial` đổi): cặp lớp A/B mới mờ dần vào trong 800 ms trên cặp cũ (tối đa 6 lớp trong lúc này), rồi bỏ cặp cũ. Pha chuyển động tiếp tục, không giật.
- Màu nhấn (`accent-on-dark`) áp cho thanh tiến độ, nút phát, dải sáng Voice và chữ lyrics đang sáng.
- Chỉ dùng `Image`, transform, opacity, gradient. Không blur, không shader (ADR 0003, ADR 0017).

## Nghiệm thu

- [ ] Demo trên Mac: bốn theme hiện đúng, nền phủ cả chỗ thanh trạng thái và cột trái; đổi bài crossfade không nháy đen.
- [ ] Tạm dừng → nền đứng yên đúng chỗ (không về góc 0); phát lại → chạy tiếp từ đó.
- [ ] Tạm dừng, rời màn, hoặc `motion = 0` → không còn khung hình nào được vẽ lại vì nền (kiểm bằng bộ đếm khung hình của Slint hoặc log renderer).
- [ ] Ngoài lúc crossfade, không quá 4 lớp phủ toàn màn.
- [ ] Ghi lại fps đo trên Mac trong Comments; fps trên Q5010 đo ở ticket 15.
