# AutoFollow Studio Local

Worker theo dõi PR.Social của riêng bạn, trên máy tính của bạn.

[English](en.md) · [Bahasa Indonesia](id.md) · [Русский](ru.md) · [Español](es.md) · [Português](pt.md) · [Türkçe](tr.md) · [العربية](ar.md) · [हिन्दी](hi.md) · [اردو](ur.md) · [বাংলা](bn.md) · [Tiếng Việt](vi.md) · [ไทย](th.md)

## Chương trình này là gì?

AutoFollow Studio Local chạy trên máy tính hoặc máy chủ của riêng bạn. Nó nhận nhiệm vụ theo dõi Instagram từ PR.Social, theo dõi tài khoản bằng cookie của bạn, xác nhận nhiệm vụ và thu phần thưởng. Không có gì được gửi cho người bán: cookie của bạn ở trên máy của bạn và chỉ nói chuyện với pr.social và instagram.com.

## Cài đặt và bắt đầu

Bạn cần Node.js 18 hoặc mới hơn. Giải nén chương trình, mở terminal trong thư mục của nó và chạy: node server.js — rồi mở http://127.0.0.1:3000 trong trình duyệt. Người dùng Windows có thể nhấp đúp start-windows.bat. Hướng dẫn Docker và Android (Termux) nằm trong thư mục readme.

### Yêu cầu

Node.js 18 trở lên. Không cần npm install, không cơ sở dữ liệu.

Windows: `start-windows.bat`

macOS / Linux:

```sh
./start.sh
```

```sh
node server.js
# http://127.0.0.1:3000
```

### Docker

Với Docker, bạn không cần Node.js trên máy:

```sh
docker compose up -d
# http://127.0.0.1:3000
```

### Android (Termux)

Cài Termux, rồi:

```sh
pkg update && pkg install nodejs unzip
unzip autofollow-studio-local.zip
cd autofollow-studio-local
termux-wake-lock
node server.js
# http://127.0.0.1:3000
```

Giữ Termux mở khi worker đang chạy. Chạy termux-wake-lock trước để Android không đóng băng nó.

## Lấy cookie của bạn

Đăng nhập trên pr.social và instagram.com trong trình duyệt. Cài tiện ích xuất cookie (ví dụ Cookie-Editor), mở trang, xuất cookie dưới dạng JSON và dán tại đây. Bạn cũng có thể dán văn bản tiêu đề Cookie thô. Cookie PR.Social cần «token»; Instagram cần sessionid, ds_user_id và csrftoken.

## Đăng nhập

Dán cookie PR.Social của bạn trên trang đăng nhập. Chương trình chỉ kiểm tra chúng với PR.Social và lưu cục bộ trong data/config.json. Để chuyển tài khoản PR.Social sau này, hãy thay cookie trên trang Cookie.

## Chạy worker

Thêm cookie Instagram của bạn, bật Tự động, rồi nhấn Bắt đầu Auto-Pilot. Worker nhận từng nhiệm vụ một, theo dõi, chờ độ trễ ngẫu nhiên, xác nhận với PR.Social và chuyển sang nhiệm vụ tiếp theo. Dừng bất cứ lúc nào bằng Dừng worker.

## Cài đặt bằng lời dễ hiểu

Tốc độ trễ là khoảng dừng giữa các hành động — Bình thường được khuyên dùng. Giới hạn hành động / chu kỳ là số lần theo dõi thành công trước khi nghỉ. Nghỉ tự động là thời gian nghỉ đó kéo dài bao lâu; sau đó worker tự tiếp tục. «Bắt đầu lại sau khi nghỉ xong» cũng làm điều tương tự. Nếu thất bại: Dừng để worker tắt; Bắt đầu lại thử lại tối đa số lần bạn chọn.

## Ví và rút tiền

Trang Ví hiển thị số dư PR.Social của bạn, phương thức rút tiền kèm mức tối thiểu, địa chỉ đã lưu và lịch sử. Để rút, nhập số tiền, chọn phương thức, kiểm tra địa chỉ hai lần và xác nhận. PR.Social có thể giữ các khoản rút mới một lúc trước khi chi trả.

## Giữ an toàn

Cookie giống như mật khẩu của bạn: đừng bao giờ chia sẻ chúng, và đừng bao giờ dán chúng vào các trang web bạn không tin tưởng. Chương trình này mặc định gắn với 127.0.0.1, nên chỉ máy tính của bạn mới mở được. Nếu bạn chạy nó trên máy chủ riêng với HOST=0.0.0.0, hãy bảo vệ bằng tường lửa hoặc reverse proxy — bất kỳ ai mở được trang đều có thể dùng cookie của bạn. Dùng độ trễ và thời gian nghỉ vừa phải để bảo vệ tài khoản Instagram của bạn.

## Vấn đề thường gặp

«Cookie hết hạn»: đăng nhập lại trên trang và dán cookie mới. «Không có nhiệm vụ»: PR.Social đôi khi tạm dừng nhiệm vụ hoặc giới hạn theo giờ — worker chờ và tự thử lại. «Instagram bị giới hạn»: cho tài khoản nghỉ vài giờ và dùng độ trễ chậm hơn. «Đang kiểm tra lượt theo dõi»: PR.Social đang kiểm tra danh sách theo dõi của bạn; worker chờ 5 phút và tự tiếp tục.

## Ngôn ngữ

Giao diện tự động theo ngôn ngữ trình duyệt của bạn. Bạn cũng có thể chọn ngôn ngữ thủ công ở đầu trang; lựa chọn của bạn được ghi nhớ trên máy tính này.

## Cập nhật

Tải phiên bản mới, giải nén đè lên thư mục cũ và giữ thư mục data/ — cookie và cài đặt của bạn vẫn còn.
