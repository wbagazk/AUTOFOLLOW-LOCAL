# AutoFollow Studio Local

PR.Social için kendi Instagram takip worker'ınız, tamamen kendi
bilgisayarınızda, telefonunuzda veya sunucunuzda çalışır. Satıcı
sunucusu yok, telemetri yok, veritabanı yok, API anahtarı yok, lisans
kontrolü yok, `npm install` yok — sadece Node.js 18 veya daha yenisi
ve kendi cookies'iniz.

**Guides / Panduan / Руководства:**
[English](en.md) · [Bahasa Indonesia](id.md) ·
[Русский](ru.md) · [Español](es.md) ·
[Português](pt.md) · [Türkçe](tr.md) ·
[العربية](ar.md) · [हिन्दी](hi.md) ·
[اردو](ur.md) · [বাংলা](bn.md) ·
[Tiếng Việt](vi.md) · [ไทย](th.md)

## İçindekiler

1. [Bu program ne yapar](#1-bu-program-ne-yapar)
2. [Özellikler](#2-özellikler)
3. [Gereksinimler](#3-gereksinimler)
4. [Dosya ağacı](#4-dosya-ağacı)
5. [Kurulum](#5-kurulum)
6. [İlk çalıştırma, adım adım](#6-i̇lk-çalıştırma-adım-adım)
7. [Cookies'inizi alma](#7-cookiesinizi-alma)
8. [Sayfaların açıklaması](#8-sayfaların-açıklaması)
9. [Worker ayarlarının açıklaması](#9-worker-ayarlarının-açıklaması)
10. [Durum ve kayıt mesajları](#10-durum-ve-kayıt-mesajları)
11. [Cüzdan ve çekimler](#11-cüzdan-ve-çekimler)
12. [Hesap değiştirme, cookies kaldırma, çıkış yapma](#12-hesap-değiştirme-cookies-kaldırma-çıkış-yapma)
13. [Dil](#13-dil)
14. [Yedekleme ve başka cihaza taşıma](#14-yedekleme-ve-başka-cihaza-taşıma)
15. [Yeni sürüme güncelleme](#15-yeni-sürüme-güncelleme)
16. [Durdurma ve kaldırma](#16-durdurma-ve-kaldırma)
17. [Güvenlik ve gizlilik](#17-güvenlik-ve-gizlilik)
18. [Sorun giderme](#18-sorun-giderme)
19. [Sık sorulan sorular](#19-sık-sorulan-sorular)
20. [Lisans](#20-lisans)

## 1. Bu program ne yapar

AutoFollow Studio Local, PR.Social'dan Instagram takip görevleri alır,
Instagram cookies'inizi kullanarak hedef hesabı takip eder, doğal
rastgele bir gecikme bekler, görevi PR.Social ile onaylar ve ödülü
PR.Social bakiyenize toplar. Siz durdurana, görevler bitene veya bir
güvenlik sınırı onu dinlendirene kadar bunu otomatik olarak tekrarlar
(Auto-Pilot).

Her şey kendi makinenizde çalışır. Program yalnızca iki yerle konuşur:
**pr.social** (görevler, bakiye, çekimler) ve **instagram.com** (takip
işlemi). Satıcı sunucusu yok, telemetri yok, sürüm kontrolü yok ve API
anahtarı yok. Desteklenen tek ağ Instagram'dır.

## 2. Özellikler

- Instagram takip görevleri için Auto-Pilot, bir seferde bir görev
- PR.Social cookies'inizi yapıştırarak giriş — ekstra hesap yok
- Worker ayarları: gecikme hızı (5 hazır ayar), döngü başına işlem
  sınırı, otomatik dinlenme, otomatik yenileme, başarısızlık
  yönetimi, dinlenmeden sonra yeniden başlatma
- Canlı bakiye, bugünkü kazanç, incelemede ve ödenmiş toplamlar,
  kullanılabilir görev sayısı, aramalı sade dilli etkinlik kaydı
- Cüzdan: bakiye, minimumlarıyla çekim yöntemleri, kaydedilmiş
  adresler, çekim formu ve geçmiş
- Hesap sayfası: PR.Social profili ve bağlı Instagram hesabı
- Cookies sayfası: PR.Social hesabını değiştirme, Instagram
  cookies'i ekleme/kaldırma
- Giriş yapmadan çalışan herkese açık kılavuz sayfası
- Tarayıcı dilinizi izleyen 12 dilde arayüz ve kayıt
- Çok hafif: sıfır bağımlılık, derleme adımı yok, eski bilgisayarlarda
  ve Android telefonlarda (Termux) çalışır
- Duyarlı tasarım; mobilde alt gezinme

## 3. Gereksinimler

- **Node.js 18 veya daha yenisi** (https://nodejs.org adresinden
  ücretsiz) — veya ana bilgisayarda Node.js gerektirmeyen Docker
- pr.social üzerinde bir Instagram hesabı bağlı olan bir PR.Social hesabı
- Bağlı olan aynı Instagram hesabının cookies'i
- Yaklaşık 1 MB disk alanı; çok az RAM ve CPU

`npm install` yok, veritabanı yok, düzenlenecek yapılandırma dosyası yok.

## 4. Dosya ağacı

Arşivi açtıktan sonra program klasörü şöyle görünür:

```text
autofollow-studio-local/
├── README.md               Bu kılavuz (İngilizce)
├── package.json            Program adı, sürüm, Node.js gereksinimi
├── server.js               Tüm yerel web sunucusu — bu dosyayı başlatın
├── start-windows.bat       Windows: başlatmak için çift tıklayın
├── start.sh                macOS / Linux: başlatmak için ./start.sh çalıştırın
├── Dockerfile              Docker görüntüsü oluşturma tarifi
├── docker-compose.yml      Tek komutla Docker başlatma (veriler ./data içinde)
├── .gitignore              data/ klasörünüzü git dışında tutar
├── lib/                    Program mantığı (düzenlemeyin)
│   ├── core.js             PR.Social + Instagram istekleri, cookie ayrıştırma
│   ├── worker.js           Auto-Pilot döngüsü, gecikmeler, dinlenmeler, sınırlar
│   ├── store.js            data/config.json okur/yazar
│   ├── i18n.js             Dil algılama ve çeviri yükleme
│   └── locales/            Arayüz + kayıt metinleri, dil başına bir dosya
│       ├── en.json  id.json  ru.json  es.json  pt.json  tr.json
│       └── ar.json  hi.json  ur.json  bn.json  vi.json  th.json
├── public/                 Tarayıcınızda gösterilen web arayüzü
│   ├── index.html          Sayfa kabuğu
│   ├── app.js              Arayüz mantığı (worker, cüzdan, hesap, …)
│   └── style.css           Biçimlendirme (koyu tema, duyarlı, alt gezinme)
├── readme/                 Bu kılavuzun çevirisi, dil başına bir dosya
│   ├── en.md  id.md  ru.md  es.md  pt.md  tr.md
│   └── ar.md  hi.md  ur.md  bn.md  vi.md  th.md
├── tests/
│   └── app.test.js         Otomatik testler (node --test tests/app.test.js)
└── data/                   İlk çalıştırmada otomatik oluşturulur
    └── config.json         SİZİN cookies'iniz, ayarlarınız, diliniz (mod 600)
```

Sırlarınızı içeren tek dosya `data/config.json` dosyasıdır. Başka bir
cihaza taşımak için yedeğini alın; her şeyi kaldırmak için silin (14 ve
16. bölümlere bakın). Asla kimseyle paylaşmayın.

## 5. Kurulum

### 5.1 Windows

1. https://nodejs.org adresinden Node.js 18+ (LTS) kurun, varsayılanları
   kabul edin.
2. Programı herhangi bir yere açın, örneğin `C:\autofollow-studio-local`.
3. **`start-windows.bat`** dosyasına çift tıklayın. Siyah bir pencere
   açılır ve açık kalır — bu, çalışan programdır. Çalışırken kapatmayın.
4. Tarayıcınızda **http://127.0.0.1:3000** adresini açın.

Windows SmartScreen veya antivirüsünüz sorarsa izin verin: program,
açtığınız klasördeki `server.js` dosyasını çalıştıran Node.js'den
başka bir şey değildir.

### 5.2 macOS

1. https://nodejs.org adresinden Node.js 18+ (LTS) kurun.
2. Programı açın, **Terminal**'i açın ve klasöre gidin:
   `cd ~/Downloads/autofollow-studio-local` (yolu uyarlayın).
3. `./start.sh` çalıştırın (veya `node server.js`).
4. Tarayıcınızda **http://127.0.0.1:3000** adresini açın.

macOS, `start.sh` dosyasını engellerse ("permission denied"), bir kez
`chmod +x start.sh` çalıştırın veya sadece `node server.js` kullanın.

### 5.3 Linux

1. Paket yöneticinizle veya nodejs.org adresinden Node.js 18+ kurun.
   `node --version` ile kontrol edin — v18 veya daha yüksek yazmalıdır.
2. Arşivi açın, klasörde bir terminal açın, `./start.sh` veya
   `node server.js` çalıştırın.
3. **http://127.0.0.1:3000** adresini açın.

Terminali kapattıktan sonra da çalışmaya devam etmesi için `screen`,
`tmux` veya program klasöründe `node server.js` çalıştıran bir systemd
hizmeti kullanın.

### 5.4 Android (Termux)

1. **Termux**'u kurun (F-Droid sürümü önerilir).
2. Termux'ta şunları çalıştırın:

   ```sh
   pkg update && pkg install nodejs unzip
   unzip autofollow-studio-local.zip
   cd autofollow-studio-local
   termux-wake-lock
   node server.js
   ```

3. Telefon tarayıcınızda **http://127.0.0.1:3000** adresini açın.
4. Worker çalışırken Termux'u açık tutun. `termux-wake-lock`,
   Android'in onu dondurmasını engeller; Android ayarlarında Termux
   için pil iyileştirmesini de kapatın. Termux'ta **Ctrl+C** ile durdurun.

### 5.5 Docker

Docker ile ana bilgisayarda Node.js'e ihtiyacınız yoktur:

```sh
docker compose up -d
# http://127.0.0.1:3000 adresini açın
```

Cookies'iniz ve ayarlarınız ana bilgisayardaki `./data` içinde yaşar
(kapsayıcının içine bağlanır), bu yüzden kapsayıcı yeniden
oluşturulduğunda da kalırlar. `docker compose down` ile durdurun.
Compose dosyası varsayılan olarak yalnızca `127.0.0.1` adresine
bağlanır; bu öneki kaldırmak sayfayı ağınıza açar — bunu yalnızca bir
güvenlik duvarı veya ters proxy arkasında yapın (17. bölüme bakın).

### 5.6 Kendi sunucunuz (VPS / bulut)

Node.js 18+ kurun, arşivi açın ve çalıştırın:

```sh
HOST=0.0.0.0 PORT=3000 node server.js
```

`PORT` bağlantı noktasını değiştirir (varsayılan 3000).
`HOST=0.0.0.0`, sayfayı diğer cihazlardan erişilebilir yapar.
**Uyarı:** sayfayı açabilen herkes cookies'inizi kullanabilir ve
bakiyenizi çekebilir. Bir güvenlik duvarı, HTTPS ve kimlik doğrulamalı
bir ters proxy veya bir SSH tüneli ile koruyun
(`ssh -L 3000:127.0.0.1:3000 user@server`, sonra varsayılan `HOST`
değerini koruyun). SSH tüneli en güvenli seçenektir.

## 6. İlk çalıştırma, adım adım

1. Programı başlatın (5. bölüm) ve http://127.0.0.1:3000 adresini açın.
2. **Giriş yap** (`/login`) sayfasına gelirsiniz. Önce okumak
   isterseniz kılavuz düğmesine basın — `/guide` herkese açıktır ve
   giriş gerektirmez.
3. **PR.Social cookies'inizi** yapıştırın (7. bölüm) ve **Giriş yap**
   düğmesine basın. Program bunları yalnızca PR.Social ile kontrol eder
   ve yerel olarak `data/config.json` içinde saklar.
4. Instagram cookies'i eksikse **Önce Instagram'ı bağlayın** diyen bir
   açılır pencere çıkar. `/cookies` sayfasına gitmek için **Instagram
   cookies'i ekle** düğmesine basın veya açılır pencereyi **×** /
   **Sonra** ile kapatın — Instagram bağlanana kadar Worker sayfasında
   bir banner kalır.
5. `/cookies` sayfasında **Instagram cookies'inizi** yapıştırın ve
   kaydedin. Kullanıcı adı kontrolü yapılmaz; yalnızca gerekli cookie
   anahtarlarının bulunması gerekir.
6. **Worker** (`/worker`) sayfasına gidin, Instagram için **Otomatik**
   seçeneğinin açık olduğundan emin olun ve **Auto-Pilot'ı başlat**
   düğmesine basın. Etkinlik kaydını izleyin: görev alındı → takip
   edildi → bekleniyor → onaylanıyor → bitti, ödüller birikiyor.
7. İstediğiniz zaman **Worker'ı durdur** düğmesine basın. Bir görevi
   yarıda kesmek yerine geçerli adımı güvenle bitirir.

## 7. Cookies'inizi alma

Cookies, tarayıcınızın zaten sahip olduğu giriş oturumudur. Bu program
şifreniz yerine bunları kullanır, bu yüzden burada asla şifre yazmazsınız.

### Bilgisayarda

1. Tarayıcınıza bir cookie dışa aktarma uzantısı kurun, örneğin
   **Cookie-Editor** veya **EditThisCookie**.
2. **pr.social** adresini açın, giriş yapın ve doğru hesap olduğundan
   emin olun.
3. Uzantı simgesine tıklayın ve **Export** (JSON biçimi) seçeneğini
   kullanın. Cookies panonuza kopyalanır.
4. Bunları bu programa yapıştırın (PR.Social için Giriş yap sayfası).
5. PR.Social'da bağlı olan Instagram hesabıyla **instagram.com**
   adresinde tekrarlayın ve `/cookies` sayfasındaki Instagram kutusuna
   yapıştırın.

### Telefonda

Uzantıları destekleyen bir tarayıcı kullanın (örneğin Quetta, Kiwi veya
Mises), orada pr.social ve instagram.com adreslerine giriş yapın,
cookie uzantısıyla dışa aktarın ve aynı şekilde yapıştırın. Instagram
**uygulamasında** giriş yapmış olmak yeterli değildir — cookies bir
tarayıcı oturumundan gelmelidir.

### Kabul edilen biçimler ve gerekli anahtarlar

- Bir cookie uzantısından JSON dışa aktarımı **veya** ham Cookie
  başlığı metni (`name=value; name2=value2; …`). İkisi de iki site için
  çalışır.
- PR.Social cookies'i **`token`** içermelidir (genellikle `kd`,
  `door` da olur).
- Instagram cookies'i **`sessionid`**, **`csrftoken`** ve
  **`ds_user_id`** içermelidir.
- Her sitenin cookies'ini kendi kutusuna yapıştırın — Instagram
  cookies'i PR.Social için çalışmaz, tersi de çalışmaz.

Cookies, siteden çıkış yaptığınızda, şifrenizi değiştirdiğinizde veya
birkaç hafta sonra süresi dolar. Bu olduğunda yeni cookies dışa aktarın
ve tekrar yapıştırın (12. bölüm). Cookies'i asla kimseyle paylaşmayın:
şifreniz kadar güçlüdürler.

## 8. Sayfaların açıklaması

- **`/login` — Giriş yap.** Giriş yapmak için PR.Social cookies'ini
  yapıştırın. Herkese açık kılavuza bir düğme içerir. PR.Social
  cookies'i zaten kayıtlıysa doğrudan Worker sayfasına götürülürsünüz.
- **`/worker` — Worker.** Ana sayfa. Bakiye, bugünkü kazanç, incelemede
  ve ödenmiş toplamlar; şu anda kaç Instagram takip görevinin
  kullanılabilir olduğu; Auto-Pilot kontrol kartı (Otomatik
  açık/kapalı, Sıfırla, dinlenmeden sonra yeniden başlat,
  Başlat/Durdur); tüm worker ayarları; son görevler; ve aramalı ve
  temizlemeli canlı etkinlik kaydı. Instagram bağlı değilse, × ile
  kapatılabilen bir açılır pencere ve kalıcı bir banner size hatırlatır.
- **`/wallet` — Cüzdan.** PR.Social bakiyesi, minimumları ve
  ücretleriyle çekim yöntemleri, kaydedilmiş adresleriniz, çekim formu
  ve işlem geçmişi. 11. bölüme bakın.
- **`/account` — Hesap.** PR.Social profiliniz (kullanıcı adı, bakiye,
  istatistikler) ve PR.Social'da bağlı Instagram hesabı. Doğru
  hesapla giriş yaptığınızı doğrulamak için kullanın.
- **`/cookies` — Cookies.** PR.Social cookies'ini değiştirin (bu,
  programın çalıştığı hesabı değiştirir; worker önce durur) ve
  Instagram cookies'ini ekleyin/değiştirin/kaldırın. Kaydedilmiş
  cookie değerleri asla geri gösterilmez — yalnızca kurulu olup
  olmadıkları gösterilir.
- **`/guide` — Kılavuz.** Programın içinde, dilinizde adım adım yardım.
  Herkese açık: giriş yapmadan açılır.

Mobilde gezinme bir alt çubuktur; masaüstünde bir yan çubuk. Dil seçici
ve Çıkış yap üsttedir.

## 9. Worker ayarlarının açıklaması

Ayarlar değiştirildiğinde otomatik kaydedilir. Gecikme hızı yalnızca
worker dururken değiştirilebilir.

- **Otomatik (Instagram kartı)** — Instagram otomasyonu için
  açık/kapalı düğmesi. Auto-Pilot yalnızca Otomatik açıkken
  başlayabilir. Kapatmak Instagram işini durdurur.
- **Sıfırla** — geçerli döngünün işlem sayacını 0'a sıfırlar, böylece
  sonraki otomatik dinlenme daha geç gelir. Ölçülü kullanın;
  dinlenmeler hesabınızı korur.
- **Dinlenme bitince otomatik olarak yeniden başlat** — bir dinlenme
  veya bekleme süresi bittiğinde worker'ı kendi kendine yeniden
  başlatır. Varsayılan olarak kapalıdır: uzun bir dinlenmeden sonra
  siz Başlat'a basana kadar worker kapalı kalır.
- **Gecikme hızı** — görev başına iki kez kullanılan rastgele duraklama
  (takip ettikten sonra, onaylamadan önce; ve sonraki görevden önce):
  - Çok yavaş: 22–30 saniye
  - Yavaş: 15–22 saniye
  - **Normal: 10–15 saniye (önerilir)**
  - Hızlı: 8–10 saniye
  - Çok hızlı: 6–8 saniye
  Daha yavaş, Instagram hesabınıza daha naziktir. Yeni veya zayıf
  hesaplar Yavaş veya Çok yavaş kullanmalıdır.
- **İşlem sınırı / döngü** (varsayılan **50**, aralık 1–100) — worker
  otomatik bir dinlenme almadan önce kaç başarılı takip.
- **Otomatik dinlenme, dakika** (varsayılan **60**, aralık 1–240) — bu
  dinlenmenin ne kadar sürdüğü. Sonrasında worker kendi kendine devam
  eder (veya dinlenmeden sonra yeniden başlatma kapalıysa ve dinlenme
  bir bekleme süresi idiyse sizi bekler).
- **Görev listesini otomatik yenile** — açıkken, Worker sayfasındaki
  kullanılabilir görev sayısı her 30 saniyede yenilenir. Worker'ın
  kendisini etkilemez; worker her zaman yeni görevler yükler.
- **Başarısız olursa?** — worker tekrar tekrar başarısız olduğunda ne
  olur: **Durdur** kapalı bırakır; **Yeniden başlat** otomatik olarak
  tekrar dener.
- **En fazla deneme** (1–10, varsayılan 3) — "Yeniden başlat"
  seçildiğinde kaç otomatik yeniden başlatmaya izin verilir.

Önerilen başlangıç noktası: Normal hız, sınır 50, dinlenme 60 dakika,
otomatik yenileme açık, Başarısız olursa = Durdur. Instagram hesabınızı
bir gün uyarırsa sınırı düşürün ve yavaşlayın.

## 10. Durum ve kayıt mesajları

Kayıt sade kelimeler kullanır. En yaygın mesajlar:

- **Görev alındı / Takip edildi / Onaylanıyor / Görev bitti** — normal
  döngü. "Oturum ödülü", Başlat'a bastığınızdan beri kazandığınızdır.
- **Zaten takip ediliyor** — o hesabı zaten takip ediyordunuz; görev
  yine de onaylanır ve ödenir.
- **Şu anda takip görevi yok** — PR.Social'ın şu anda sizin için görevi
  yok. Worker bekler ve kendi kendine tekrar kontrol eder.
- **PR.Social görevleri duraklatıyor (paused)** — PR.Social Instagram
  görevlerini geçici olarak duraklattı. Hesap hatası değildir; worker
  bekler ve tekrar dener.
- **Takipler kontrol ediliyor** — PR.Social takip listenizi kontrol
  ediyor. Worker 5 dakika bekler ve otomatik devam eder. Bu sürede
  hesapları takipten çıkmayın.
- **Saatlik/günlük sınıra ulaşıldı** — PR.Social'ın hesabınız için
  kendi sınırı. Worker belirtilen dakika kadar dinlenir, sonra devam eder.
- **Yavaşlamamızı istedi (hız sınırı)** — Instagram veya PR.Social daha
  yavaş bir tempo istiyor. Worker dinlenir ve devam eder; daha yavaş
  bir gecikme hızı düşünün.
- **İşlem sınırına ulaşıldı / Dinleniyor / Dinlenme bitti** — kendi
  döngü sınırınız ve otomatik dinlenmeniz (9. bölüm) ayarlandığı gibi
  çalışıyor.
- **Takip edilemedi / bu görev atlanıyor** — o tek görev başarısız oldu
  (gizli, silinmiş veya engellenmiş hesap). İptal edilir ve worker
  devam eder; bakiyeniz zarar görmez.
- **Görevin ekran görüntüsüne ihtiyacı var** — ekran görüntüsü
  görevleri Auto-Pilot tarafından yapılmaz; görev iptal edilir ve atlanır.
- **Oturum reddedildi / cookies süresi doldu** — cookies çalışmayı
  bıraktı. Yeni cookies dışa aktarın ve `/cookies` sayfasına
  yapıştırın, sonra tekrar başlayın.
- **Takip işlemleri geçici olarak sınırlandı (yumuşak engel)** —
  Instagram hesabınızı sınırladı. Birkaç saat dinlendirin, sonra daha
  yavaş bir hız ve daha düşük bir işlem sınırı kullanın.
- **İncelemede** (Worker/Cüzdan) — PR.Social'ın çekilebilir bakiyeye
  dönüşmeden önce hâlâ kontrol ettiği ödüller. Bu normaldir.

## 11. Cüzdan ve çekimler

1. **Cüzdan**'ı açın ve PR.Social ile senkronize olmasına izin verin.
2. **Bakiyeyi** ve **yöntemler** tablosunu kontrol edin: her yöntemin
   (örneğin USDT BEP-20, USDT TRC-20, TRX, TON, BTC, ETH, SOL —
   PR.Social hesabınıza ne sunuyorsa) kendi minimumu ve ücreti vardır.
3. Çekim formunda **tutarı** girin (veya "tümünü çek"), **yöntemi/ağı**
   seçin ve **hedef adresi** kontrol edin. Varsa kayıtlı PR.Social
   adresinizden önceden doldurulur.
4. **Adresi ve ağı iki kez kontrol edin.** Yanlış adrese veya yanlış
   ağa gönderilen kripto kimse tarafından kurtarılamaz.
5. Onaylayın. İstek doğrudan PR.Social'a gider; bu program paranıza
   asla dokunmaz.
6. PR.Social, ödemeden önce yeni çekimleri bir süre **tutabilir**
   (güvenlik tutması, e-posta onayı). Cüzdan sayfasındaki durum ve
   geçmiş, PR.Social'ın bildirdiğini gösterir.

Yalnızca kontrol ettiğiniz bir adrese, yöntemin adlandırdığı tam ağda
çekim yapın. Bakiye bir yöntemin minimumunun altındaysa, görevlerde
çalışmaya devam edin veya daha düşük minimumlu bir yöntem seçin.

## 12. Hesap değiştirme, cookies kaldırma, çıkış yapma

- **PR.Social hesabını değiştirme:** `/cookies` sayfasını açın, diğer
  hesabın PR.Social cookies'ini yapıştırın ve kaydedin. Worker önce
  durur; sonra giriş, bakiye, cüzdan ve görevlerin hepsi yeni hesaba
  ait olur. Instagram cookies'i olduğu gibi kalır — yeni PR.Social
  hesabının bağlı Instagram'ı farklıysa onları da değiştirin.
- **Instagram cookies'ini değiştirme:** `/cookies` sayfasına yenilerini
  yapıştırın ve kaydedin. Kayıt, Instagram oturumunun reddedildiğini
  söylediğinde bunu yapın.
- **Instagram cookies'ini kaldırma:** `/cookies` sayfasındaki kaldırma
  düğmesini kullanın. Açılır pencere/banner geri gelir ve yeni cookies
  eklenene kadar worker başlayamaz.
- **Çıkış yap:** üstteki **Çıkış yap** seçeneğini kullanın. Bu,
  kaydedilmiş PR.Social cookies'ini bu bilgisayardan kaldırır ve
  worker'ı durdurur. PR.Social hesabınızın kendisine dokunulmaz;
  cookies yapıştırarak istediğiniz zaman tekrar giriş yapın.

## 13. Dil

Arayüz, kılavuz ve kayıt ilk ziyarette **tarayıcı dilinizi** otomatik
izler. Herhangi bir sayfanın üstünden elle başka bir dil seçin; seçim
bu bilgisayarda hatırlanır. Kullanılabilir: English, Bahasa Indonesia,
Русский, Español, Português, Türkçe, العربية (sağdan sola), हिन्दी,
اردو (sağdan sola), বাংলা, Tiếng Việt, ไทย. Bu kılavuz `readme/`
klasöründe çevrilmiştir.

## 14. Yedekleme ve başka cihaza taşıma

Kişisel olan her şey **`data/config.json`** içindedir (cookies, ayarlar,
dil, son çekim yöntemi/adresi).

- **Yedekleme:** `data/` klasörünü güvenli ve özel bir yere kopyalayın.
  Canlı cookies içerir — kopyaya bir şifre gibi davranın.
- **Taşıma:** programı yeni cihaza kurun, bir kez başlatın, durdurun,
  onun `data/config.json` dosyasını kopyanızla değiştirin, tekrar
  başlatın. Aynı hesaplar ve ayarlarla giriş yapmış olursunuz.
- Aynı cookies'i iki makinede aynı anda çalıştırmayın; görevler
  çakışabilir ve PR.Social/Instagram hesabı sınırlayabilir.

## 15. Yeni sürüme güncelleme

1. Worker'ı durdurun ve programı kapatın (Ctrl+C / pencereyi kapatın /
   `docker compose down`).
2. Yeni sürümü eski klasörün **üzerine** açın, dosyaları değiştirin ama
   **`data/` klasörünüzü** dokunulmadan koruyun.
3. Tekrar başlatın. Cookies, ayarlar ve dil hâlâ oradadır.

Güncelledikten sonra bir şey yanlış görünürse, yeni arayüz dosyalarını
yüklemesi için tarayıcı sayfasını sert yenileyin (Ctrl+F5).

## 16. Durdurma ve kaldırma

- **Worker'ı durdurma:** `/worker` sayfasındaki Durdur düğmesi.
- **Programı durdurma:** terminalinde Ctrl+C, Windows'ta siyah pencereyi
  kapatın veya Docker için `docker compose down`.
- **Kaldırma:** program klasörünü silin. İçindeki `data/` klasörünü
  silmek, kaydedilmiş cookies'inizi de bu bilgisayardan siler. Başka
  hiçbir şey hiçbir yere kurulmadı (kayıt defteri girdisi yok, arka
  plan hizmeti yok), tutabileceğiniz Node.js/Docker'ın kendisi dışında.

## 17. Güvenlik ve gizlilik

- Cookies yalnızca makinenizdeki `data/config.json` içinde saklanır
  (desteklendiğinde dosya modu 600) ve yalnızca **pr.social** ve
  **instagram.com** adreslerine gönderilir. Satıcı sunucusu yok,
  telemetri yok, analiz yok.
- Program varsayılan olarak **127.0.0.1** adresine bağlanır: yalnızca
  kendi bilgisayarınız açabilir. `HOST=0.0.0.0` onu diğer cihazlara
  açar — sayfayı açabilen herkes cookies'inizi kullanabilir ve
  bakiyenizi çekebilir. Koruyun (güvenlik duvarı, girişli HTTPS ters
  proxy, SSH tüneli).
- Cookies'i, cookies gösteren ekran görüntülerini veya
  `data/config.json` dosyasını destek olduğunu iddia edenler dahil
  kimseyle asla paylaşmayın. Gerçek desteğin cookies'inize asla
  ihtiyacı olmaz.
- Otomasyon her zaman bir miktar hesap riski taşır. Ölçülü gecikmeler
  ve dinlenmeler kullanın, çok hızlı hızda 7/24 çalıştırmayın,
  Instagram profilinizi eksiksiz tutun (fotoğraf, gönderiler) ve
  Instagram hesabı uyarır veya sınırlarsa birkaç saat durun.
- Kazançlar PR.Social görev arzına ve kurallarına bağlıdır; bu program
  tarafından hiçbir tutar garanti edilmez.

## 18. Sorun giderme

- **"Node.js kurulu değil" / `node: command not found`** —
  https://nodejs.org adresinden Node.js 18+ kurun, sonra **yeni** bir
  terminal açın ve tekrar deneyin. `node --version` ile kontrol edin.
- **Node sürümü çok eski (18'in altında)** — Node.js'i güncelleyin; eski
  sürümlerde bu programın kullandığı yerleşik `fetch` yoktur.
- **3000 bağlantı noktası zaten kullanımda (EADDRINUSE)** — başka bir
  kopya muhtemelen hâlâ çalışıyor; onu kapatın veya başka bir bağlantı
  noktasında başlatın: `PORT=3001 node server.js`, sonra
  http://127.0.0.1:3001 adresini açın.
- **Sayfa açılmıyor** — program penceresi/terminali hâlâ açık mı?
  `http://127.0.0.1:3000` kullandınız mı (https değil)? Bir sunucuda
  `HOST`/`PORT` ve güvenlik duvarını kontrol edin.
- **Giriş, PR.Social cookies'ini reddediyor** — pr.social'da giriş
  yapmışken tekrar dışa aktarın; yapıştırmanın `token` içerdiğinden
  emin olun; Instagram cookies'ini PR.Social kutusuna yapıştırmayın.
  Hâlâ başarısız olursa pr.social'da çıkış/giriş yapın ve yeni cookies
  dışa aktarın.
- **Instagram cookies'i kaydederken reddedildi** — yapıştırma
  `sessionid`, `csrftoken` ve `ds_user_id` içermelidir. O hesabın giriş
  yaptığı bir tarayıcıda instagram.com adresinden dışa aktarın.
- **"Önce Instagram'ı bağlayın" açılır penceresi/bannerı görünmeye
  devam ediyor** — Instagram cookies'i henüz kaydedilmedi. Bunları
  `/cookies` sayfasına ekleyin; kuruldüklarında banner kaybolur.
- **Worker başlamıyor** — Otomatik açık olmalı, Instagram cookies'i
  kurulu olmalı ve PR.Social'da bir Instagram hesabı bağlı olmalıdır
  (`/account` sayfasını kontrol edin). İlk kayıt satırlarını okuyun;
  neyin eksik olduğunu söylerler.
- **Uzun süre görev yok** — görev arzı PR.Social'ın kararıdır;
  duraklatılmış/sınırlandırılmış durumlar otomatik yönetilir.
  Hesabınız için görev olup olmadığını görmek için pr.social adresini
  doğrudan kontrol edin.
- **Görevler başarısız oluyor veya Instagram hesabı sınırlıyor** —
  birkaç saat dinlenin, Yavaş/Çok yavaş seçeneğine geçin, işlem
  sınırını düşürün ve Instagram cookies'inin PR.Social'da bağlı hesaba
  ait olduğundan emin olun.
- **Bakiye eski görünüyor** — senkronize etmek için `/wallet` sayfasını
  açın veya sonraki görev onayını bekleyin; incelemedeki ödüller henüz
  bakiye değildir.
- **Ekran kapalıyken Termux worker'ı duruyor** — `termux-wake-lock`
  çalıştırın, Termux için pil iyileştirmesini kapatın ve Termux'u açık
  tutun. Bazı telefonlar ayrıca "arka plan etkinliğine izin ver"
  seçeneğine ihtiyaç duyar.
- **Docker sayfası açılmıyor** — çalışıp çalışmadığını görmek için
  `docker compose ps`, hatalar için `docker compose logs`; adres,
  Docker ana bilgisayarında http://127.0.0.1:3000 adresidir.
- **Hangi hesabın giriş yaptığını unuttunuz** — `/account` sayfasını
  açın; PR.Social kullanıcı adını ve bağlı Instagram'ı gösterir.

## 19. Sık sorulan sorular

- **Bilgisayarım açık olmadan çalışır mı?** Hayır. Başlattığınız yerde
  çalışır: bilgisayarınız, telefonunuz (Termux), Docker veya sunucunuz.
- **Tarayıcı sekmesini kapatabilir miyim?** Evet. Worker programda
  çalışır, sekmede değil. Programın kendisini çalışır durumda tutun.
- **Birkaç PR.Social hesabı kullanabilir miyim?** Kopya başına bir
  seferde bir tane. `/cookies` sayfasından hesap değiştirin veya farklı
  `PORT` değerleriyle (ve farklı Instagram hesaplarıyla) ayrı
  klasörlerde ayrı kopyalar çalıştırın. Aynı cookies'i asla aynı anda
  iki kez çalıştırmayın.
- **Beğeni, yorum veya diğer ağları yapar mı?** Hayır — yalnızca
  Instagram takip görevleri. Ekran görüntüsü görevleri otomatik atlanır.
- **Şifrem gerekli mi?** Asla. Yalnızca yerel olarak saklanan cookies.
- **Ödüller neden "incelemede" durumuna gitti?** PR.Social bazı
  görevleri ödemeden önce kontrol eder. PR.Social onayladığında
  bakiyeye geçerler.
- **Bağlantı noktasını değiştirebilir veya aynı Wi-Fi'daki telefonumdan
  açabilir miyim?** `PORT=8080 node server.js` bağlantı noktasını
  değiştirir. `HOST=0.0.0.0` onu ağınıza açar — önce 17. bölümdeki
  uyarıyı okuyun.
- **Sıfırla ne yapar?** Yalnızca geçerli döngü sayacını sıfırlar;
  cookies'i, ayarları veya kazançları silmez.

## 20. Lisans

Alıcının kendi kullanımı için sağlanmıştır. Yeniden dağıtmayın.
