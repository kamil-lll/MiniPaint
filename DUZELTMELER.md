# MiniPaint — Hata Avı Raporu

`paint.cpp` üzerinde yapılan inceleme, otomatik kullanıcı senaryoları
(fare/klavye makroları, `WM_COMMAND` ile doğrudan menü komutları, GDI
tutamaç sayımı, dosya biçimi doğrulaması) ve düzeltmeler.
Hepsi derlenmiş `minipaint.exe` içinde.

## Bulunan ve düzeltilen hatalar

### 1. "Kopyala" yüzen seçim varken TÜM tuvali kopyalıyordu
`PanoyaKopyala()` önce yüzen içeriği tuvale demirliyor, sonra kopyalanacak
dikdörtgeni `g.secimAktif` üzerinden seçiyordu. `SecimUygula()` bu bayrağı
sıfırladığı için kopyalama her zaman tam tuvali alıyordu.

* Belirti: yapıştırdıktan sonra Ctrl+C → panoya seçili bölge yerine tüm resim.
* Düzeltme: seçim dikdörtgeni demirlemeden **önce** saklanıyor ve tuval
  sınırlarına kırpılıyor.
* Doğrulama: pano DIB boyutu — ilk kopyada 190×140, yapıştırma sonrası
  tekrar kopyalamada da **190×140** (önceden tuval boyutuna sıçrıyordu).

### 2. Esc, yapıştırmayı iptal etmek yerine tuvale işliyordu
Esc işleyicisi yüzen seçimi her durumda "eski yerine geri koy" mantığıyla
`g.secimEv` noktasına blit ediyordu. Kesme/taşıma için doğru olan bu davranış,
panodan yapıştırmada içeriği kalıcı hale getiriyordu.

* Düzeltme: `g.secimYapisti` bayrağı. Yapıştırmada Esc içeriği bırakır;
  kesme/taşımada eski yerine geri koyar. Ayrıca iptal edilen yapıştırmanın
  boş geri alma kaydı `GecmisPop()` ile atılıyor.
* Doğrulama: yapıştırma öncesi ve Esc sonrası ekran görüntüleri **piksel
  piksel aynı** (fark: 0 piksel).

### 3. Dolgu (flood fill) büyük tuvallerde bellek yetersizliğinden çalışmıyordu
Yığın, tuval boyutuna göre `W*H*POINT` olarak tek parça ayrılıyordu:
8192×8192 için **~512 MB**. Ayrıma başarısız olunca fonksiyon sessizce
`false` dönüyor, kullanıcı "dolgu hiçbir şey yapmadı" görüyordu.

* Düzeltme: 1024 elemanla başlayıp gerektikçe ikiye katlanan dinamik yığın.

### 4. Durum çubuğu araç adını tek harfe kırpıyordu (29 dilin hepsi)
`M_DURUM_FMT` içinde `%s` kullanılıyordu, ama MinGW/msvcrt'nin `swprintf`'i
geniş karakterli fonksiyonlarda `%s`'i **dar** dize sanıyor. Sonuç: "Kalem"
yerine "K".

* Kanıt (aynı derleyiciyle ölçüldü):
  `swprintf(b,L"Tool: %s",L"Kalem")` → `Tool: K`
  `swprintf(b,L"Tool: %ls",L"Kalem")` → `Tool: Kalem`
* Düzeltme: 29 dilin tamamında biçim dizesindeki `%s` → `%ls`.
* Doğrulama: durum çubuğu artık
  `Tool: Pencil   Color: #000000   Size: 3   Zoom: 100%   ...` yazıyor.

## İncelenip temiz bulunan alanlar

* **GDI/USER tutamaçları:** 100 vuruş + 40 geri al/yinele döngüsünde GDI
  89 → 155'te sabitlendi (155 = 32 adımlık geri alma tamponunun kendi
  bitmap'leri), USER 22'de sabit. Sızıntı yok.
* **Geri alma sınırı:** 45 vuruş → 45 geri al → 45 yinele sonucu başlangıç
  görüntüsüyle **piksel piksel aynı**; 32 kayıtlık halka kaydırma mantığı
  bozulma üretmiyor.
* **Boyut değişimi + geri alma:** 1024×1024 hazır boyuta geçiş, ardından
  Geri Al → önceki görüntü ve boyut **birebir** geri geliyor (fark 0 piksel).
* **36 aracın tamamı** tek tek seçilip tuvale vuruş yapıldı: çökme yok.
* **29 dilin tamamı** menüden seçildi: çökme yok. Metin tablosu statik olarak
  da denetlendi — her dilde tam **110** girdi var, kayma yok.
* **20 efektin tamamı** `WM_COMMAND` ile çalıştırıldı: çökme yok, 2–38 ms.
  Ayrıca dolgu + Negatif efekti uçtan uca doğrulandı (tuval siyah → beyaz).
* **Dosya biçimleri:** PNG, BMP, GIF, TIFF, JPEG, ICO kaydedildi; hepsi aynı
  boyutta (1102×493) ve içerikte açıldı. ICO'nun elle yazılan ICONDIR+PNG
  zarfı geçerli.
* **Bellek denetimleri:** BMP/pano yükleyicilerinde boyut ve veri uzunluğu
  doğrulaması var (8192 sınırı, `biSize`/`bfOffBits` kontrolleri).
* **Derleyici:** `-Wall -Wextra -Wshadow` ile uyarı yok.

## Açık kalan / denenmemiş riskler

* 4096×4096 tuvalde performans ölçülmedi (hazır boyutlar en fazla 1024×1024;
  özel boyut penceresi otomatik test edilemedi).
* Referans katmanı (saydam kâğıt) akışı denenmedi — dosya seçme penceresi
  nedeniyle otomatikleştirilemedi.
* 20 efektin görsel kalitesi tek tek gözle değerlendirilmedi (yalnızca
  çalışma/çökmeme ve iki efeklin doğruluğu).
* Metin aracının 512 karakterden uzun girişlerde kırpılması tasarım sınırı
  olarak duruyor (hata değil, sınır).
