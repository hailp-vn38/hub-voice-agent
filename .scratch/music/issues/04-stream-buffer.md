# 04 — Buffer tải song song

Status: ready-for-agent
Blocked by: 01
Spec: [../spec.md](../spec.md) §4 (`buffer.rs`)

## Việc

`buffer.rs` (private, sau feature `player`). Mọi quy tắc cần dùng đã ghi dưới đây; không chép code từ ytm-rs.

- Chia block: block đầu 64 KiB, các block sau 256 KiB. HLS: mỗi segment là một block.
- 4 worker tải bằng HTTP `Range`. Worker luôn nhận block còn thiếu đầu tiên tính từ block mà reader đang chờ, nên lúc mở bài và lúc tua được ưu tiên.
- Mỗi block thử 6 lần, chờ tăng dần (tổng khoảng 30 s). Response không gửi byte nào trong 20 s thì coi là chết.
- Gặp 403: gọi callback làm mới URL (trả `Media` mới cùng định dạng và kích thước), tối đa 2 lần, rồi tải tiếp. Sau đó vẫn 403 thì đánh dấu `refused` để player chuyển sang HLS (ticket 06).
- Host googlevideo không kết nối được, hoặc nhận request mà 20 s không gửi byte nào, thì thử ngay host dự phòng. Cách suy host dự phòng (chỉ khi host gốc kết thúc bằng `.googlevideo.com`):
  - Lấy tham số `mn` và `fvip`: trong query (`&mn=…`), hoặc trong path dạng `/mn/<giá trị>/` như URL segment HLS. `mn` có thể bị mã hoá dấu phẩy (`%2C`/`%2c`).
  - `cluster` = phần thứ hai của `mn` sau khi tách theo dấu phẩy; phải bắt đầu `sn-` và chỉ gồm chữ, số, `-`. `fvip` chỉ gồm chữ số.
  - Host dự phòng `rr{fvip}---{cluster}.googlevideo.com`; trùng host gốc hoặc thiếu tham số thì không có dự phòng.
- Tải sẵn (`head_only`): chỉ 2 block đầu cho tới khi có reader mở.
- File > 40 MiB: mỗi reader chỉ giữ cửa sổ 40 block phía trước và 8 block phía sau; phần ngoài cửa sổ bỏ đi, tua tới thì tải lại.
- `Reader: Read + Seek`: đọc block chưa có thì chặn cho tới khi tải xong hoặc thất bại. Reader cuối cùng bị drop thì dừng tải.

## Nghiệm thu

Test với server HTTP cục bộ (tokio, phục vụ `Range`, có thể bật lỗi 403 / im lặng theo lần gọi):

- [ ] Suy host dự phòng: URL có `mn=sn-a%2Csn-b&fvip=3` → `rr3---sn-b.googlevideo.com`; URL segment HLS có `/mn/…/` cũng suy được; host không phải googlevideo → không có.

- [ ] Đọc tuần tự ra đúng file; tua tới giữa → block đó được tải trước các block sau nó.
- [ ] Host thứ nhất không gửi gì → chuyển sang host thứ hai (test dùng tokio time paused).
- [ ] 403 giữa chừng → callback làm mới được gọi, đọc tiếp đúng byte; 403 lần thứ ba → `refused`.
- [ ] Drop reader cuối → worker dừng; huỷ khi đang tải sẵn → không treo.
- [ ] Segment HLS đọc đúng thứ tự.
