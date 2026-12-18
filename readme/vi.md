# AutoFollow Studio Local

Worker theo dõi Instagram của riêng bạn cho PR.Social, chạy hoàn toàn
trên máy tính, điện thoại hoặc máy chủ của riêng bạn. Không có máy chủ
của người bán, không thu thập dữ liệu, không cơ sở dữ liệu, không khóa
API, không kiểm tra giấy phép, không `npm install` — chỉ cần Node.js 18
trở lên và cookies của riêng bạn.

**Guides / Panduan / Руководства:**
[English](en.md) · [Bahasa Indonesia](id.md) ·
[Русский](ru.md) · [Español](es.md) ·
[Português](pt.md) · [Türkçe](tr.md) ·
[العربية](ar.md) · [हिन्दी](hi.md) ·
[اردو](ur.md) · [বাংলা](bn.md) ·
[Tiếng Việt](vi.md) · [ไทย](th.md)

## Mục lục

1. [Chương trình này làm gì](#1-chương-trình-này-làm-gì)
2. [Tính năng](#2-tính-năng)
3. [Yêu cầu](#3-yêu-cầu)
4. [Cây tập tin](#4-cây-tập-tin)
5. [Cài đặt](#5-cài-đặt)
6. [Lần chạy đầu tiên, từng bước](#6-lần-chạy-đầu-tiên-từng-bước)
7. [Lấy cookies của bạn](#7-lấy-cookies-của-bạn)
8. [Giải thích các trang](#8-giải-thích-các-trang)
9. [Giải thích cài đặt worker](#9-giải-thích-cài-đặt-worker)
10. [Trạng thái và thông báo nhật ký](#10-trạng-thái-và-thông-báo-nhật-ký)
11. [Ví và rút tiền](#11-ví-và-rút-tiền)
12. [Chuyển tài khoản, xóa cookies, đăng xuất](#12-chuyển-tài-khoản-xóa-cookies-đăng-xuất)
13. [Ngôn ngữ](#13-ngôn-ngữ)
14. [Sao lưu và chuyển sang thiết bị khác](#14-sao-lưu-và-chuyển-sang-thiết-bị-khác)
15. [Cập nhật lên phiên bản mới](#15-cập-nhật-lên-phiên-bản-mới)
16. [Dừng và gỡ cài đặt](#16-dừng-và-gỡ-cài-đặt)
17. [An toàn và quyền riêng tư](#17-an-toàn-và-quyền-riêng-tư)
18. [Khắc phục sự cố](#18-khắc-phục-sự-cố)
19. [Câu hỏi thường gặp](#19-câu-hỏi-thường-gặp)
20. [Giấy phép](#20-giấy-phép)

## 1. Chương trình này làm gì

AutoFollow Studio Local nhận các nhiệm vụ theo dõi Instagram từ
PR.Social, theo dõi tài khoản mục tiêu bằng cookies Instagram của bạn,
chờ một khoảng trễ ngẫu nhiên tự nhiên, xác nhận nhiệm vụ với
PR.Social và thu phần thưởng vào số dư PR.Social của bạn. Chương trình
lặp lại việc này tự động (Auto-Pilot) cho đến khi bạn dừng, hết nhiệm
vụ, hoặc một giới hạn an toàn khiến nó nghỉ.

Mọi thứ chạy trên máy của riêng bạn. Chương trình chỉ liên lạc với hai
nơi: **pr.social** (nhiệm vụ, số dư, rút tiền) và **instagram.com**
(hành động theo dõi). Không có máy chủ của người bán, không thu thập
dữ liệu, không kiểm tra phiên bản và không khóa API. Instagram là mạng
xã hội duy nhất được hỗ trợ.

## 2. Tính năng

- Auto-Pilot cho nhiệm vụ theo dõi Instagram, mỗi lần một nhiệm vụ
- Đăng nhập bằng cách dán cookies PR.Social — không cần tài khoản phụ
- Cài đặt worker: tốc độ trễ (5 mức sẵn), giới hạn hành động mỗi chu
  kỳ, nghỉ tự động, tự làm mới, xử lý khi lỗi, khởi động lại sau khi nghỉ
- Số dư trực tiếp, thu nhập hôm nay, tổng đang xét duyệt và đã chi trả,
  số nhiệm vụ còn sẵn, nhật ký hoạt động bằng ngôn ngữ dễ hiểu có tìm kiếm
- Ví: số dư, các phương thức rút tiền kèm mức tối thiểu, địa chỉ đã
  lưu, biểu mẫu rút tiền và lịch sử
- Trang tài khoản: hồ sơ PR.Social và tài khoản Instagram đã liên kết
- Trang cookies: chuyển tài khoản PR.Social, thêm/xóa cookies Instagram
- Trang hướng dẫn công khai, mở được mà không cần đăng nhập
- Giao diện và nhật ký bằng 12 ngôn ngữ, theo ngôn ngữ trình duyệt
- Rất nhẹ: không thư viện phụ thuộc, không bước biên dịch, chạy được
  trên máy tính cũ và điện thoại Android (Termux)
- Thiết kế co giãn theo màn hình; thanh điều hướng ở dưới trên điện thoại

## 3. Yêu cầu

- **Node.js 18 trở lên** (miễn phí tại https://nodejs.org) — hoặc
  Docker, không cần Node.js trên máy chủ
- Một tài khoản PR.Social đã liên kết tài khoản Instagram trên pr.social
- Cookies Instagram của chính tài khoản Instagram đã liên kết đó
- Khoảng 1 MB dung lượng đĩa; rất ít RAM và CPU

Không `npm install`, không cơ sở dữ liệu, không tập tin cấu hình phải sửa.

## 4. Cây tập tin

Sau khi giải nén, thư mục chương trình trông như sau:

```text
autofollow-studio-local/
├── README.md               Hướng dẫn này (tiếng Anh)
├── package.json            Tên chương trình, phiên bản, yêu cầu Node.js
├── server.js               Toàn bộ máy chủ web cục bộ — chạy tập tin này
├── start-windows.bat       Windows: nhấp đúp để khởi động
├── start.sh                macOS / Linux: chạy ./start.sh để khởi động
├── Dockerfile              Công thức tạo ảnh Docker
├── docker-compose.yml      Khởi động Docker một lệnh (dữ liệu ở ./data)
├── .gitignore              Giữ thư mục data/ của bạn ngoài git
├── lib/                    Logic chương trình (đừng sửa)
│   ├── core.js             Yêu cầu PR.Social + Instagram, đọc cookies
│   ├── worker.js           Vòng lặp Auto-Pilot, độ trễ, nghỉ, giới hạn an toàn
│   ├── store.js            Đọc/ghi data/config.json
│   ├── i18n.js             Nhận diện ngôn ngữ và tải bản dịch
│   └── locales/            Chữ giao diện + nhật ký, mỗi ngôn ngữ một tập tin
│       ├── en.json  id.json  ru.json  es.json  pt.json  tr.json
│       └── ar.json  hi.json  ur.json  bn.json  vi.json  th.json
├── public/                 Giao diện web hiển thị trong trình duyệt
│   ├── index.html          Khung trang
│   ├── app.js              Logic giao diện (worker, ví, tài khoản, …)
│   └── style.css           Kiểu dáng (giao diện tối, co giãn, thanh dưới)
├── readme/                 Hướng dẫn này đã dịch, mỗi ngôn ngữ một tập tin
│   ├── en.md  id.md  ru.md  es.md  pt.md  tr.md
│   └── ar.md  hi.md  ur.md  bn.md  vi.md  th.md
├── tests/
│   └── app.test.js         Kiểm thử tự động (node --test tests/app.test.js)
└── data/                   Tự tạo ở lần chạy đầu tiên
    └── config.json         Cookies, cài đặt, ngôn ngữ CỦA BẠN (mode 600)
```

Tập tin duy nhất chứa bí mật của bạn là `data/config.json`. Hãy sao lưu
nó để chuyển sang thiết bị khác; xóa nó để xóa mọi thứ (xem mục 14 và
16). Đừng bao giờ chia sẻ nó với bất kỳ ai.

## 5. Cài đặt

### 5.1 Windows

1. Cài Node.js 18+ (LTS) từ https://nodejs.org, chấp nhận mặc định.
2. Giải nén chương trình ở bất cứ đâu, ví dụ `C:\autofollow-studio-local`.
3. Nhấp đúp **`start-windows.bat`**. Một cửa sổ đen mở ra và ở lại —
   đó là chương trình đang chạy. Đừng đóng nó khi đang làm việc.
4. Mở **http://127.0.0.1:3000** trong trình duyệt.

Nếu Windows SmartScreen hoặc phần mềm diệt virus hỏi, hãy cho phép:
chương trình chỉ là Node.js chạy `server.js` từ thư mục bạn đã giải nén.

### 5.2 macOS

1. Cài Node.js 18+ (LTS) từ https://nodejs.org.
2. Giải nén chương trình, mở **Terminal** và vào thư mục:
   `cd ~/Downloads/autofollow-studio-local` (điều chỉnh đường dẫn).
3. Chạy `./start.sh` (hoặc `node server.js`).
4. Mở **http://127.0.0.1:3000** trong trình duyệt.

Nếu macOS chặn `start.sh` ("permission denied"), hãy chạy
`chmod +x start.sh` một lần, hoặc đơn giản dùng `node server.js`.

### 5.3 Linux

1. Cài Node.js 18+ bằng trình quản lý gói của bạn hoặc từ nodejs.org.
   Kiểm tra bằng `node --version` — phải in ra v18 trở lên.
2. Giải nén, mở terminal trong thư mục, chạy `./start.sh` hoặc
   `node server.js`.
3. Mở **http://127.0.0.1:3000**.

Để giữ nó chạy sau khi đóng terminal, dùng `screen`, `tmux`, hoặc một
dịch vụ systemd chạy `node server.js` trong thư mục chương trình.

### 5.4 Android (Termux)

1. Cài **Termux** (khuyên dùng bản F-Droid).
2. Trong Termux chạy:

   ```sh
   pkg update && pkg install nodejs unzip
   unzip autofollow-studio-local.zip
   cd autofollow-studio-local
   termux-wake-lock
   node server.js
   ```

3. Mở **http://127.0.0.1:3000** trong trình duyệt điện thoại.
4. Giữ Termux mở trong lúc worker chạy. `termux-wake-lock` ngăn
   Android đóng băng nó; cũng hãy tắt tối ưu hóa pin cho Termux trong
   cài đặt Android. Dừng bằng **Ctrl+C** trong Termux.

### 5.5 Docker

Với Docker bạn không cần Node.js trên máy chủ:

```sh
docker compose up -d
# open http://127.0.0.1:3000
```

Cookies và cài đặt của bạn nằm trong `./data` trên máy chủ (gắn vào
container), nên vẫn còn sau khi tạo lại container. Dừng bằng
`docker compose down`. Tập tin compose mặc định chỉ gắn vào
`127.0.0.1`; bỏ tiền tố đó sẽ mở trang ra mạng của bạn — chỉ làm vậy
sau tường lửa hoặc reverse proxy (xem mục 17).

### 5.6 Máy chủ của riêng bạn (VPS / đám mây)

Cài Node.js 18+, giải nén và chạy:

```sh
HOST=0.0.0.0 PORT=3000 node server.js
```

`PORT` đổi cổng (mặc định 3000). `HOST=0.0.0.0` khiến trang truy cập
được từ thiết bị khác. **Cảnh báo:** bất kỳ ai mở được trang đều có thể
dùng cookies của bạn và rút số dư của bạn. Hãy bảo vệ bằng tường lửa,
reverse proxy có HTTPS và xác thực, hoặc đường hầm SSH
(`ssh -L 3000:127.0.0.1:3000 user@server`, rồi giữ `HOST` mặc định).
Đường hầm SSH là lựa chọn an toàn nhất.

## 6. Lần chạy đầu tiên, từng bước

1. Khởi động chương trình (mục 5) và mở http://127.0.0.1:3000.
2. Bạn vào trang **Đăng nhập** (`/login`). Nếu muốn đọc trước, nhấn
   nút hướng dẫn — `/guide` là công khai và không cần đăng nhập.
3. Dán **cookies PR.Social** của bạn (mục 7) và nhấn **Đăng nhập**.
   Chương trình chỉ kiểm tra chúng với PR.Social và lưu cục bộ trong
   `data/config.json`.
4. Một cửa sổ bật lên báo **Kết nối Instagram trước** nếu thiếu cookies
   Instagram. Nhấn **Thêm cookies Instagram** để tới `/cookies`, hoặc
   đóng cửa sổ bằng **×** / **Để sau** — một biểu ngữ sau đó vẫn ở trên
   trang Worker cho đến khi Instagram được kết nối.
5. Trên `/cookies`, dán **cookies Instagram** của bạn và lưu. Không
   kiểm tra tên người dùng; chỉ cần có đủ các khóa cookies bắt buộc.
6. Vào **Worker** (`/worker`), đảm bảo **Auto** đang bật cho Instagram,
   và nhấn **Bắt đầu Auto-Pilot**. Theo dõi nhật ký hoạt động: đã nhận
   nhiệm vụ → đã theo dõi → đang chờ → đang xác nhận → xong, với phần
   thưởng cộng dần.
7. Nhấn **Dừng worker** bất cứ lúc nào. Nó hoàn thành bước hiện tại
   một cách an toàn thay vì cắt ngang một nhiệm vụ.

## 7. Lấy cookies của bạn

Cookies là phiên đăng nhập mà trình duyệt của bạn đã có. Chương trình
này dùng chúng thay cho mật khẩu, nên bạn không bao giờ gõ mật khẩu ở đây.

### Trên máy tính

1. Cài một tiện ích mở rộng xuất cookies trong trình duyệt, ví dụ
   **Cookie-Editor** hoặc **EditThisCookie**.
2. Mở **pr.social**, đăng nhập và đảm bảo đúng tài khoản.
3. Nhấp biểu tượng tiện ích và **Export** (định dạng JSON). Cookies
   được sao chép vào bộ nhớ tạm của bạn.
4. Dán chúng vào chương trình này (trang Đăng nhập cho PR.Social).
5. Lặp lại trên **instagram.com** với tài khoản Instagram đã liên kết
   trên PR.Social, và dán vào ô Instagram trên `/cookies`.

### Trên điện thoại

Dùng trình duyệt hỗ trợ tiện ích mở rộng (ví dụ Quetta, Kiwi hoặc
Mises), đăng nhập pr.social và instagram.com ở đó, xuất bằng tiện ích
cookies và dán theo cách tương tự. Chỉ đăng nhập vào **ứng dụng**
Instagram là chưa đủ — cookies phải đến từ phiên trình duyệt.

### Định dạng được chấp nhận và khóa bắt buộc

- Bản xuất JSON từ tiện ích cookies, **hoặc** văn bản tiêu đề Cookie
  thô (`name=value; name2=value2; …`). Cả hai dùng được cho cả hai trang.
- Cookies PR.Social phải chứa **`token`** (thường còn có `kd`, `door`).
- Cookies Instagram phải chứa **`sessionid`**, **`csrftoken`** và
  **`ds_user_id`**.
- Dán cookies của mỗi trang vào ô riêng của nó — cookies Instagram
  không dùng được cho PR.Social và ngược lại.

Cookies hết hạn khi bạn đăng xuất trên trang, đổi mật khẩu, hoặc sau
vài tuần. Khi đó, hãy xuất cookies mới và dán lại (mục 12). Đừng bao
giờ chia sẻ cookies với bất kỳ ai: chúng mạnh như mật khẩu của bạn.

## 8. Giải thích các trang

- **`/login` — Đăng nhập.** Dán cookies PR.Social để đăng nhập. Có nút
  tới hướng dẫn công khai. Nếu cookies PR.Social đã được lưu, bạn được
  đưa thẳng tới trang Worker.
- **`/worker` — Worker.** Trang chính. Số dư, thu nhập hôm nay, tổng
  đang xét duyệt và đã chi trả; hiện có bao nhiêu nhiệm vụ theo dõi
  Instagram; thẻ điều khiển Auto-Pilot (bật/tắt Auto, Đặt lại, khởi
  động lại sau khi nghỉ, Bắt đầu/Dừng); mọi cài đặt worker; nhiệm vụ
  gần đây; và nhật ký hoạt động trực tiếp có tìm kiếm và xóa. Nếu
  Instagram chưa kết nối, một cửa sổ bật lên (đóng bằng ×) và biểu ngữ
  cố định sẽ nhắc bạn.
- **`/wallet` — Ví.** Số dư PR.Social, các phương thức rút tiền kèm
  mức tối thiểu và phí, địa chỉ đã lưu của bạn, biểu mẫu rút tiền và
  lịch sử giao dịch. Xem mục 11.
- **`/account` — Tài khoản.** Hồ sơ PR.Social của bạn (tên người dùng,
  số dư, thống kê) và tài khoản Instagram đã liên kết trên PR.Social.
  Dùng để xác nhận bạn đã đăng nhập đúng tài khoản.
- **`/cookies` — Cookies.** Thay cookies PR.Social (việc này chuyển
  tài khoản chương trình làm việc cho; worker dừng trước), và
  thêm/thay/xóa cookies Instagram. Giá trị cookies đã lưu không bao giờ
  hiển thị lại — chỉ cho biết đã cài hay chưa.
- **`/guide` — Hướng dẫn.** Trợ giúp từng bước trong chương trình, bằng
  ngôn ngữ của bạn. Công khai: mở mà không cần đăng nhập.

Trên điện thoại, điều hướng là thanh ở dưới; trên máy tính để bàn là
thanh bên. Bộ chọn ngôn ngữ và Đăng xuất ở phía trên.

## 9. Giải thích cài đặt worker

Cài đặt tự lưu khi thay đổi. Tốc độ trễ chỉ đổi được khi worker đã dừng.

- **Auto (thẻ Instagram)** — công tắc bật/tắt tự động hóa Instagram.
  Auto-Pilot chỉ bắt đầu được khi Auto đang bật. Tắt nó sẽ dừng công
  việc Instagram.
- **Đặt lại** — đặt bộ đếm hành động của chu kỳ hiện tại về 0, để lần
  nghỉ tự động tiếp theo đến muộn hơn. Dùng tiết kiệm; nghỉ bảo vệ tài
  khoản của bạn.
- **Tự bắt đầu lại sau khi nghỉ xong** — khi một lần nghỉ hoặc thời
  gian chờ kết thúc, tự khởi động lại worker. Mặc định tắt: sau lần
  nghỉ dài worker vẫn tắt cho đến khi bạn nhấn Bắt đầu.
- **Tốc độ trễ** — khoảng dừng ngẫu nhiên dùng hai lần mỗi nhiệm vụ
  (sau khi theo dõi, trước khi xác nhận; và trước nhiệm vụ tiếp theo):
  - Rất chậm: 22–30 giây
  - Chậm: 15–22 giây
  - **Bình thường: 10–15 giây (khuyên dùng)**
  - Nhanh: 8–10 giây
  - Rất nhanh: 6–8 giây
  Chậm hơn thì nhẹ nhàng hơn với tài khoản Instagram của bạn. Tài khoản
  mới hoặc yếu nên dùng Chậm hoặc Rất chậm.
- **Giới hạn hành động / chu kỳ** (mặc định **50**, khoảng 1–100) —
  bao nhiêu lần theo dõi thành công trước khi worker nghỉ tự động.
- **Nghỉ tự động, phút** (mặc định **60**, khoảng 1–240) — lần nghỉ đó
  kéo dài bao lâu. Sau đó worker tự tiếp tục (hoặc chờ bạn, nếu khởi
  động lại sau khi nghỉ đang tắt và lần nghỉ là thời gian chờ).
- **Tự làm mới danh sách nhiệm vụ** — khi bật, số nhiệm vụ còn sẵn
  trên trang Worker làm mới mỗi 30 giây. Nó không ảnh hưởng worker,
  vốn luôn tải nhiệm vụ mới.
- **Nếu thất bại thì sao?** — điều gì xảy ra khi worker lỗi nhiều lần:
  **Dừng** để nó tắt; **Bắt đầu lại** tự thử lại.
- **Số lần thử lại tối đa** (1–10, mặc định 3) — bao nhiêu lần khởi
  động lại tự động được phép khi chọn "Bắt đầu lại".

Điểm khởi đầu khuyên dùng: tốc độ Bình thường, giới hạn 50, nghỉ 60
phút, tự làm mới bật, Nếu thất bại = Dừng. Hạ giới hạn và chậm lại nếu
Instagram từng cảnh báo tài khoản của bạn.

## 10. Trạng thái và thông báo nhật ký

Nhật ký dùng lời dễ hiểu. Các thông báo phổ biến nhất:

- **Đã nhận nhiệm vụ / Đã theo dõi / Đang xác nhận / Nhiệm vụ xong** —
  chu kỳ bình thường. "Thưởng phiên này" là số bạn kiếm được kể từ khi
  nhấn Bắt đầu.
- **Đã theo dõi rồi** — bạn đã theo dõi tài khoản đó; nhiệm vụ vẫn được
  xác nhận và trả thưởng.
- **Hiện không có nhiệm vụ theo dõi** — PR.Social lúc này không có
  nhiệm vụ cho bạn. Worker chờ và tự kiểm tra lại.
- **PR.Social đang tạm dừng nhiệm vụ (paused)** — PR.Social tạm dừng
  nhiệm vụ Instagram. Không phải lỗi tài khoản; worker chờ và thử lại.
- **Đang kiểm tra lượt theo dõi** — PR.Social đang kiểm tra danh sách
  theo dõi của bạn. Worker chờ 5 phút và tự tiếp tục. Đừng bỏ theo dõi
  tài khoản trong thời gian này.
- **Đã đạt giới hạn theo giờ/ngày** — giới hạn riêng của PR.Social cho
  tài khoản của bạn. Worker nghỉ khoảng số phút đã nêu, rồi tiếp tục.
- **Yêu cầu chúng ta chậm lại (rate limit)** — Instagram hoặc PR.Social
  muốn nhịp chậm hơn. Worker nghỉ và tiếp tục; hãy cân nhắc tốc độ trễ
  chậm hơn.
- **Đã đạt giới hạn hành động / Đang nghỉ / Nghỉ xong** — giới hạn chu
  kỳ và nghỉ tự động của riêng bạn (mục 9) hoạt động như đã cài.
- **Không theo dõi được / bỏ qua nhiệm vụ này** — nhiệm vụ đó thất bại
  (tài khoản riêng tư, đã xóa hoặc bị chặn). Nó bị hủy và worker đi
  tiếp; số dư của bạn không bị hại.
- **Nhiệm vụ cần ảnh chụp màn hình** — nhiệm vụ ảnh chụp màn hình không
  được Auto-Pilot làm; nhiệm vụ bị hủy và bỏ qua.
- **Phiên bị từ chối / cookies hết hạn** — cookies ngừng hoạt động.
  Xuất cookies mới và dán trên `/cookies`, rồi bắt đầu lại.
- **Tạm thời giới hạn hành động theo dõi (soft block)** — Instagram đã
  giới hạn tài khoản của bạn. Cho nó nghỉ vài giờ, rồi dùng tốc độ chậm
  hơn và giới hạn hành động thấp hơn.
- **Đang xét duyệt** (Worker/Ví) — phần thưởng PR.Social vẫn đang kiểm
  tra trước khi thành số dư rút được. Điều này bình thường.

## 11. Ví và rút tiền

1. Mở **Ví** và để nó đồng bộ với PR.Social.
2. Kiểm tra **số dư** và bảng **phương thức**: mỗi phương thức (ví dụ
   USDT BEP-20, USDT TRC-20, TRX, TON, BTC, ETH, SOL — bất cứ thứ gì
   PR.Social cung cấp cho tài khoản của bạn) có mức tối thiểu và phí riêng.
3. Trong biểu mẫu rút tiền, nhập **số tiền** (hoặc "rút tất cả"), chọn
   **phương thức/mạng**, và kiểm tra **địa chỉ đích**. Nó được điền sẵn
   từ địa chỉ PR.Social đã lưu của bạn khi có.
4. **Kiểm tra kỹ địa chỉ và mạng.** Tiền mã hóa gửi tới địa chỉ sai
   hoặc mạng sai không ai khôi phục được.
5. Xác nhận. Yêu cầu đi thẳng tới PR.Social; chương trình này không bao
   giờ chạm vào tiền của bạn.
6. PR.Social có thể **giữ** các khoản rút mới một lúc (giữ an toàn, xác
   nhận email) trước khi trả. Trạng thái và lịch sử trên trang Ví hiển
   thị điều PR.Social báo.

Chỉ rút tới địa chỉ bạn kiểm soát, trên đúng mạng được phương thức nêu
tên. Nếu số dư dưới mức tối thiểu của một phương thức, hãy tiếp tục làm
nhiệm vụ hoặc chọn phương thức có mức tối thiểu thấp hơn.

## 12. Chuyển tài khoản, xóa cookies, đăng xuất

- **Chuyển tài khoản PR.Social:** mở `/cookies`, dán cookies PR.Social
  của tài khoản kia và lưu. Worker dừng trước; sau đó đăng nhập, số dư,
  ví và nhiệm vụ đều thuộc về tài khoản mới. Cookies Instagram giữ
  nguyên — hãy thay cả chúng nếu tài khoản PR.Social mới liên kết
  Instagram khác.
- **Thay cookies Instagram:** dán cookies mới trên `/cookies` và lưu.
  Làm việc này mỗi khi nhật ký báo phiên Instagram bị từ chối.
- **Xóa cookies Instagram:** dùng nút xóa trên `/cookies`. Cửa sổ bật
  lên/biểu ngữ quay lại và worker không bắt đầu được cho đến khi thêm
  cookies mới.
- **Đăng xuất:** dùng **Đăng xuất** ở phía trên. Việc này xóa cookies
  PR.Social đã lưu khỏi máy tính này và dừng worker. Bản thân tài khoản
  PR.Social của bạn không bị đụng tới; đăng nhập lại bất cứ lúc nào
  bằng cách dán cookies.

## 13. Ngôn ngữ

Giao diện, hướng dẫn và nhật ký theo **ngôn ngữ trình duyệt** của bạn
tự động ở lần truy cập đầu. Chọn ngôn ngữ khác thủ công ở phía trên
bất kỳ trang nào; lựa chọn được ghi nhớ trên máy tính này. Có sẵn:
English, Bahasa Indonesia, Русский, Español, Português, Türkçe,
العربية (phải sang trái), हिन्दी, اردو (phải sang trái), বাংলা,
Tiếng Việt, ไทย. Hướng dẫn này được dịch trong thư mục `readme/`.

## 14. Sao lưu và chuyển sang thiết bị khác

Mọi thứ cá nhân nằm trong **`data/config.json`** (cookies, cài đặt,
ngôn ngữ, phương thức/địa chỉ rút tiền gần nhất).

- **Sao lưu:** sao chép thư mục `data/` tới nơi an toàn và riêng tư. Nó
  chứa cookies còn sống — hãy coi bản sao như mật khẩu.
- **Chuyển:** cài chương trình trên thiết bị mới, chạy một lần, dừng
  nó, thay `data/config.json` của nó bằng bản sao của bạn, chạy lại.
  Bạn đăng nhập với cùng tài khoản và cài đặt.
- Đừng chạy cùng cookies trên hai máy cùng lúc; nhiệm vụ có thể va
  chạm và PR.Social/Instagram có thể giới hạn tài khoản.

## 15. Cập nhật lên phiên bản mới

1. Dừng worker và đóng chương trình (Ctrl+C / đóng cửa sổ /
   `docker compose down`).
2. Giải nén phiên bản mới **đè lên** thư mục cũ, thay thế các tập tin,
   nhưng **giữ thư mục `data/`** của bạn nguyên vẹn.
3. Khởi động lại. Cookies, cài đặt và ngôn ngữ vẫn còn đó.

Nếu điều gì trông sai sau khi cập nhật, hãy làm mới cứng trang trình
duyệt (Ctrl+F5) để nó tải các tập tin giao diện mới.

## 16. Dừng và gỡ cài đặt

- **Dừng worker:** nút Dừng trên `/worker`.
- **Dừng chương trình:** Ctrl+C trong terminal của nó, đóng cửa sổ đen
  trên Windows, hoặc `docker compose down` cho Docker.
- **Gỡ cài đặt:** xóa thư mục chương trình. Xóa `data/` bên trong cũng
  xóa cookies đã lưu của bạn khỏi máy tính này. Không có gì khác được
  cài ở bất cứ đâu (không mục registry, không dịch vụ nền), ngoài chính
  Node.js/Docker, thứ bạn có thể giữ lại.

## 17. An toàn và quyền riêng tư

- Cookies chỉ được lưu trong `data/config.json` trên máy của bạn (mode
  tập tin 600 khi được hỗ trợ) và chỉ gửi tới **pr.social** và
  **instagram.com**. Không máy chủ người bán, không thu thập dữ liệu,
  không phân tích.
- Chương trình mặc định gắn vào **127.0.0.1**: chỉ máy tính của riêng
  bạn mở được. `HOST=0.0.0.0` mở nó cho thiết bị khác — bất kỳ ai mở
  được trang đều có thể dùng cookies của bạn và rút số dư của bạn. Hãy
  bảo vệ nó (tường lửa, reverse proxy HTTPS có đăng nhập, đường hầm SSH).
- Đừng bao giờ chia sẻ cookies, ảnh chụp màn hình hiển thị cookies,
  hoặc `data/config.json` với bất kỳ ai, kể cả người tự xưng hỗ trợ.
  Hỗ trợ thật không bao giờ cần cookies của bạn.
- Tự động hóa luôn mang một số rủi ro tài khoản. Dùng độ trễ và nghỉ vừa
  phải, đừng chạy 24/7 ở tốc độ rất nhanh, giữ hồ sơ Instagram đầy đủ
  (ảnh, bài đăng), và dừng vài giờ nếu Instagram cảnh báo hoặc giới hạn
  tài khoản.
- Thu nhập phụ thuộc nguồn nhiệm vụ và quy tắc của PR.Social; chương
  trình này không đảm bảo bất kỳ số tiền nào.

## 18. Khắc phục sự cố

- **"Node.js is not installed" / `node: command not found`** — cài
  Node.js 18+ từ https://nodejs.org, rồi mở terminal **mới** và thử
  lại. Kiểm tra bằng `node --version`.
- **Phiên bản Node quá cũ (dưới 18)** — cập nhật Node.js; phiên bản cũ
  thiếu `fetch` tích hợp mà chương trình này dùng.
- **Cổng 3000 đã được dùng (EADDRINUSE)** — có lẽ một bản sao khác vẫn
  đang chạy; đóng nó, hoặc khởi động ở cổng khác:
  `PORT=3001 node server.js`, rồi mở http://127.0.0.1:3001.
- **Trang không mở** — cửa sổ/terminal chương trình còn mở không? Bạn
  đã dùng `http://127.0.0.1:3000` (không phải https) chưa? Trên máy
  chủ, kiểm tra `HOST`/`PORT` và tường lửa.
- **Đăng nhập từ chối cookies PR.Social** — xuất lại trong lúc đang
  đăng nhập trên pr.social; đảm bảo nội dung dán chứa `token`; đừng dán
  cookies Instagram vào ô PR.Social. Đăng xuất/đăng nhập trên pr.social
  và xuất cookies mới nếu vẫn lỗi.
- **Cookies Instagram bị từ chối khi lưu** — nội dung dán phải chứa
  `sessionid`, `csrftoken` và `ds_user_id`. Xuất từ instagram.com trong
  trình duyệt nơi tài khoản đó đang đăng nhập.
- **Cửa sổ bật lên/biểu ngữ "Kết nối Instagram trước" cứ hiện** —
  cookies Instagram chưa được lưu. Thêm chúng trên `/cookies`; biểu ngữ
  biến mất khi chúng đã được cài.
- **Worker không bắt đầu** — Auto phải bật, cookies Instagram phải đã
  cài, và một tài khoản Instagram phải đã liên kết trên PR.Social (kiểm
  tra `/account`). Đọc các dòng nhật ký đầu; chúng nói thiếu gì.
- **Không có nhiệm vụ trong thời gian dài** — nguồn nhiệm vụ là quyết
  định của PR.Social; trạng thái tạm dừng/giới hạn được xử lý tự động.
  Kiểm tra trực tiếp pr.social để xem có nhiệm vụ cho tài khoản bạn không.
- **Nhiệm vụ thất bại hoặc Instagram giới hạn tài khoản** — nghỉ vài
  giờ, chuyển sang Chậm/Rất chậm, hạ giới hạn hành động, và đảm bảo
  cookies Instagram thuộc tài khoản đã liên kết trên PR.Social.
- **Số dư trông cũ** — mở `/wallet` để đồng bộ, hoặc chờ xác nhận nhiệm
  vụ tiếp theo; thưởng đang xét duyệt chưa phải số dư.
- **Worker Termux dừng khi màn hình tắt** — chạy `termux-wake-lock`,
  tắt tối ưu hóa pin cho Termux, và giữ Termux mở. Một số điện thoại
  còn cần "cho phép hoạt động nền".
- **Trang Docker không mở** — `docker compose ps` để xem nó có chạy
  không, `docker compose logs` để xem lỗi; địa chỉ là
  http://127.0.0.1:3000 trên máy chủ Docker.
- **Quên tài khoản nào đang đăng nhập** — mở `/account`; nó hiển thị tên
  người dùng PR.Social và Instagram đã liên kết.

## 19. Câu hỏi thường gặp

- **Nó có chạy khi máy tính của tôi tắt không?** Không. Nó chạy ở nơi
  bạn khởi động nó: máy tính, điện thoại (Termux), Docker hoặc máy chủ
  của bạn.
- **Tôi đóng thẻ trình duyệt được không?** Được. Worker chạy trong
  chương trình, không trong thẻ. Hãy giữ chính chương trình chạy.
- **Tôi dùng nhiều tài khoản PR.Social được không?** Mỗi lần một tài
  khoản cho mỗi bản sao. Chuyển tài khoản trên `/cookies`, hoặc chạy
  các bản sao riêng trong thư mục riêng với giá trị `PORT` khác nhau
  (và tài khoản Instagram khác nhau). Đừng bao giờ chạy cùng cookies
  hai lần cùng lúc.
- **Nó có làm thích, bình luận hoặc mạng khác không?** Không — chỉ
  nhiệm vụ theo dõi Instagram. Nhiệm vụ ảnh chụp màn hình tự động bị bỏ qua.
- **Mật khẩu của tôi có cần không?** Không bao giờ. Chỉ cookies, lưu cục bộ.
- **Vì sao thưởng vào "đang xét duyệt"?** PR.Social kiểm tra một số
  nhiệm vụ trước khi trả. Chúng chuyển vào số dư khi PR.Social duyệt.
- **Tôi đổi cổng hoặc mở từ điện thoại cùng Wi-Fi được không?**
  `PORT=8080 node server.js` đổi cổng. `HOST=0.0.0.0` mở nó ra mạng
  của bạn — đọc cảnh báo ở mục 17 trước.
- **Đặt lại làm gì?** Nó chỉ đưa bộ đếm chu kỳ hiện tại về 0; nó không
  xóa cookies, cài đặt hay thu nhập.

## 20. Giấy phép

Cung cấp cho người mua tự sử dụng. Không phân phối lại.
