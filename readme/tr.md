# AutoFollow Studio Local

Kendi bilgisayarınızda, kendi PR.Social takip worker'ınız.

[English](en.md) · [Bahasa Indonesia](id.md) · [Русский](ru.md) · [Español](es.md) · [Português](pt.md) · [Türkçe](tr.md) · [العربية](ar.md) · [हिन्दी](hi.md) · [اردو](ur.md) · [বাংলা](bn.md) · [Tiếng Việt](vi.md) · [ไทย](th.md)

## Bu program nedir?

AutoFollow Studio Local kendi bilgisayarınızda veya sunucunuzda çalışır. PR.Social'dan Instagram takip görevleri alır, cookies'inizle hesabı takip eder, görevi onaylar ve ödülü toplar. Satıcıya hiçbir şey gönderilmez: cookies'iniz makinenizde kalır ve yalnızca pr.social ve instagram.com ile konuşur.

## Kurulum ve başlatma

Node.js 18 veya daha yenisi gerekir. Programı açın, klasöründe bir terminal açın ve çalıştırın: node server.js — sonra tarayıcınızda http://127.0.0.1:3000 adresini açın. Windows kullanıcıları start-windows.bat dosyasına çift tıklayabilir. Docker ve Android (Termux) talimatları readme klasöründedir.

### Gereksinimler

Node.js 18 veya üzeri. npm install yok, veritabanı yok.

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

Docker ile ana bilgisayarda Node.js gerekmez:

```sh
docker compose up -d
# http://127.0.0.1:3000
```

### Android (Termux)

Termux'u kurun, sonra:

```sh
pkg update && pkg install nodejs unzip
unzip autofollow-studio-local.zip
cd autofollow-studio-local
termux-wake-lock
node server.js
# http://127.0.0.1:3000
```

Worker çalışırken Termux'u açık tutun. Android'in dondurmaması için önce termux-wake-lock çalıştırın.

## Cookies'inizi alın

Tarayıcınızda pr.social ve instagram.com'da giriş yapın. Bir cookie dışa aktarma uzantısı kurun (örneğin Cookie-Editor), siteyi açın, cookies'i JSON olarak dışa aktarın ve buraya yapıştırın. Ham Cookie başlık metnini de yapıştırabilirsiniz. PR.Social cookies'inin “token”a ihtiyacı var; Instagram'ın sessionid, ds_user_id ve csrftoken'a ihtiyacı var.

## Giriş yap

PR.Social cookies'inizi giriş sayfasına yapıştırın. Program bunları yalnızca PR.Social ile kontrol eder ve yerel olarak data/config.json içinde saklar. Daha sonra PR.Social hesabını değiştirmek için Cookies sayfasından cookies'i değiştirin.

## Worker'ı çalıştırın

Instagram cookies'ini ekleyin, Otomatiki açın, sonra Auto-Pilot'ı başlat'a basın. Worker bir seferde bir görev alır, takip eder, rastgele bir gecikme bekler, PR.Social ile onaylar ve sonraki göreve geçer. Worker'ı durdur ile istediğiniz zaman durdurun.

## Ayarlar sade bir dille

Gecikme hızı, işlemler arasındaki duraklamadır — Normal önerilir. İşlem sınırı / döngü, dinlenmeden önce kaç başarılı takip yapıldığıdır. Otomatik dinlenme, bu dinlenmenin ne kadar sürdüğüdür; sonrasında worker kendi kendine devam eder. “Dinlenme bitince otomatik yeniden başlat” da aynı şeyi yapar. Başarısız olursa: Durdur, worker'ı kapalı bırakır; Yeniden başlat, seçtiğiniz sayıya kadar tekrar dener.

## Cüzdan ve çekimler

Cüzdan sayfası PR.Social bakiyenizi, minimumlarıyla çekim yöntemlerini, kaydedilmiş adresleri ve geçmişi gösterir. Çekim yapmak için tutarı girin, bir yöntem seçin, adresi iki kez kontrol edin ve onaylayın. PR.Social, yeni çekimleri ödemeden önce bir süre tutabilir.

## Güvende kalın

Cookies şifreniz gibidir: asla paylaşmayın ve güvenmediğiniz web sitelerine asla yapıştırmayın. Bu program varsayılan olarak 127.0.0.1'e bağlanır, bu yüzden yalnızca bilgisayarınız açabilir. Kendi sunucunuzda HOST=0.0.0.0 ile çalıştırırsanız, bir güvenlik duvarı veya ters proxy ile koruyun — sayfayı açabilen herkes cookies'inizi kullanabilir. Instagram hesabınızı korumak için ölçülü gecikmeler ve dinlenmeler kullanın.

## Yaygın sorunlar

“Cookies süresi doldu”: sitede tekrar giriş yapın ve yeni cookies yapıştırın. “Görev yok”: PR.Social bazen görevleri duraklatır veya saatlik sınırlar — worker bekler ve kendi kendine tekrar dener. “Instagram sınırladı”: hesabı birkaç saat dinlendirin ve daha yavaş bir gecikme kullanın. “Takipler kontrol ediliyor”: PR.Social takip listenizi kontrol ediyor; worker 5 dakika bekler ve otomatik devam eder.

## Dil

Arayüz, tarayıcı dilinizi otomatik takip eder. Sayfanın üstünden elle de bir dil seçebilirsiniz; seçiminiz bu bilgisayarda hatırlanır.

## Güncelleme

Yeni sürümü indirin, eski klasörün üzerine çıkarın ve data/ klasörünüzü koruyun — çerezleriniz ve ayarlarınız kalır.
