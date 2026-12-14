# Değişim günlüğü

Bu proje [Keep a Changelog](https://keepachangelog.com/) biçimini ve
[Semantic Versioning](https://semver.org/)'ı takip etmeye çalışır. Sürümler
GitHub [Releases](https://github.com/tungarix/takvim/releases) sayfasında
`Takvim.exe` ekiyle yayınlanır.

## [Yayınlanmamış]

## [1.11.1] - 2026-12-14

### Değişti
- Uygulama içi güncelleme, yayınların yeni adresi **github.com/Aktenak** altında da çalışır (depo Aktenak organizasyonuna taşınacak); eski adres de kabul edilmeye devam eder. Başka değişiklik yok.

## [1.11.0] - 2026-11-19

### Eklendi
- **Resmi tatiller**: Türkiye ulusal günleri ve dini bayramlar (2024-2035, 2028+ tahmin) ay/hafta/gün görünümünde okunur şerit olarak; Ayarlar'dan kapatılır. Takvime/`.ics`/senkrona yazılmaz.

### Değişti
- **Yeni görsel dil**: ay hücreleri yuvarlak kart, hafta/gün ızgarası hayalet çizgili, bugün vurgulu; formlar kart gruplu.

### Düzeltildi
- **Ağ kipi**: tarayıcıdan yazma 403 `kaynak_guvensiz` veriyordu; sunucu loopback dışına bağlıyken `Origin == "http://" + Host` artık kabul ediliyor; Host bir IP değilse (alan adı) reddedilir, böylece DNS rebinding ile tarayıcıdan yazma açılmaz.
- **Saat değişimi (DST)**: tüm gün etkinliği taşıma/bölme bitişi geçiş gününde kayıyordu.
- **Görev formu**: ilk yükleme bitmeden `+` düğmesine tıklamak formu açmıyordu (CI'daki kararsız test).

## [1.10.1] - 2026-11-10

### Düzeltildi
- **Hatırlatıcı**: başlığında tipografik kesme işareti (’) olan etkinliğin bildirimi hiç
  gösterilmiyor ve gönderilmiş sayılıyordu; aynı yer hazırlanmış bir başlıkla komut çalıştırmaya
  açıktı. Aşırı büyük "kaç dakika önce" değeri tüm bildirimleri kalıcı susturuyordu (artık en çok
  10 yıl, `hatirlatici_aralik_disi`).
- **Onay kutuları**: odak Vazgeç'teyken Enter onay veriyordu (silme dahil); kutu içindeki
  düğmelerde (Geri yükle, Kopyala) Enter yanlış eylemi çalıştırıyordu; çift tıklamayla açılan
  ikinci kutu birincinin dinleyicisini sızdırıyordu.
- **Izgara**: gece yarısını aşan etkinliğin ertesi gün parçasını sürüklemek/boyutlandırmak
  başlangıcı siliyordu; 24 saati aşan etkinlik düzenlenince ya da silme geri alınınca kısalıyordu;
  tüm gün bloğunu aynı güne bırakmak gereksiz "Taşındı" kaydı yazıyordu.
- **Klavye**: panel düğmelerinde Enter/Del etkinliği düzenliyor/siliyordu; seçili metin varken
  Ctrl+C metni kopyalamıyordu.
- **Hızlı ekleme**: "1.5 saat" tarih (1 Mayıs), "5-10 sayfa" saat aralığı sanılıyordu.
- **Saat değişimi (DST)**: tekrarlı tüm gün etkinlikler geçiş gününde ertesi güne taşıyordu;
  boş zaman hesabı o gün bir saat şaşıyordu.
- **`.ics` dışa aktarma**: tüm gün serilerde EXDATE/RDATE/RECURRENCE-ID artık DATE türünde.
- **Sunucu**: olmayan takvime ekleme ve kötü biçimli girdi yanıtsız bağlantı kopmasına yol
  açıyordu (artık 404 / 400 `gecersiz_istek`).
- **Wi-Fi eşleştirme**: telefonun bağlantısı yanıt yazılırken koparsa oturum açık kalıyordu.
- **Diğer**: aynı anda açılan iki kopya migration'da çakışmıyor; apostroflu Windows yolunda
  otomatik başlatma kısayolu kuruluyor; kısayola ikinci tık büyütülmüş pencereyi küçültmüyor;
  bozuk override (yalnız bitişi olan, başlangıçtan önce) reddediliyor;
  `scripts/exe_guncelleme_dene.py` zorunlu `--sha256` bayrağını veriyor.

## [1.10.0] - 2026-11-07

### Eklendi
- **Otomatik güncelleme (isteğe bağlı)**: ilk açılışta tek seferlik soru ("Yeni sürümler otomatik
  denetlensin mi?"); seçene kadar HİÇBİR ağ isteği yok. Açıksa günde en çok bir kez yalnız
  `api.github.com/repos/tungarix/takvim/releases/latest` sorulur (`ETag` ile; hesap, çerez, kimlik ya da
  veri gönderilmez, tek başlık `User-Agent: Takvim/<sürüm>`). Yalnız "Latest" (taslak/ön sürüm değil) ve
  yalnız daha yüksek sürüm teklif edilir. Kurulumdan önce HER ZAMAN onay istenir; onaydan önce indirme
  yok. İndirilen `Takvim.exe`'nin SHA-256'sı aynı release'in `SHA256SUMS.txt`'iyle eşleşmezse kurulum
  iptal olur ve dosya silinir. Yeni exe eski sürecin bitmesini bekleyip kendini eskisinin yerine koyar
  (`Takvim.eski.exe` yedeği, hata olursa geri alınır ve eski sürüm açılır). ⚙ Ayarlar → Güncellemeler:
  seçim, "Şimdi denetle", "X.Y.Z sürümünü kur", son denetim durumu. Exe yazılabilir olmayan bir
  konumdaysa (Program Files vb.) otomatik kurulum yok: elle indirme bağlantısı gösterilir.
  Sözleşme: `docs/guncelleme.md`.
- **Görünüm seçeneği**: ⚙ Ayarlar → Görünüm: Sistem / Koyu / Açık ("Kâğıt" paleti). Varsayılan Koyu.
- Yeni logo (takvim yaprağı): exe ve tepsi simgesi, kenar çubuğu ve favicon.

### Değişti
- Yazı alt sınırı 12 px, `prefers-reduced-motion` desteği, dokunmatik işaretçide 44 px hedefler.
- Açık temada vurgu `#c2331d` (mockup'taki `#e5412a` kâğıt zeminde AA 4,5:1'in altında kalıyor).
- `scripts/exe_guncelleme_dene.py`: paketli exe'nin kendini değiştirmesini gerçekten dener.
- **Güncelleyiciden önceki kurulumlar (≤ 1.9.0) ilk güncellemeyi bir kez elle yapar.**

## [1.9.0] - 2026-11-03

### Eklendi
- **Wi-Fi ile eşleştirme**: ⚙ Ayarlar → Telefonla senkron → "Wi-Fi ile eşleştir". Aynı ağdaki telefonla
  dosya taşımadan senkron: ekranda QR kod + aynı bağlantının metni (kopyala düğmesiyle) + geri sayım
  çıkar; telefon bağlantıyı açıp verisini gönderince "Telefondan: N etkinlik, M görev, K silme.
  Birleştirilsin mi?" diye sorulur, onaylarsan mevcut senkron birleştirmesiyle birleşir. Bulut, hesap
  ya da kalıcı sunucu yok: eşleştirme ekranı açıkken en çok 3 dakika yaşayan geçici bir HTTPS
  sunucusu çalışır, yalnız özel ağ adresine bağlanır (ev/iş Wi-Fi'ı; `0.0.0.0`'a asla), her
  oturumda yeni kendi imzalı sertifika + 128 bitlik token kullanır; bir IP 5 hatalı denemede engellenir (toplam 50'de oturum kapanır), oturum ilk
  veri gönderiminden sonra kapanır; yavaş istemciler toplam süre ve IP başına 2 bağlantı sınırıyla kesilir. Windows güvenlik duvarı sorarsa "Özel ağlar"a izin ver. Dosya ile
  aktarma yedek yol olarak aynen duruyor. Protokol ve tehdit modeli: `docs/senkron-wifi.md`.
- `scripts/wifi_sunucu_dene.py`: mobil istemciyi uçtan uca denemek için sunucuyu tek komutla
  bağımsız başlatır (yalnız geliştirme; exe'ye girmez).

### Değişti
- Yeni bağımlılık: `cryptography` (oturum başına kendi imzalı TLS sertifikası üretmek için; stdlib'de
  yok). QR çizimi için `qrcode-generator` 1.4.4 (MIT) tek dosya olarak `ui/static/qrcode.js`.
  Alt sınır `>=46.0.6,<51` (bilinen açıklı sürümler dışarıda).
- `Takvim.exe` büyüdü: ~16,96 MB → ~20,75 MB (`cryptography`'nin yerel kütüphaneleri).
- Windows güvenlik duvarı eşleştirmeyi ilk kullanımda sorabilir: **Özel ağlar**'a izin ver
  (Genel ağlar'a gerek yok). Eşleştirme ekranı bunu QR'ın altında da söyler.

### Güvenlik
- Wi-Fi eşleştirme sunucusu yayın öncesi bağımsız bir saldırı incelemesinden geçti
  (`guvenlik/incelemeler/v1.9.0.md`); yüksek bulgu yok, bulunanların hepsi düzeltildi:
- Yavaş (damlatan) istemci artık 8 bağlantı yuvasını tutamıyor: kimliksiz bağlantıya toplam
  10 sn, gövdeye toplam 30 sn sınırı ve kaynak IP başına en çok 2 eşzamanlı bağlantı.
- Ağdaki biri token'sız 5 istekle eşleştirmeyi öldüremiyor: hatalar IP başına sayılır, 5'te
  yalnız o IP engellenir; oturum yalnız tüm IP'lerden toplam 50 hatada kapanır.
- Senkron dosyası doğrulaması CPU yedirmiyor (`FREQ=SECONDLY;COUNT=9000` gibi kayıtlar 5,8 sn
  tutuyordu): dosyada en çok 20.000 etkinlik, sınırlı serilerin toplam 500.000 örneği; Wi-Fi
  yolunda aynı anda tek doğrulama (ikincisi 409). Aynı sınırlar dosya içe aktarmada da geçerli.
- İptal ile birleştirme yarışı kapandı: birleştirme başladıktan sonra İptal yok sayılır.
- Onay süresi (60 sn) POST'un alındığı andan başlıyor; geçici sertifika dosyası silinemezse
  (virüs tarayıcısı) eşleştirme engellenmiyor, çıkışta silinir.
- `cryptography` alt sınırı bilinen açıklı sürümleri dışlayacak şekilde yükseltildi.

## [1.8.0] - 2026-11-03

### Eklendi
- **Telefonla senkron dosyası** (`.takvimsync`): ⚙ Ayarlar → "Telefonla senkron" altında
  "Senkron dosyası oluştur" (tüm takvimlerin, etkinliklerin, görevlerin ve silinenlerin tam
  durumu, tek dosya) ve "Senkron dosyası aç" (başka cihazın dosyasını birleştirir, sonunda
  eklenen/güncellenen/silinen/atlanan sayılarını gösterir). Ağ, hesap ya da sunucu yok:
  dosyayı kendin taşırsın. Birleştirme kayıt kayıt "son yazan kazanır"; silmeler
  korunur (silinen etkinlik başka cihazdaki eski dosyayla geri gelmez); aynı dosyayı
  ikinci kez açmak hiçbir şeyi değiştirmez; hata olursa hiçbir şey değişmez. Biçim ve kurallar
  `docs/senkron.md`'de.
- Veritabanı migration'ı `006_senkron.sql`: takvimlere `uid` ve `updated_at`, silinenleri
  tutan `silinenler` tablosu ve tetikleyiciler. Mevcut takvimlere otomatik uid verilir.
- Mobil uygulama için uyum fixture'ı: `docs/senkron-ornek.takvimsync`,
  `docs/senkron-ornek-olusumlar.json`; `scripts/senkron_ornek_uret.py` ile yeniden üretilir.

### Değişti
- Seri silmeyi geri alınca etkinliğin değişme zamanı şimdiye çekiliyor (başka cihazdaki
  silme geri alınanı ezmesin).
- Açılışta günlük yedek artık veritabanı şeması güncellenmeden ÖNCE alınıyor (eskiden sonra
  alınıyordu; sürüm yükseltmesinde o günün eski şemalı kopyası ezilirdi).

### Güvenlik
- **Uzak başlangıçlı sık tekrarlar uygulamayı dondurmuyor**: yıl 1'den `FREQ=HOURLY` ya da
  geçen aydan `FREQ=SECONDLY` gibi bir seri her görünümde 37-46 sn tutuyordu ve tek bir
  `.ics`/`.takvimsync` kaydıyla kalıcı donma yaratabiliyordu. Kural artık pencerenin yakınındaki
  bir noktadan başlıyor (sonuç aynı).
- **Hiçbir tarihe denk gelmeyen kural reddediliyor** (`BYMONTH=2;BYMONTHDAY=30`): günlük ve
  daha sık frekansta 9999 yılına kadar gün gün taranıp 3-13 sn tutuyordu.
- Çok derin iç içe JSON artık bağlantıyı yanıtsız koparmıyor, kodlu 400 dönüyor. Senkron
  dosyasında etkinlik başına en çok 1000 hatırlatıcı kabul ediliyor.
- Senkron dosyası indirmesi (`GET /api/senkron/disa`) başka sitenin yönlendirmesiyle
  tetiklenemiyor (yazan isteklerle aynı kaynak denetimi).

## [1.7.2] - 2026-10-18

### Değişti
- **Tek ikon seti**: önceki/sonraki ok, arama ve ayarlar düğmeleri yazı tipinden gelen
  karakterler yerine satır içi SVG ikon. Her Windows yazı tipinde aynı çiziliyor.
- **Daha sade yazı ölçeği**: arayüzdeki 12 ayrı yazı boyutu üçe indi (11 / 13 / 20).
  Hafta başlığı 15'ten 20 piksele çıktı.
- Kenar çubuğunda "Takvimler" başlığı kendi listesine yaklaştı; gizlenen takvimin adı
  soluk yazı yerine ikincil renkte, okunur kalıyor.
- Açılışta saat sütunu 07:00 etiketi yarısı kesik görünmeyecek kadar yukarıdan başlıyor;
  "TÜM GÜN" etiketi tek satırda kalıyor.
- Düğme ve giriş alanları aynı yükseklikte (36 piksel).

## [1.7.1] - 2026-10-18

### Değişti
- **Tepside çok daha az bellek**: "kapatınca tepsiye küçült" açıkken pencere artık
  gizlenmiyor, kapanıyor; arayüzü çizen WebView2 de onunla gidiyor ve simgeden
  açınca yeniden kuruluyor. Tepsideyken toplam bellek ~246 MB'tan ~78 MB'a indi
  (paketli exe'de ölçüldü). Hatırlatıcılar etkilenmiyor. "Arka planda çalışıyor" balonu yalnızca
  ilk inişte çıkıyor.

## [1.7.0] - 2026-10-15

### Eklendi
- **Aramada görev durum filtresi**: arama sonuçlarının altında "Tüm görevler / Açık /
  Tamamlanan" düğmeleri var; yalnızca görev sonuçlarını süzer, etkinlik sonuçları
  değişmez. Sunucu tarafı `GET /api/search?q=...&gorev=hepsi|acik|biten`; bilinmeyen
  değer sessizce `hepsi` sayılır. Türkçe ve İngilizce metinler eklendi.

## [1.6.0] - 2026-10-08

### Eklendi
- **Bozuk veritabanından kurtarma**: açılışta veritabanı bozuk çıkarsa Takvim en son
  sağlam yedeği bulup "bu yedeğe dönülsün mü?" diye soruyor. Evet: bozuk dosya
  silinmeden `bozuk-takvim-<zaman>.db` adıyla aynı klasörde kenara alınıyor, yerine
  yedek konuyor. Hayır: hiçbir dosyaya dokunulmuyor. Eskiden yalnızca ham bir hata
  metni çıkıyordu ve kurtarmak için dosyaları elle değiştirmek gerekiyordu.
- **Arama görevleri de buluyor** (başlık ve not; tamamlananlar dahil). Tarihli
  göreve tıklamak o güne götürüyor, plansız görevin formunu açıyor.
- **Ayarlar kutusu günlük dosyasının yerini gösteriyor** (`takvim.log`; hata
  bildirim formu bu dosyayı istiyor).

### Düzeltildi
- **Bozuk veritabanı sağlam yedeğin üstüne yazılıyordu**: bozuk ama açılabilen bir
  veritabanıyla uygulama hiçbir şey demeden açılıyor, günlük yedek o sabahın sağlam
  yedeğini bozuk kopyayla eziyordu; birkaç gün sürse eski sağlam yedekler de
  budanırdı. Artık bozuk veritabanından yedek alınmıyor ("Şimdi yedekle" de bunu
  açıkça söylüyor).
- Saat planlı bir görev aramada hem görev hem etkinlik olarak iki kez çıkmıyor.
- **Yedekten dönüşte şema güncelleniyor**: v1.5.0 öncesi bir yedeğe dönünce görev
  listesi ve hatırlatıcılar susuyordu. Bozuk ama açılabilen bir yedek artık
  reddediliyor (`quick_check` sonucuna bakılıyor, yalnızca hataya değil).
- **Hatırlatıcı dili** Ayarlar'dan değişince bildirimlere hemen yansıyor (`.exe`de hep
  Türkçe kalıyordu); eski tetiklenme kayıtları budanıyor.

### Güvenlik
- **`Host` başlığı denetimi** (DNS rebinding): başka bir sitenin, alan adını
  127.0.0.1'e çözdürüp takvimin tamamını okuyabilmesi kapatıldı.
- **Sürüm güvenlik kapısı**: her sürümden önce önceki sürümden bu yana değişen kod
  güvenlik açısından incelenip `guvenlik/incelemeler/vX.Y.Z.md`'ye yazılıyor.
  `release.yml` bu kayıt yoksa, sonucu `geçti` değilse ya da incelemeden sonra kod
  değiştiyse `.exe`'yi derlemeden durur (`scripts/guvenlik_kapisi.py`, 9 test).

### Altyapı
- **Release, derlenen `.exe`'yi çalıştırıp sınıyor** (`scripts/exe_duman.py`):
  etiket ile `ui/surum.py` aynı mı, exe o sürümü mü bildiriyor, arayüz dosyaları
  pakette mi, şema güncel mi, açılış yedeği alınıyor mu, etkinlik/görev yazılıp
  `.ics`'e çıkıyor mu, gerçek veritabanına dokunuluyor mu. Başarısızsa SHA256 ve
  attestation üretilmeden durur.
- Test sayısı 623 → 775.

## [1.5.0] - 2026-09-30

### Eklendi
- **Görevler**: kenar çubuğunda yapılacaklar listesi. Bir görev üç hâlden biri:
  **plansız**, **gün planlı** ("bugün bir ara yaparım", saatsiz) ya da **belirli
  saatlerde**. Saat planlı görev takvimde onay kutulu bir blok olur (sıradan bir
  etkinlik: taşınır, boyutlanır, çakışma uyarır, hatırlatıcı taşır). Saatsiz görev
  ızgarada, tüm gün şeridinde de, görünmez.
  - Yazıp Enter = plansız görev; **+** ile form ("Ne zaman?" seçimine göre tarih/
    saat/takvim/hatırlatıcı alanları); gruplar: Gecikmiş / Bugün / Yaklaşan /
    Plansız / Tamamlanan.
  - Görevi listeden ızgaraya **sürükleyince** bırakılan saate yerleşir; ay
    görünümünde bir güne bırakmak günü değiştirir.
  - Hızlı ekleme kutusuna `görev: rapor yaz yarın 14:00-15:30`.
  - Tamamlanan görevin bloğu soluk çizilir ve hatırlatıcısı susar.
  - Görevler `.ics` dosyasına `VTODO` olarak yazılıyor ve içe aktarılıyor (yabancı
    uygulamalardan gelen VTODO dahil); önizleme görev sayısını ayrı söylüyor.
  - Silme ve blok silme "Geri al" ile geri alınabiliyor. Bloğu silmek görevi
    silmez, plansıza döner.
  - Yeni tablo `tasks` (`005_gorevler.sql`, ilk açılışta otomatik yedekle
    uygulanır). Testler: `test_gorevler.py`, `test_ui_gorevler.py`,
    `test_gorev_metni.py`, `test_ics_gorev.py` + 16 duman testi → 623 test.

### Değişti
- "Takvim hazır" karşılama perdesi ilk görev eklenince de kapanıyor (ızgarayı
  örtüyordu, görev sürüklenemezdi).
- Etkinlik oluşturmadaki takvim seçimi ve dakika aralığı doğrulaması iç yardımcıya
  alındı (görev bloğu aynı kuralları paylaşıyor); davranış aynı.

### Bilinen sınırlar
- Görevler tekrarlanamaz; alt görev/öncelik/etiket yok.
- Dar pencerede (<1040 px) görev listesi gizli (bloklar ızgarada duruyor).
- `.ics` içe aktarmada var olan UID'li görev güncellenmez (görevlerde SEQUENCE yok).

## [1.4.1] - 2026-09-29

### Eklendi
- **Uygulama sürümü ⚙ Ayarlar kutusunda görünüyor** ("Takvim v1.4.1"):
  önceden hiçbir yerde yazmıyordu, hata bildiren kullanıcı hangi
  `.exe`'yi çalıştırdığını bilemiyordu. Sürümün tek kaynağı artık
  `ui/surum.py`; `pyproject.toml` onu okuyor. Testler: `tests/test_surum.py`
  + 1 duman testi → 469 test.

### Değişti
- **Gün/hafta/ay görünümü tekrarlı serilerde daha hızlı**: her çizimde her
  seri başlangıç tarihinden baştan yürünüyordu, süre serinin yaşıyla
  doğrusal büyüyordu. Kural kümesi artık bellekte saklanıyor
  (`core/recurrence.py`, AGENTS.md kural 66). Ağır bir test verisinde
  (3000 etkinlik + 2 yıllık 150 seri) hafta görünümü 122 → 36 ms, ay
  görünümü 189 → 97 ms; sonuçlar birebir aynı. Testler:
  `tests/test_kural_onbellegi.py` (10) → 467 test.
- CI/release action'ları güncellendi (`checkout`/`setup-python`/
  `upload-artifact` v7, `attest-build-provenance` v4): Node 20
  kullanımdan kaldırma uyarısı kapandı.

## [1.4.0] - 2026-09-26

### Eklendi
- **Türkçe / İngilizce arayüz dili** (⚙ Ayarlar → Dil, varsayılan Türkçe,
  `ayarlar.json` → `dil`): arayüz ya tamamen Türkçe ya tamamen İngilizce.
  Yeni `ui/static/i18n.js` (`TR`/`EN` sözlükleri, `index.html`de `app.js`'ten
  önce yükleniyor), `app.js`te `t()` + dile göre `tr-TR`/`en-GB` yer seçimi,
  `index.html`de `data-i18n*` öznitelikleri, gün/ay adları ve başlıklar için
  sunucu tarafı yerelleştirme (`ui/presenter.py` → `dil` parametresi),
  hatırlatıcı toast'ı dahil (`remind/daemon.py` → `dil`). Sunucu artık hata
  MESAJIYLA birlikte `error_code` da dönüyor (`{"error": ..., "error_code":
  "baslik_bos", ...}`); çeviri istemcide, `error` alanı eski sözleşmeyle
  birebir aynı kalıyor. İSTİSNA: hızlı ekleme kutusu İngilizce modda da
  Türkçe cümle bekliyor (ayrıştırıcı `core/quickadd.py` değişmedi) — README
  §8 "Dil" satırında açıkça yazıyor. İlk kurulumdaki varsayılan takvim adı
  dile göre ("Kişisel"/"Personal"). Testler: `tests/test_dil.py` (18),
  duman testlerine 2 EN senaryo (`tests/test_frontend_smoke.py`, 17 duman
  testi → 456 test).

### Düzeltildi
- **Ayarlar kutusundaki açılır kutular (select) sabit 32px yükseklikteydi**
  — 13px metne satır kutusu (~16px) sığmıyordu, çıkıntılı harfler ("English",
  "Quit the app" gibi uzun İngilizce seçenekler dahil) kutu sınırına
  dayanıyordu. `select.modal-girdi { height: auto; line-height: 1.5 }` ile
  düzeltildi; geometri ölçen bir regresyon testi eklendi (`tests/
  test_frontend_smoke.py`, 18 duman testi → 457 test).

## [1.3.0] - 2026-09-21

### Eklendi
- **Monitör başına (per-monitor) DPI farkındalığı** (`ui/pencere.py`
  `dpi_farkindaligini_ac`, `pencere_ac()`in en başında çağrılıyor) — pywebview
  bunu kendisi ayarlamıyordu, çoklu monitör/farklı ölçekli (%125, %150 vb.)
  kurulumlarda pencere bulanık görünebiliyor ya da bu dosyanın piksel
  matematiği yanlış ölçekte çalışabiliyordu. Windows 10 1703+'ta modern
  `SetProcessDpiAwarenessContext`, olmayan sistemlerde `SetProcessDpiAwareness`
  fallback'i ile (`tests/test_ui_pencere.py`, toplam 436 test).
- Ön yüz duman testlerine 4 yeni senaryo: silme + bildirimden geri alma,
  tekrarlı seride "Bu örneği sil" / "Seriyi tamamen sil" ikisinin birden
  görünmesi, arama kutusunun yeni oluşturulan etkinliği bulması, panelin
  tıklanan etkinliğin gerçek başlık/saatini göstermesi (`tests/
  test_frontend_smoke.py`, toplam 8 duman testi).
- Ön yüz duman testlerine 6 senaryo daha: ay görünümündeki etkinlik bloğunun
  ve "+N daha" düğmesinin klavyeyle açılması, gün listesi satırına tıklamanın
  doğru etkinliği açması, `g`/`h`/`a` görünüm kısayolları, boş bir saate
  tıklayarak yapıştırma (Ctrl+V basmadan), arama şeridinin Escape ile
  kapanması (`tests/test_frontend_smoke.py`, toplam 14 duman testi →
  434 test).
- Ön yüz duman testlerine 1 senaryo daha: arama sonucuna klavyeyle
  (Tab + Enter) gidilebilmesi (`tests/test_frontend_smoke.py`, toplam 15
  duman testi → 435 test).

### Düzeltildi
- **Modal kutularda Tab tuşu artık odağı kutunun dışına kaçırmıyor**
  (`ui/static/app.js` `modalAc`) — önceden Tab, perdenin altında görsel
  olarak gizli kalan arka plan öğelerine geçebiliyordu; klavye/ekran
  okuyucu kullanan biri ekranda görünmeyen bir yere odaklanmış oluyordu.
- **Bildirim kutusuna `aria-live="polite"` eklendi** (`ui/static/app.js`)
  — "Etkinlik eklendi" / "Veri alınamadı" gibi mesajlar önceden yalnızca
  görsel kalıyordu, ekran okuyucu hiç duyurmuyordu.
- **Ay görünümünde etkinlik bloğu ve "+N daha" yalnızca fareyle açılabiliyordu**
  (`<div onclick>`) — klavye/ekran okuyucu kullanan biri ay görünümünde HİÇBİR
  etkinliği açamıyordu. İkisi de artık `<button>`. Gün listesi kutusunun
  konumu da artık tıklama olayının clientX/clientY'si değil, "+N daha"
  düğmesinin kendi konumu (`ui/static/app.js` `gunListesiAc`) — klavyeyle
  (Enter) tetiklenen bir `click`'te clientX/clientY 0 olduğu için kutu
  eskiden ekranın sol üst köşesine fırlıyordu.
- **Kısa/dar bloklarda CSS ile kırpılan başlık artık `title` (araç ipucu)
  olarak da yazılıyor** (zaman ızgarası, ay görünümü, tüm gün şeridi, gün
  listesi) — üzerine gelince tam başlık (ve saat) görünüyor.
- **Arama sonuçları da yalnızca fareyle açılabiliyordu** (`<li onclick>`) —
  aynı sınıf hata ay görünümündeki bloklarda da vardı. `<li>` artık yalnızca
  liste çerçevesi, tıklanabilir yüzey içindeki `<button>` (`ui/static/app.js`
  `aramaYap`).
- README/AGENTS.md'deki eski test sayısı (424) ve AGENTS.md §5'teki "kod
  tanımlayıcıları İngilizce" satırı güncel değildi; ikisi de düzeltildi
  (bkz. AGENTS.md §5, §6). Test sayısı bu değişikliklerle birlikte 435'e
  çıktı.
- `test_klavye_kisayollari_gorunum_degistirir` CI'da yarış koşulu yüzünden
  aralıklı kırılıyordu ("h" tuşundan hemen sonra assert, `yukle()/ciz()`
  asenkron zincirinin bitmesini beklemeden) — diğer adımlarla aynı desende
  düğmenin "secili" sınıfını bekleyecek şekilde düzeltildi. Test sayısı 436.

### Değişti
- **Köşe yarıçapı 0'dan 6px'e çıkarıldı** (`ui/static/style.css` `--yaricap`)
  — tüm kutular (etkinlik blokları, düğmeler, panel, modal, "bugün" rozeti)
  tek bir merkezi değişkenden besleniyor, tek satırlık değişiklik her yere
  otomatik yayıldı. Önceki `0px` değeri "KASITLI: her yerde keskin köşe"
  yorumuyla bilinçli bir karardı; kullanıcı isteğiyle tersine çevrildi.

## [1.2.0] - 2026-09-21

### Eklendi
- Yedekler penceresinde **"Şimdi yedekle"** ve **"Klasörü aç"** artık
  çalışıyor (önceden yalnızca listeleme/geri yükleme vardı).
- Ön yüzün ilk otomatik testleri: gerçek başsız tarayıcıyla (Playwright)
  sayfa açılışı, hızlı ekleme, görünüm geçişi ve çakışma onay kutusunu
  kapsayan 4 duman testi. `app.js` daha önce hiç test edilmiyordu.
- CI: her push/PR'da `ruff` + `mypy` + `pytest` (424 test) + `app.js`
  sözdizimi + ön yüz duman testleri otomatik çalışıyor.

### Değişti
- **Hızlı eklemede çakışma** artık "ekle, sonra bildir + geri al" değil:
  kaydetmeden ÖNCE düzenlenebilir bir onay kutusu açılıyor (Başlık/Tarih/
  Başlangıç/Bitiş/Takvim + "Yine de kaydet / Saati değiştir / Vazgeç").
  Tekrarlı ifadeler bu akışı atlıyor, eski davranış onlarda geçerli.
- **Yedekler penceresi** tek bir açılır listeden, her yedeğin tarihini,
  etkinlik sayısını ve boyutunu gösteren gerçek bir listeye dönüştü.
- README'nin hero ekran görüntüsü yeni tasarımla güncellendi.

## [1.1.0] - 2026-09-21

### Değişti
- **Arayüz baştan tasarlandı** (Claude Design ile üretilen spesifikasyona
  göre, kontrast oranları elle hesaplanıp WCAG AA (4.5:1) karşısında
  doğrulandı): asıl sorun üst çubuğun 1398px'e ihtiyaç duyması,
  varsayılan pencerede (1180px) bile ezilmesiydi. Kök çözüm yapısal --
  ikincil eylemler (İçe/Dışa aktar, Yedekler, Ayarlar, saat dilimi, takvim
  listesi) üst çubuktan kenar çubuğuna taşındı; kenar çubuğuna ana
  görünümden bağımsız gezinen bir mini ay takvimi eklendi. Dar pencerede
  (<1040px) kenar çubuğu ikon rayına iniyor, arama üstten inen bir
  şeride taşınıyor. Renk paleti, köşe yarıçapı, boşluk/tipografi ölçeği
  ve düğme yükseklikleri tek bir belirteç kümesine bağlandı.
- Yakınlaştırma uçlarında (24px–160px saat yüksekliği) blok içeriği
  yoğunluğa göre uyarlanıyor: en sıkışıkta yalnızca başlık, en ferahta
  etkinliğin konumu da görünüyor.

### Eklendi
- **İlk açılış ekranı**: hiç etkinlik yoksa (yalnızca varsayılan
  "Kişisel" takvimle) artık boş bir ızgara yerine "Takvim hazır"
  karşılama ekranı ve üç örnek eylem (Etkinlik ekle / .ics içe aktar /
  Yedekten geri yükle) gösteriliyor; bir etkinlik oluşturulunca
  kendiliğinden kapanıyor.

### Düzeltildi
- Bir etkinliği kopyaladıktan (`Ctrl+C`) sonra tıklanan HER boş saat aynı
  etkinliği yapıştırıyordu, pano yalnızca `Escape` ile ya da yeniden
  kopyalayarak temizleniyordu -- kullanıcı gözünde "sonsuza kadar
  yapıştırma" gibi görünüyordu. Artık bir yapıştırma (tıklama, `Ctrl+V`
  ya da Çoğalt) başarıyla tamamlanınca pano kendiliğinden boşalıyor;
  tekrar yapıştırmak için yeniden kopyalamak gerekiyor.

### Güvenlik
Harici bir API güvenlik denetiminin beş bulgusu da elle (gerçek HTTP
istekleri, ham soketler, ölçülen süreler) doğrulanıp düzeltildi:
- **RRULE hizmet engelleme (DoS)**: `FREQ=SECONDLY` + büyük `COUNT`/`UNTIL`
  içeren bir `.ics`, tek bir istekle sunucuyu dakikalarca kilitleyebiliyordu
  (`COUNT=2.000.000` gerçek istekte 4.9 sn, ay görünümünde sınırsız bir seri
  17 sn). Artık 10.000 örneği aşan seriler içe aktarımda reddediliyor,
  görüntülemede sessizce kırpılıyor.
- **İçe aktarmada dosya yolu okuma**: `POST /api/import` gövdesi, diskte var
  olan bir dosya adına denk gelirse o dosya okunup `/api/export` ile dışarı
  sızdırılabiliyordu (uçtan uca kanıtlandı) -- bu, `icalendar` paketinin
  kendi dosya-yolu sezgisinden kaynaklanıyordu, iki katmanda kapatıldı.
- **Statik dosya sunumunda yol geçişi**: dizin sınırı kontrolü metin öneki
  karşılaştırıyordu; `ui/static` ile aynı önekli bir kardeş dizindeki dosya
  sızdırılabiliyordu (canlı kanıtlandı).
- **Tek istekle sunucu kilitlenmesi**: geçersiz/negatif `Content-Length`
  başlığı, TEK THREAD'li sunucuyu TÜM istemciler için kilitliyordu (ham
  soketle kanıtlandı: ilgisiz bir istek 12 sn zaman aşımına uğradı).
- **Ağa açık, kimlik doğrulamasız API**: `--host` loopback dışına
  ayarlanırsa artık `--ag-erisimine-izin-ver` bayrağı şart.

Ayrıntı: `tests/test_guvenlik.py` (16 yeni test).

## [1.0.2] - 2026-09-20

### Düzeltildi
- Tepsi modunda pencere her kapatıldığında YENİ bir `NotifyIcon` kuruluyordu,
  eskisi `Dispose` edilmiyordu -- "tepsiye in, geri aç, tekrar tepsiye in"
  döngüsü tepside hayalet ikon biriktiriyordu. Artık varsa mevcut ikon
  yeniden kullanılıyor.
- `yedekten_don`'un kenara aldığı `onceki-takvim-*.db` anlık görüntüleri
  düzenli yedeklerin `takvim-*.db` deseninin dışında kaldığı için hiç
  budanmıyordu, her geri yükleme denemesinde bir tam DB kopyası kalıcı
  olarak birikiyordu. Kendi penceresi eklendi (`ONCEKI_SAKLANAN = 5`).

## [1.0.1] - 2026-09-20

### Eklendi
- Klavye panosu: `Ctrl+C` kopyala, `Ctrl+X` kes, `Ctrl+V` yapıştır, `Ctrl+D`
  çoğalt, `Ctrl+Z` görünen "Geri al" bildirimini tetikler.
- Kopyaladıktan sonra boş bir saate **tıklamak** da doğrudan oraya
  yapıştırır (yalnızca `Ctrl+V` değil); normal "Yeni etkinlik" akışına
  dönmek için `Escape` panoyu temizler.
- `Ctrl`+fare tekerleği (trackpad pinch dahil) ile gün/hafta ızgarasını
  yakınlaştır/uzaklaştır (24–160 px/saat); imlecin altındaki saat sabit
  kalır.

### Değişti
- Sürükleyerek taşıma ve boyutlandırmanın yuvarlama adımı 15 dakikadan
  5 dakikaya indirildi. Dakikası dakikasına ayar için etkinliği **Düzenle**
  panelinden saati elle yazmak zaten çalışıyordu, o değişmedi.

### Düzeltildi
- Seri bölme (`split_series` / "Bundan sonrasını değiştir"): EXDATE'li
  `COUNT` serilerinde örnek kaybı, RDATE noktasından bölününce serinin
  kalanının gün kayması.
- Otomatik başlatma açıkken masaüstü kısayolu hiç açılmıyordu (arka plan
  kopyası tek-örnek kilidini tutuyordu); aynı kök sebepten tepsiye
  küçültülmüş pencere de ikinci tıkta açılmıyordu.
- Yedekten geri yükleme, hatırlatıcı arka planda çalışırken sessizce
  başarısız olup "başarılı" dönüyordu.

## [1.0.0] - 2026-09-20

İlk yayın. Yerel-öncelikli, hesapsız, çevrimdışı masaüstü takvim
uygulaması (Windows).

- Gün / Hafta / Ay görünümleri, sürükle-bırak, boyutlandırma
- Tek seferlik, tekrarlı ve tüm gün etkinlikler
- Hızlı ekleme: "yarın 14:00 diş hekimi" yaz, yeter
- `.ics` içe/dışa aktarma (Google/Outlook takviminden geçiş)
- Hatırlatıcılar, sistem tepsisi, otomatik başlatma
- Otomatik yedekleme (son 7 gün saklanır) + geri yükleme arayüzü
- Seri silmede anlık görüntü + tek adımlı geri alma
