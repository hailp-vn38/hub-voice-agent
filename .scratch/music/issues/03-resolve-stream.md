# 03 — Chọn luồng: VisionOS, iOS Producer, HLS

Status: ready-for-agent
Blocked by: 01
Spec: [../spec.md](../spec.md) §4 (chuỗi chọn luồng)

## Việc

- `resolve.rs`: trait private `Resolver { async fn resolve(&self, id: &TrackId, mode: Mode) -> Result<Resolved, ResolveError> }` với `Mode::File | Mode::Hls`. Adapter `YouTube` dùng `innertube/api` để lấy visitor ID.
- `Resolved { media: Media::File { url, size } | Media::Segments { starts, urls }, duration, loudness_db, codec: Opus | Aac, user_agent }`.
- `POST https://www.youtube.com/youtubei/v1/player?prettyPrint=false`, timeout 8 s.
  - Header: `User-Agent` (của client), `X-YouTube-Client-Name` (id), `X-YouTube-Client-Version`, `X-Goog-Visitor-Id`, `Origin: https://www.youtube.com`.
  - Body: `context.client` gồm `clientName`, `clientVersion`, `deviceMake: "Apple"`, `deviceModel`, `userAgent`, `osName`, `osVersion`, `hl: "en"` (để đọc được lý do từ chối bằng tiếng Anh), `gl`, `visitorData`; cùng `videoId`, `contentCheckOk: true`, `racyCheckOk: true`.
  - Hai profile (khớp client `visionos` của yt-dlp; đổi cùng nhau khi YouTube đổi):

    | | `VISIONOS` | `IOS_PRODUCER` |
    |---|---|---|
    | `clientName` / id | `VISIONOS` / `101` | `IOS_PRODUCER` / `92` |
    | `clientVersion` | `1.02` | `0.147.945` |
    | `deviceModel` | `RealityDevice17,1` | `iPhone16,2` |
    | `osName` / `osVersion` | `visionOS` / `26.5.23O471` | `iPhone` / `18.3.2.22D82` |
    | User-Agent | `Mozilla/5.0 (Macintosh; Intel Mac OS X 15_7_3) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/26.0 Safari/605.1.15` | `com.google.ios.youtubeproducer/0.147.945 (iPhone16,2; U; CPU iOS 18_3_2 like Mac OS X;)` |

  - Tải file/segment dùng đúng User-Agent của client đã resolve (`Resolved.user_agent`).
- `playabilityStatus != OK` → `Refused { status, reason }`. Phân loại:
  - `LOGIN_REQUIRED`, hoặc `reason` có "Premium" → `ResolveError::NeedsAccount`.
  - "not available" → thử client **IOS_PRODUCER** (chỉ AAC).
  - Lỗi khác → lấy visitor ID mới, thử lại đúng 1 lần.
- File: chọn itag 251 (Opus/WebM) → 140 (AAC-LC). Không dùng 139: đó là HE-AAC, cần SBR mà bộ giải mã AAC của Symphonia 0.5 không có. Không có 251 lẫn 140 → `NotPlayable`. Lấy `url`, `contentLength`, `approxDurationMs`; `loudnessDb` của format, nếu thiếu thì lấy từ `playerConfig.audioConfig`.
- HLS: `streamingData.hlsManifestUrl` → dòng `#EXT-X-MEDIA:` có `TYPE=AUDIO` và `GROUP-ID="234"` (AAC-LC, bản HLS của itag 140; không dùng 233, HE-AAC) → lấy `URI="…"` → media playlist → danh sách segment kèm thời điểm bắt đầu cộng dồn từ `#EXTINF`. Thời lượng lấy từ `approxDurationMs` của itag 140, thiếu thì tổng `#EXTINF`; `loudnessDb` cũng từ itag 140. GET manifest timeout 8 s.

## Nghiệm thu

- [ ] Unit test trên fixture response `/player`: chọn đúng itag; bài không có 251 → 140; chỉ có 139 → `NotPlayable`; `loudness_db` đọc đúng cả hai chỗ.
- [ ] Fixture từ chối: `LOGIN_REQUIRED` → `NeedsAccount`; "not available" → gọi iOS Producer (kiểm bằng server cục bộ).
- [ ] Parse master + media playlist HLS mẫu ra đúng số segment và tổng thời lượng.
- [ ] Test live `#[ignore]`: một bài phổ biến resolve ra URL `googlevideo.com`.
