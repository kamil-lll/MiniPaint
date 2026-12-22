# MiniPaint v2.3 — Hata Düzeltme Güncellemesi

Bu oturumda `paint.cpp` baştan sona incelendi; kaynağı doğrudan içeren bir test
koşucusuyla (scratchpad: `mp_test.cpp`, 961 kontrol) davranışlar sınandı,
bulunan hatalar düzeltildi ve `minipaint.exe` + `kaynak.o` yeniden üretildi.
Önceki rapor (`DUZELTMELER.md`) olduğu gibi korunmuştur; bu dosya onun devamıdır.

Sürüm: **v2.2 → v2.3** (29 dilde "Hakkında" metni ve dosya başı yorumu).

## Bulunan ve düzeltilen hatalar

### 1. Eğri aracında kontrol noktası önizlemesi fareyi izlemiyordu
* Belirti: iki ucu sürükleyip bıraktıktan sonra imleç gezdirilince eğri
  önizlemesi donuk kalıyordu; ancak pencere başka bir sebeple yeniden
  boyanınca güncelleniyordu.
* Neden: `WM_MOUSEMOVE` işleyicisi `egriAsama == 2` durumunda geçersiz kılma
  yapmıyordu.
* Düzeltme: `g.arac == ARAC_EGRI && g.egriAsama == 2` iken `InvalidateRect`
  çağrılıyor.
* Doğrulama: fare hareketinden sonra güncelleme bölgesi tüm istemci alanı
  (`0,0,1134,701`) oluyor; testte hem 1. hem 2. aşamada `WM_PAINT` önizleme
  yolu çökmeden çalıştı, önizleme tuvali değiştirmedi.

### 2. Esc, çizilmekte olan seçimi iptal etmiyordu; taşıma sırasında iptal yoktu
* Belirti: seçim dikdörtgenini sürüklerken Esc hiçbir şey yapmıyor, fare
  bırakılınca seçim yine oluşuyordu. Taşıma sürerken Esc, kesilen içeriği
  eski yerine geri koymuyordu.
* Düzeltme: `VK_ESCAPE` işleyicisi artık `secimTanimla` (iptal + `ReleaseCapture`
  + `SecimSerbest`) ve `secimTasima` (`ReleaseCapture`; ardından mevcut geri
  koyma / yapıştırma iptali mantığı) durumlarını da ele alıyor.
* Doğrulama: Esc sonrası `secimTanimla == false`, `secimAktif == false`, fare
  yakalaması bırakıldı, sonraki hareketlerle hayalet seçim oluşmadı; taşıma
  iptalinde tuval başlangıç haliyle piksel piksel aynı.

### 3. Yarım kalmış çokgen / eğri, belge komutlarından sonra da yaşıyordu
* Belirti: çokgen aracıyla nokta koyduktan sonra "Temizle", "Yeni", efekt,
  döndürme, boyut değiştirme veya menüden "Geri Al" çalıştırılınca yeni
  belgeye ilk tıkta **eski noktadan çizgi** çekiliyor, üstelik yeni çokgen
  kendi geri alma kaydını açmıyordu.
* Düzeltme: `KomutHazirlik()` yardımcısı eklendi (`MetniUygula` +
  `SecimUygula` + `egriAsama = 0` + `cokgenSayi = 0`). `WM_COMMAND` ve
  Ctrl+Z / Ctrl+Y yollarındaki 14 ortak nokta bu yardımcıyı çağırıyor.
* Doğrulama: "Temizle" sonrası ilk tık eski noktaya çizgi çekmiyor; yeni
  çokgen kendi geçmiş kaydını açıyor (kayıt sayısı 3).

### 4. Metin aracı: kutu yazı boyu, tuvale uygulanan boyla uyuşmuyordu
* Belirti: %100 yakınlaşmada kutu 21 px, uygulanan yazı 17 px (kalınlık 3);
  yakınlaşma değiştikçe fark büyüyordu (ör. %150'de kutu 31 px, uygulanan
  yine 17 px).
* Düzeltme: `MetinBaslat` artık uygulanan boyu (`8 + kalinlik*3`) yakınlaşım
  oranıyla ölçekliyor (en az 12 px). Böylece yazılan ile uygulanan aynı görünür.
* Doğrulama: %100'de `lfHeight = -17`, %150'de `-26` (formüle birebir uygun).

### 5. Kaydetme: klasör adında nokta varsa uzantı eklenmiyordu
* Belirti: `C:\resim.v2\manzara` gibi bir yolda dosya adında uzantı olmasa
  bile "uzantı var" sanılıyor; uzantı eklenmiyor ve dosya uzantisiz **BMP**
  olarak kaydediliyordu.
* Düzeltme: `KaydetUzantisiEkle()` yardımcısı — uzantı yalnızca dosya adı
  kısmında aranıyor (`\` ve `/` sonrası).
* Doğrulama: `C:\resim.v2\manzara` + filtre 4 → `...\manzara.jpg`;
  `C:\resim.v2\manzara.png` değişmiyor; grup 1 → `.png`, `/` içeren yollar dahil.

### 6. BMP kaydetme, yazma hatalarını yok sayıyordu
* Belirti: disk dolu / izin yok gibi durumlarda yarım kalan dosya için bile
  "kaydedildi" deniyordu (`WriteFile` dönüşleri ve `GetDIBits` denetlenmiyordu).
* Düzeltme: `GetDIBits` sonucu ve her `WriteFile` çağrısının yazılan bayt
  sayısı doğrulanıyor; hata halinde yarım dosya silinip `false` dönülüyor.

### 7. BMP yükleme: bozuk başlık alanları
* `bfOffBits` en az 54 (dosya + bilgi başlığı) olmalı — değilse reddediliyor.
* `biHeight == INT_MIN` iken `-biHeight` taşması: aralık denetimi
  (`biWidth` 1..8192, `biHeight` ±8192, 0 hariç) bunu da kapsıyor.

### 8. Pano yapıştırma: BITMAPV4/V5 başlık ve INT_MIN taşması
* Belirti: `biSize = 124` (V4/V5) başlıklı CF_DIB'de `bi.bmiHeader = *bh`
  yalnız 40 bayt kopyalıyor ama `biSize` 124 kalıyordu; `SetDIBits` yerel
  `BITMAPINFO` nesnesinin ötesini okuyordu (tanımsız davranış).
* Düzeltme: her iki yolda da `bi.bmiHeader.biSize = sizeof(BITMAPINFOHEADER)`
  (başlık 40 bayta indirgenir). `biHeight == INT_MIN` taşması aralık
  denetimiyle engellendi.
* Doğrulama: V4 başlıklı 24-bit DIB (6×4) başarıyla yapıştırıldı, renkler doğru.

### 9. Yakınlaşımda tuval kenarı hizalama (%150 gibi oranlarda)
* `Ekran2Tuval` sıfıra doğru kırpıyordu; %150'de tuvalin 1 px soluna tıklamak
  `(0,0)` sayılıyordu. `floor` kullanılarak düzeltildi (panX−1 → cx = −1).

### 10. Referans katmanı: DC açılamazsa bitmap sızıntısı
* `ReferansYukle` içinde `CreateCompatibleDC` başarısız olursa DIB section
  silinip vazgeçiliyor (eskiden bitmap sahipsiz kalıyordu).

### Küçük düzeltmeler
* `ArayuzCiz` içindeki eskimiş yorum: "iki satır" → "dört satır".

## Test özeti (scratchpad koşucusu: 961 kontrol, 0 hata; ardışık koşular kararlı)

* Dolgu: iç alan, dış alan, aynı renge dolgu (kayıt açmaz), sınır dışı.
* Büyük tuval: 3000×3000 dolgu 31–47 ms (dinamik yığın); 4096×2160 tuvalde
  çizgi çizimi + geri alma doğru çalıştı.
* Geri al / yinele: 40 kayıtlık halka, 40 geri + 40 yinele = son görüntü.
* Döndürme / aynalama (yatay, dikey): içerik + boyut ve geri alma.
* 20 efekt × 7 küçük tuval (1×1, 2×2, 3×3, 1×5, 5×1, 16×9, 9×16): çökme yok,
  her efekt tek kayıt bıraktı, geri alma birebir; negatif/kanal değişimi/gri
  tonlama bilinen değerlerle doğrulandı.
* Fırça ve şekiller: koordinat ±9999, kalınlık 1/2/5/40, simetri açık/kapalı,
  sıfır boyutlu şekiller — çökme yok.
* Seçim: tanımla → kopyala (40×40 DIB) → yapıştır → Esc iptali (geçmiş
  kaydı atılır, tuval aynı) → taşı → bırak → geri al; kes → taşı → Esc eski
  yerine koyar; Delete; yuzen seçim varken kopyala yine 40×40.
* Biçimler: BMP, PNG, JPEG, GIF, TIFF, ICO kaydet → yükle; kayıpsızlar piksel
  piksel aynı, kayıplılar tolerans içinde; ICO ortalanmış kare.
* Bozuk dosya / bozuk pano: eksik BMP ve bellek boyutundan büyük iddia eden
  CF_DIB reddedildi, mevcut tuval ve geçmiş bozulmadı.
* Metin aracı: yazı tuvale işlendi, tek geçmiş kaydı, geri alma; boş metin
  kayıt açmadı; kutu yazı boyu %100 ve %150'de doğrulandı.
* 36 aracın tamamı mesaj akışıyla (bas/taşı/bırak, sağ tuş, Esc) çalıştırıldı.
* Menü taraması: 20 efekt, 8 hazır tuval boyutu (hepsi geri alınabilir),
  döndürme/aynalama, Temizle/Yeni + geri alma, görünüm anahtarları, tüm
  yakınlaşım adımları, izgara, referans opaklık, 29 dil (başlık ve durum
  çubuğu biçimi), kılavuz penceresi aç/kapa.
* Çizim sürerken `WM_PAINT`: 14 şekil × dolu/boş önizleme tuvali
  değiştirmiyor, bırakınca şekil çiziliyor; eğri önizlemesi her iki aşamada.
* Yakınlaşım / kaydırma / izgara ile tam boyama (11 yakınlaşım adımı).
* Derleyici: `g++ 16.2 -std=c++17 -O2 -Wall -Wextra -Wshadow` → uyarı yok.

## Canlı uygulama kontrolü (scratchpad kopyası)

* Açılış, arayüz çizimi (36 araç 4 satır, palet, kontroller, durum çubuğu).
* Fare mesajlarıyla iki kalem vuruşu → Negatif efekti (siyah tuval, beyaz
  çizgiler) → Geri Al (özgün hal) → Dil: Türkçe (menüler, araç adları, durum
  çubuğu "Araç: Kalem ... Kalınlık: 3 Yaklaşım: 100%").
* Temiz kapanış: çıkış kodu 0, `minipaint.ini` aynı içerikle yazıldı.
* Yeni `minipaint.exe`, test edilen derlemeyle birebir aynı (SHA-256).

## Derleme

```
windres kaynak.rc -O coff -o kaynak.o
g++ -std=c++17 -O2 -s -municode -mwindows paint.cpp kaynak.o -o minipaint.exe ^
    -lole32 -loleaut32 -luuid -lwindowscodecs -lcomdlg32 -lgdi32 -luser32 -lmsimg32
```

`kaynak.o` ikonu ve güncel `paint.cpp` metnini (kaynak kodu görüntüleyicisi
için) taşıyor; bu yüzden `paint.cpp` her değiştiğinde yeniden üretilmelidir.

## Açık kalan / tasarım notları

* ICO kaydı, simge biçimi gereği görüntüyü 256 px'e kadar kareye oturtup
  ortalar (tasarım).
* Panodan yapıştırılmış yuzen seçim varken Delete bir şey yapmaz; iptal için
  Esc kullanılır (davranış değiştirilmedi).
* 4096×4096 performansı bu turda ölçülmedi (dolgu 3000×3000'de 31–47 ms).
