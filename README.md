# Spotify Premium cho Shadowrocket

Module độc lập cho Shadowrocket, tự host toàn bộ script trong repo này. Không còn tải script từ GitHub của tác giả gốc.

## Cài đặt nhanh

> Nếu đã cài bản Spotify/NMS cũ (`SpotifyPre2.module`, Nightmarket...), hãy tắt hoặc xóa module cũ trước để tránh trùng rule/script.

1. Copy link module:

   ```
   https://raw.githubusercontent.com/tdzinz/Spotify-Premium-Shadowrocket/main/SpotifyPremium.module
   ```

   Hoặc mở link cài trực tiếp:

   ```
   shadowrocket://install?module=https://raw.githubusercontent.com/tdzinz/Spotify-Premium-Shadowrocket/main/SpotifyPremium.module
   ```

2. Trong Shadowrocket: **Cấu hình → Module**, tải module và bật lên.
3. Bật **HTTPS Decryption**: **Cấu hình → HTTPS Decryption → Certificate → Generate New CA Certificate → Install Certificate**, rồi vào **Cài đặt iPhone → Cài đặt chung → Giới thiệu → Cài đặt tin cậy chứng chỉ** và bật tin cậy cho Shadowrocket.
4. Đặt **Global Routing** về **Config** (Cấu hình).
5. Tắt hẳn Spotify (vuốt lên để đóng), sau đó mở lại và **đăng nhập lại** để áp dụng cấu hình mới.

## Tùy chọn

- `hide_podcast_recs` (mặc định `false`): đặt `true` để ẩn các mục gợi ý podcast/video trên trang chủ Spotify.
- Sửa trong **Module → Edit Parameters** (hoặc **编辑参数**) của Shadowrocket. Giá trị được truyền vào `spot-NoHomeAd.js` dưới dạng JSON.

## Cấu trúc

```
SpotifyPremium.module          # file module để cài vào Shadowrocket
scripts/spot-gabo.js           # chặn gabo
scripts/spot-NoSearchAd.js     # chặn quảng cáo trong tìm kiếm
scripts/spot-NoHomeAd.js       # chặn quảng cáo trang chủ
scripts/spot-NoScrollAd.js     # chặn quảng cáo scroll feed
scripts/spot-proto-ev3.js      # patch bootstrap/customize/config
LICENSE                        # giấy phép MIT của script gốc
```

## Host kiểu gì?

GitHub chính là nơi lưu trữ (host). File trong repo được phục vụ trực tiếp qua domain `raw.githubusercontent.com`; Shadowrocket tải module và 5 script theo các URL trong mục `[Script]`. Vì tất cả URL đều trỏ về repo `tdzinz/Spotify-Premium-Shadowrocket`, bạn có toàn quyền sửa, cập nhật, xóa hoặc chia sẻ mà không phụ thuộc vào repo của tác giả gốc.

- Muốn cập nhật: sửa file trong repo rồi bấm **Update Module** hoặc vào Shadowrocket bấm **Dùng cấu hình / Biên dịch cấu hình** để tải lại script.
- Muốn đổi host (domain/Cloudflare Pages/VPS...): thay 5 URL trong `script-path=` của `SpotifyPremium.module` bằng URL mới, giữ nguyên cấu trúc file.
- Repo phải để **Public** thì Shadowrocket mới tải được bằng raw URL mà không cần xác thực.

## Ghi công và giấy phép

- Script gốc: [devchristian1337/loon-plugins](https://github.com/devchristian1337/loon-plugins), giấy phép MIT. Dòng bản quyền và file `LICENSE` được giữ nguyên theo yêu cầu của MIT.
- Cấu hình module được chuyển thể từ module `SpotifyPre2.module` của [NightmarketServer/Module-Shadowrocket-NMS](https://github.com/NightmarketServer/Module-Shadowrocket-NMS). README của kho gốc ghi nhận công của `app2smile` và `Sooyaaaabo`.
- Bản self-host, đóng gói và bảo trì: `tdzinz`.
- Thay đổi so với bản gốc: bỏ liên kết Discord/tên tác giả ở phần đầu module, chuyển 5 script sang repo này, khai báo `hide_podcast_recs` bằng `#!arguments` và sửa `spot-NoHomeAd.js` để đọc được `$argument` dạng chuỗi JSON của Shadowrocket.

## Lưu ý

- Dùng cho mục đích học tập/nghiên cứu; bạn tự chịu trách nhiệm về việc tuân thủ điều khoản sử dụng của Spotify và pháp luật địa phương.
- Không hỗ trợ quản lý tài khoản (đổi tên, email, mật khẩu).
- Xóa cache/đăng nhập lại Spotify nếu module chưa có tác dụng.
