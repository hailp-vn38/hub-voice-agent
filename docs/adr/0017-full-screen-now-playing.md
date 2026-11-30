---
status: accepted
---

# Màn Đang phát chiếm toàn màn, nền động chạy liên tục

Màn Đang phát ([spec nhạc](../../.scratch/music/spec.md) §7.1) phủ toàn bộ màn hình: không thanh trạng thái, không thanh điều hướng, không ô Voice ở cột trái. Nền động từ ảnh bìa chạy liên tục suốt lúc phát. Màn này dùng để nhìn từ xa trong lúc nghe, như một tấm tranh động; khung Aurora (thanh điều hướng, kính, ảnh ngôi nhà đêm) chiếm chỗ và kéo mắt khỏi ảnh bìa và lyrics.

Quyết định này sửa hai ADR, **chỉ cho màn Đang phát**:

- **ADR 0013** (mọi màn có thanh điều hướng trái): màn Đang phát không có khung. Màn này vẫn dùng token `Theme` và đơn vị `Theme.unit`.
- **ADR 0003** (hiệu ứng chỉ transform, opacity, gradient; không blur toàn màn): màn Đang phát được có lớp phủ toàn màn chuyển động liên tục. Vẫn chỉ dùng transform, opacity, gradient và `Image`; hiệu ứng mờ đến từ việc phóng ảnh 64×64 với nội suy tuyến tính, không blur thật và không shader.

Giới hạn để GPU tích hợp của Q5010 chịu được:

- Tối đa 4 lớp phủ toàn màn mỗi khung hình: hai lớp ảnh nền, một vầng sáng `@radial-gradient`, một lớp tối/vignette. Riêng 800 ms crossfade khi đổi bài được thêm hai lớp ảnh của bài mới.
- Chuyển động chỉ chạy khi nhạc đang phát và màn đang hiện. Tạm dừng, rời màn hoặc tắt màn hình thì không còn gì phụ thuộc `animation-tick()`, và Slint ngừng vẽ lại.
- Phải giữ ≥ 30 fps trên Q5010 (ticket 15 của spec nhạc). Không đạt thì theme mặc định chuyển sang `cover-still`; không bỏ bố cục toàn màn.

## Considered Options

- **Giữ khung Aurora, nền động chỉ trong vùng nội dung**: hợp với các màn khác, nhưng nền bị cắt thành một ô kính, ảnh bìa và lyrics nhỏ đi đúng bằng bề rộng thanh điều hướng, nhìn từ xa kém. Bỏ.
- **Blur thật hoặc shader (kiểu Kawarp)**: Slint 1.x không có blur hay shader tuỳ biến cho FemtoVG, và GPU tích hợp không gánh nổi. Vẫn cấm.
- **Cho mọi màn được dùng nền động toàn màn**: mở rộng quá mức một quyết định mới chỉ đo cho một màn. Màn khác muốn dùng thì viết ADR riêng.

## Consequences

- Shell ẩn thanh trạng thái và cột trái (thanh điều hướng + ô Voice) khi màn Đang phát hiện, như đang ẩn thanh điều hướng lúc xem ảnh. Voice vẫn chạy: wake word, phụ đề Voice nổi, nút mic trên màn, overlay báo.
- `hub-core` không đưa màn Đang phát về Màn trung tâm sau 60 s không chạm, và không chuyển sang Ambient, khi nhạc đang phát. Khi nhạc tạm dừng hoặc dừng hẳn thì luật cũ áp dụng lại.
- Màn này có chrome riêng tự ẩn (nút thu nhỏ, giờ, hàng đợi, theme, điều khiển). Đây là ngoại lệ duy nhất không theo khung Aurora.
