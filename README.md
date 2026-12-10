# Görüntü Tabanlı Kalite Kontrol Sistemi

Üretim hattında kamera görüntüsünden hatalı ürünü bulan, hatanın yerini gösteren ve kararı PLC'ye ileten bir
kalite kontrol uygulaması. Python ile yazıldı; ekran kartı olmadan sıradan bir dizüstü bilgisayarda çalışır.

> Bu depo tanıtım amaçlıdır; kaynak kod özeldir. Canlı gösterim ya da kod incelemesi için iletişime geçebilirsiniz.

![Hat ekranı: bant benzetiminde parçalar art arda kontrol ediliyor](docs/hat_bant_benzetimi.gif)

*Bant benzetimi: parça banda gelir, kadrajda durunca kendiliğinden kontrol edilir, OK / NOK kararı ekranda ve
Modbus TCP ile hatta verilir. (Kayıt gerçek süreden yaklaşık 2 kat hızlı.)*

**İçindekiler:** [Ne işe yarar?](#ne-işe-yarar) · [Öne çıkan özellikler](#öne-çıkan-özellikler) ·
[1. Kontrol](#1-kontrol-fotoğrafı-yükle-kararı-ve-hatanın-yerini-gör) · [2. Öğret](#2-öğret-yeni-ürünü-öğretmek) ·
[3. Hat](#3-hat-bant-benzetimi-adım-adım) · [4. Akış](#4-akış-kod-yazmadan-kontrol-tarifi-kurmak) ·
[5. Araçlar](#5-araçlar-tek-tek-ne-işe-yarar) · [6. Rapor](#6-rapor-kayıtlar-süreç-izleme-hata-yeri-haritası) ·
[Nasıl çalışıyor?](#nasıl-çalışıyor) · [Kurulum](#kurulum-ve-çalıştırma) ·
[Teknolojiler](#kullanılan-teknolojiler) · [Durum ve sınırlar](#durum-ve-sınırlar)

---

## Ne işe yarar?

Görsel kalite kontrolde asıl zorluk veridir: iyi çalışan bir hatta hatalı parça azdır ve her hata türü önceden
bilinmez. Hatalı örneklerden öğrenen yöntemler, hiç görmedikleri bir hatayı kaçırabilir. Sahada karar yalnız doğru
değil, hızlı, açıklanabilir ve hatla bağlantılı olmalıdır.

Bu sistem bu yüzden **yalnız sağlam ürün fotoğraflarından öğrenir**, ondan sapan her şeyi hata sayar, hatanın yerini
ısı haritasıyla gösterir ve kararı doğrudan hatta iletir. Ölçü, kod, yazı, sayım, renk gibi kurala bağlı kontroller
için ayrı araçlar ve bunları kod yazmadan birleştiren bir **akış kurucu** da vardır.

## Öne çıkan özellikler

| | |
|---|---|
| **Az örnekle öğrenme** | 20-30 sağlam ürün fotoğrafıyla öğrenen anomali tespiti; hatalı örnek gerekmez. |
| **Hata yeri ve türü** | Hatanın yeri ısı haritasıyla gösterilir; ikinci bir model hata türünü (çizik, leke, eksik parça…) tahmin eder. |
| **Açıklanabilir karar** | "Neden NOK?" bölümü şüpheli bölgeyi en benzer sağlam örnekle yan yana gösterir. |
| **Üç karar** | OK / NOK dışında sınıra çok yakın durumlar için **"emin değilim"**: parça sessizce geçmez, operatöre gider. |
| **Kurallı kontroller** | mm ölçüm, geometri (kaliper), şablon eşleme, var / yok, barkod / QR / DataMatrix, yazı okuma, parça sayma, renk, baskı, doku, blob analizi, hareket takibi, teknik çizimle (DXF) karşılaştırma. |
| **Akış kurucu** | Kontrol adımlarını blok olarak bağlayıp kod yazmadan kontrol tarifi kurma; koşullu dallar ve değişkenler. |
| **Hat bağlantısı** | Görüntüden otomatik tetik, PLC'ye Modbus TCP ile OK / NOK sinyali, robot için tutma noktası ve açı. |
| **Kayıt ve rapor** | Her karar, hatalı görüntü ve hata haritası kaydedilir; süreç izleme (SPC), Excel / CSV dışa aktarma. |
| **Hız** | ONNX Runtime ile hızlandırılmış çıkarım; ekran kartı olmadan fotoğraf başına yaklaşık 0,2-0,6 sn. |

---

> **Aşağıdaki tüm ekran görüntüleri bu proje için üretilmiş yapay (sentetik) fotoğraflarla alındı:** kartondan
> dişli, plaka, conta, kumaş, tepside pul / somun / vida, etiket, braket gibi. Ekranlardaki sayılar yalnız bu yapay
> örneklere aittir; gerçek üretim başarımı değildir.

Uygulama altı sayfadan oluşur: **Kontrol**, **Öğret**, **Hat**, **Akış**, **Araçlar**, **Rapor**.

## 1. Kontrol: fotoğrafı yükle, kararı ve hatanın yerini gör

Gelen fotoğraf, ön işlenmiş hali (ürün bulunur, kırpılır, ışığı düzeltilir) ve ısı haritası yan yana gösterilir
(kırmızı = sağlamdan en çok sapan bölge). Karar başlığında hata türü ve modelin ne kadar emin olduğu yazar.

![Kontrol: NOK kararı, ön işleme ve ısı haritası](docs/kontrol/1_isi_haritasi.jpg)

**"Neden NOK?"**: şüpheli bölge, öğretilen sağlamlar içinden en benzer örnekle ve aradaki farkla yan yana gösterilir.
Operatör kararın gerekçesini görür; karar yanlışsa tek tıkla düzeltir, sistem bundan öğrenir.

![Neden NOK: şüpheli bölge, en benzer sağlam örnek ve fark görüntüsü](docs/kontrol/2_neden_nok.jpg)

<details>
<summary><b>Toplu kontrol ve hata türü</b> (tıklayın)</summary>

<br>

Birden çok fotoğraf aynı anda yüklenebilir; sonuçlar karara göre süzülür. Her NOK için hata türü modeli (leke,
yırtık, çizik…) tahminini yüzdesiyle verir.

![Toplu kontrol: karar süzgeci ve hata türü](docs/kontrol/3_toplu_ve_hata_turu.jpg)

</details>

## 2. Öğret: yeni ürünü öğretmek

Sağlam fotoğraflar yüklenir ve tek düğmeyle öğretilir. Öğretmeden önce **kırpma kontrolü** sistemin ürünü her
fotoğrafta doğru bulup bulmadığını gösterir; eğitim arka planda ilerler.

![Öğret: sağlam ürünle öğretme ve ilerleme](docs/ogret/1_saglamla_ogretme.png)

İsteğe bağlı olarak hatalı örneklerde **hata bölgesi işaretlenir**: sistem ısı haritasına bakıp bölge önerir,
kullanıcı fırça, silgi ya da çokgenle düzeltir. Hata türü modeli yalnız işaretli bölgeden öğrenir.

![Öğret: hata bölgesi işaretleme aracı](docs/ogret/2_hata_bolgesi_isaretleme.jpg)

---

## 3. Hat: bant benzetimi adım adım

Hat sayfası, kameranın önünden geçen parçaları kendiliğinden kontrol eder. Gerçek kamera olmadan göstermek için
**bant benzetimi** vardır: bir klasördeki fotoğraflar banttan geçiyormuş gibi oynatılır. Parçanın kamera önünde
durduğu kare fotoğrafın kendisidir; yani sonuç, aynı fotoğrafı elle yüklemekle aynıdır.

```mermaid
flowchart LR
    A[Parça banda gelir] --> B[Görüntüden<br/>hareket algılanır]
    B --> C[Parça durur:<br/>otomatik tetik]
    C --> D[Kontrol<br/>model / şablon / akış]
    D --> E{Karar}
    E -->|OK| F[Parça geçer]
    E -->|NOK| G[PLC ayıklar]
    E -->|Emin değilim| H[Operatöre gider]
    E --> I[(Modbus TCP<br/>yazmaçları)]
```

**Adım 1: Ayarlar.** Görüntü kaynağı (bant benzetimi ya da kamera), neyin kontrol edileceği (öğretilmiş ürün modeli,
şablon ya da bir akış) ve hat sinyali (Modbus TCP portu) seçilir. Hazır örnek akışların yapay fotoğrafları tek
düğmeyle banda konur.

![Hat adım 1: kaynak, kontrol ve hat sinyali ayarları](docs/hat/1_ayarlar.png)

**Adım 2: Boş bant öğrenilir.** Hat başlayınca ilk saniyelerde kadraj boştur; sistem boş bandın görüntüsünü öğrenir.
Sonradan gelen her şey bu boş banttan farkla algılanır.

![Hat adım 2: boş bant öğreniliyor](docs/hat/2_bos_bant.png)

**Adım 3: Parça banda gelir.** Canlı görüntüde parça kayarak kadraja girer; durum "Parça geliyor" olur. Sağda bir
önceki parçanın kararı durur.

![Hat adım 3: parça geliyor](docs/hat/3_parca_geliyor.png)

**Adım 4: Parça durur, kontrol başlar.** Görüntü birkaç kare boyunca değişmeyince parça "durdu" sayılır ve kontrol
kendiliğinden tetiklenir (otomatik tetik). İstenirse "Şimdi kontrol et" düğmesi ya da PLC'den gelen tetik de
kullanılabilir.

![Hat adım 4: kontrol ediliyor](docs/hat/4_kontrol_ediliyor.png)

**Adım 5: Karar.** Sonuç büyük bir OK / NOK / EMİN DEĞİLİM rozetiyle, nedeniyle ve işaretlenmiş görüntüyle verilir.
Bu örnekte tepside tanımsız (yabancı) bir parça olduğu için NOK.

![Hat adım 5: NOK kararı ve nedeni](docs/hat/5_karar.png)

**Adım 6: Sayaçlar ve kararlar tablosu.** Kontrol edilen, OK, NOK, emin değilim, banttan geçen ve kaçırılan
(kontrol edilmeden geçen) parça sayıları canlı güncellenir. Klasör adları sağlam / hatalı bilgisini taşıdığı için
benzetim kendi doğruluğunu da hesaplar: bu örnekte 16 yapay tepsinin hepsi doğru ayrıldı.

![Hat adım 6: sayaçlar, kararlar tablosu ve benzetim doğruluğu](docs/hat/6_kararlar_tablosu.jpg)

### Sonuç PLC'ye nasıl gider? (ayıklama)

Sistem küçük bir **Modbus TCP sunucusu** açar; PLC bu yazmaçları okur. `PARCA_NO` değişince yeni sonuç hazırdır;
PLC `SONUC`'a bakıp NOK parçayı ayıklayıcıya (itici, klape) yönlendirir, "emin değilim" parçayı operatör kutusuna
ayırır. PLC isterse `TETIK` yazmacına 1 yazarak kontrolü kendisi tetikler.

| Yazmaç | Ad | Anlamı |
|---|---|---|
| 0 | KALP | Her saniye 1 artar: PLC sistemin çalıştığını buradan anlar. |
| 1 | DURUM | 1 bant boş · 2 parça geliyor · 3 parça durdu · 4 kontrol ediliyor · 5 kontrol edildi |
| 2 | SONUC | 1 OK · 2 NOK · 3 emin değilim (operatör baksın) |
| 3 | PARCA_NO | Kontrol edilen parça sayacı; değişince yeni sonuç hazır |
| 4-6 | TOPLAM | OK / NOK / emin değilim toplamları |
| 7 | SURE_MS | Son kontrolün süresi (ms) |
| 8-10 | X, Y, AÇI | Şablon kontrolünde parçanın yeri ve açısı (robot için) |
| 11 | NEDEN | Kararın nedeni: anomali, hata türü, ölçü, var-yok, şablon… |
| 20 | TETIK | PLC 1 yazarsa o anki kare kontrol edilir |

Kontrol hata verse ya da kayıt yazılamasa bile PLC'ye "emin değilim" gider: **parça kontrolsüz geçmez.** PLC olmadan
denemek için bu yazmaçları okuyan küçük bir PLC benzetimi de projeye dahildir.

---

## 4. Akış: kod yazmadan kontrol tarifi kurmak

Akış sayfasında kontrol adımları **blok** olarak tuvale eklenir ve birbirine bağlanır. Her blok bir iş yapar
(ürünü bul, ölç, kod oku, say…); bir bloğun çıktısı diğerinin girdisi olur. Bir fotoğraf denenince her blok kendi
sonucuna göre yeşil / kırmızı olur ve akışın genel kararı (OK / NOK) verilir. Kaydedilen akış, Hat sayfasında
doğrudan kontrol olarak seçilebilir.

### Sıfırdan bir akış kurmak (örnek: etiket kontrolü)

**1. Blok seçilir.** "Yeni" ile boş bir akış açılır (yalnız Fotoğraf bloğu vardır). "Blok ekle" listesinde her blok
kısa açıklamasıyla durur.

![Akış kurulumu 1: blok listesi](docs/akis/kur_1_blok_listesi.png)

**2. Bloklar eklenir.** Bu örnekte "Kod oku" ve "Yazı oku" eklendi. Bloklar tuvalde sürüklenerek yerleştirilir.

![Akış kurulumu 2: bloklar eklendi](docs/akis/kur_2_bloklar_eklendi.png)

**3. Bloklar bağlanır.** Bir bloğun sağ ucundan diğerinin sol ucuna sürükleyerek bağlantı çizilir: fotoğraf hem kod
okumaya hem yazı okumaya gider.

![Akış kurulumu 3: bloklar bağlandı](docs/akis/kur_3_baglandi.png)

**4. Blok ayarlanır.** Bloğa tıklayınca sağda ayarları açılır: hangi kod türleri, kaç kod beklendiği, içeriğin
neyle başlaması gerektiği, en düşük baskı notu…

![Akış kurulumu 4: Kod oku bloğunun ayarları](docs/akis/kur_4_blok_ayari.png)

**5. Denenir.** Fotoğraf yüklenince akış çalışır; her bloğun görüntüsü ve sonucu ayrı kartta görünür. Burada 3 kod
okundu, etiket yazısı okundu, karar OK.

![Akış kurulumu 5: sonuç](docs/akis/kur_5_sonuc.jpg)

### Hazır örnek 1: Parça ölçümü (kaliper + teknik çizim)

Plakanın enini, boyunu ve delik çapını mm olarak ölçer, plakayı teknik çizimle (DXF) karşılaştırır.

| 1. Akış açılır | 2. Ölçüm bloğu ayarlanır |
|---|---|
| ![Parça ölçümü akışı](docs/akis/olcum_1_acildi.png) | ![Geometri ölç bloğu ayarları](docs/akis/olcum_2_blok_ayari.png) |
| Fotoğraf üç "Geometri ölç" bloğuna (en, boy, delik çapı) ve "CAD ile karşılaştır" bloğuna gider. | Ölçüm çizgisi, ölçek (px / mm) ve alt / üst sınırlar bloğun ayarlarındadır. |

**3. Sağlam plaka:** bütün ölçüler tolerans içinde, karar OK.

![Parça ölçümü: sağlam plaka OK](docs/akis/olcum_3_saglam_ok.png)

**4. Kısa plaka:** en 59,25 mm, alt sınır 59,7 mm; çizimle karşılaştırma da en büyük sapmayı 0,73 mm buluyor. Karar
NOK; hangi bloğun neden NOK dediği kartlarda yazar.

![Parça ölçümü: kısa plaka NOK](docs/akis/olcum_4_hatali_nok.png)

### Hazır örnek 2: Conta kontrolü (boncuk / dikiş izi)

Kapak üstündeki conta izini kayıtlı yol boyunca inceler: kopukluk, incelme, taşma ve kayma.

| 1. Akış açılır | 2. Boncuk bloğu ayarlanır |
|---|---|
| ![Conta kontrolü akışı](docs/akis/conta_1_acildi.png) | ![Boncuk / dikiş bloğu ayarları](docs/akis/conta_2_blok_ayari.png) |
| Fotoğraf "Boncuk / dikiş" bloğuna gider. | Beklenen genişlik, tolerans, en çok kayma ve sayılacak en kısa boşluk ayarlanır. Yol, örnek bir fotoğraftan ekranda öğretilebilir. |

| 3. Sağlam conta: OK | 4. Kopuk conta: NOK |
|---|---|
| ![Conta sağlam](docs/akis/conta_3_saglam_ok.jpg) | ![Conta kopuk](docs/akis/conta_4_kopuk_nok.jpg) |
| Ortalama genişlik izin verilen aralıkta. | 30 piksellik kopukluk bulundu; yeri kırmızıyla işaretli. |

Diğer hazır örnekler: **kumaş kontrolü** (doku), **karışık parça sayımı** (blob), **robot alma noktası**. Bunların
sonuçları aşağıda Araçlar bölümünde.

---

## 5. Araçlar: tek tek ne işe yarar?

Araçlar ürün öğretmeden çalışan kontrollerdir. Çoğu Araçlar sayfasında ayrı sekmedir; bazıları (geometri, doku, blob,
robot) Akış'ta blok olarak kullanılır. Her aracın altında **girdi → çıktı** ekranı var.

### Ölçüm ve kalibrasyon (mm)

Basılı bir satranç tahtasıyla kamera bir kez ayarlanır (kalibrasyon); sonra aynı yerde çekilen parçanın boyu, eni,
açısı, delik çapları ve delik arası mesafeler **milimetre** olarak ölçülür. Tolerans girilirse her ölçü OK / NOK olur.

| Kalibrasyon: 4 tahta fotoğrafı | Ölçüm: plaka |
|---|---|
| ![Kalibrasyon](docs/araclar/olcum_kalibrasyon.png) | ![mm ölçüm](docs/araclar/olcum_parca.png) |
| Çözünürlük 5,5 px/mm; tahtanın 4 fotoğrafının hepsinde köşeler bulundu. | Yapay plaka çizimde 60 × 40 mm, delik 16 mm; ölçülen 60,15 × 40,16 mm, delik 16,06 mm. |

### Geometri ölçümü (kaliper)

Verilen çizgi boyunca alt piksel hassasiyetle kenar bulur: genişlik, kenar konumu, daire / yay çapı, açı, düzlük,
paralellik, diklik. (Akış bloğu.)

![Geometri ölç: genişlik ve daire çapı](docs/araclar/geometri.png)

### Şablon eşleme

Parça bir kez gösterilir; sonra fotoğrafta her kopyasının yerini (x, y) ve açısını bulur. Robotun alma noktası
parçanın ağırlık merkezidir.

![Şablon eşleme: 5 braket, konum ve açı](docs/araclar/sablon_esleme.jpg)

### Var / yok

Şablon eşlemede beklenen adet girilir: eksik ya da fazla parça NOK olur. Burada 5 braket bekleniyordu, 4 bulundu.

![Var / yok: 5 bekleniyordu, 4 bulundu](docs/araclar/var_yok.jpg)

### Barkod / QR / DataMatrix

Kodları bulur ve okur; içerik, tür ve adet kuralına göre OK / NOK verir. Kaba bir baskı kalitesi notu da çıkarır
(kontrast, keskinlik, modül büyüklüğü).

![Kod okuma: QR, DataMatrix ve Code 128](docs/araclar/kod_okuma.png)

### Yazı okuma (OCR)

Etiketteki yazıyı okur ve beklenen alanlarla karşılaştırır: parti / lot kodu kalıbı, son kullanma tarihi biçimi ve
geçip geçmediği.

![Yazı okuma: parti kodu ve son kullanma tarihi](docs/araclar/yazi_okuma.png)

### Parça sayma

Kutu / tepsideki parçaları sayar ve beklenen adetle karşılaştırır; tek parçadan küçük (kırık / yarım) ya da büyük
(yığın / yabancı) olanları ayrı renkle işaretler. Burada 15 pulun biri kırık.

![Parça sayma: 14 sağlam, 1 kırık](docs/araclar/parca_sayma.jpg)

### Renk kontrolü

Referans fotoğrafta renk bölgesi çizilir; sonra her üründe o bölgenin rengi referansla **ΔE (CIEDE2000)** olarak
karşılaştırılır ve fark sade dille yazılır ("daha koyu, kırmızıya kaymış").

| Referansı öğretme: bölge çizilir | Sonuç: renk farklı |
|---|---|
| ![Renk referansı](docs/araclar/renk_ogretme.jpg) | ![Renk sonucu](docs/araclar/renk_sonuc.png) |

### Baskı kontrolü

Etiket referansla piksel piksel hizalanır ve karşılaştırılır: leke, eksik / silik baskı, kayık ya da yanlış etiket.
Hizalı karşılaştırma olduğu için yazının ve barkodun üstündeki leke de yakalanır.

![Baskı kontrolü: barkod üstünde leke](docs/araclar/baski.jpg)

### Doku kontrolü

Sağlam dokudan (kumaş, kâğıt, yüzey) desen özellikleri öğrenilir; desenden sapan bölge işaretlenir. (Akış bloğu.)

![Doku kontrolü: kumaşta leke](docs/araclar/doku.jpg)

### Blob analizi

Parçaları zeminden ayırır, her birinin alanını, çevresini, delik sayısını ölçer ve kurallarla sınıflandırır (pul,
somun, vida…). Eksik, fazla, kırık ya da tanımsız parça NOK. (Akış bloğu.)

![Blob analizi: kırık pul](docs/araclar/blob.jpg)

### Hareket ve nesne takibi

Sabit kameradan çekilmiş videoda hareket eden parçaları bulur, her birine numara verip izler, hızını ve yönünü
ölçer, birkaç kare sonra nerede olacağını tahmin eder ve sayım çizgisini geçenleri sayar. İlk ve son kare arasındaki
kayma, kameranın oynayıp oynamadığını gösterir.

![Hareket takibi: bantta kayan parçalar, sayım çizgisi](docs/araclar/hareket_takip.png)

### Kamera ayarları ve zamanlı çekim

USB / dahili kamera için çözünürlük, pozlama, kazanç, odak ve zamanlı çekim; bant hızından çekim aralığı hesabı.
Kameranın hangi değeri kabul ettiği istenenle yan yana gösterilir.

![Kamera ayarları](docs/araclar/kamera_ayarlari.png)

### Robot alma noktası

Bantta parçanın tutma noktası ve açısı bulunur, kalibrasyonla robot koordinatına (mm, derece) çevrilir. Tutucunun
sığmayacağı kadar ince parça NOK. (Akış bloğu.)

![Robot alma noktası](docs/araclar/robot.jpg)

---

## 6. Rapor: kayıtlar, süreç izleme, hata yeri haritası

Her karar tarih, ürün, hata türü, güven ve fotoğrafıyla kaydedilir; zamana ve hata türüne göre grafikler, Excel /
CSV dışa aktarma.

![Rapor: özet, grafikler ve kayıt tablosu](docs/rapor/1_kayitlar.jpg)

| Süreç izleme (SPC) | Hata yeri haritası |
|---|---|
| ![SPC](docs/rapor/2_spc.jpg) | ![Hata yeri haritası](docs/rapor/3_hata_yeri_haritasi.jpg) |
| NOK oranı kontrol kartı (p-kartı) ve sağlam ürünlerin skor kartı: süreç kaymasını hata çıkmadan önce gösterir. | Hataların ürün üzerinde nerede toplandığı: hep aynı yerde çıkan hata, kalıp ya da makine sorununa işaret eder. |

---

## Nasıl çalışıyor?

```mermaid
flowchart LR
    K[Kamera / fotoğraf] --> T[Otomatik tetik]
    T --> O[Ön işleme<br/>nesne bulma, hizalama,<br/>beyaz dengesi]
    O --> A[Anomali modeli<br/>sağlamdan öğrenir]
    O --> R[Kurallı kontroller<br/>ölçü, şablon, renk, kod]
    A --> S[Hata türü<br/>sınıflandırıcı]
    A --> D{Karar<br/>OK / NOK / emin değilim}
    R --> D
    S --> D
    D --> P[PLC<br/>Modbus TCP]
    D --> V[(Kayıt ve rapor)]
```

**Anomali tespiti kısaca:** Önceden eğitilmiş bir görüntü ağı (WideResNet50), sağlam fotoğrafların küçük parçalarını
sayısal özelliklere çevirir ve bunların özeti bir "hafızada" saklanır (PatchCore yaklaşımı). Yeni fotoğrafta hafızaya
en uzak düşen parçalar hatalı bölge sayılır. Bu yüzden hatalı örnek toplamak gerekmez.

**Eşik nasıl seçiliyor?** Sağlam fotoğraflar kendi aralarında çapraz doğrulanır (bir kısmı öğrenmeye girmeden
denenir) ve "sağlam bir ürün en fazla ne kadar sapabilir" buradan hesaplanır. Hatalı örnek varsa eşik onlara göre de
ayarlanır.

**Hata türü:** Hatalı örneklerin işaretli bölgelerinden öğrenen ikinci bir model, ısı haritasındaki her şüpheli
bölgeye bir tür adı verir. Bu model aynı zamanda güvenlik ağıdır: ilk modelin sınırda bıraktığı bilinen hataları
yakalar.

### Tasarım kararları

- **Ölçmeden karar yok.** Her ayar değişikliği sabit bir test setinde ölçülür: kaç hatalı kaçtı, kaç sağlam boşuna
  reddedildi. Ölçümde işe yaramayan fikirler (ör. bazı çözünürlük ve model büyütme denemeleri) elendi.
- **Yanlış alarm gizlenmez, nedeni düzeltilir.** Hassasiyeti düşürüp yanlış alarmı saklamak yerine yanlış alarma
  yol açan nedene (ışık, hizalama, arka plan) inilir.
- **Parça kontrolsüz geçmez.** Kontrol hata verse ya da kayıt yazılamasa bile PLC'ye "emin değilim" kararı gider.
- **Eski modeller bozulmaz.** Yeni ön işleme davranışları varsayılan kapalı eklenir; öğretilmiş modeller kendi
  ayarlarıyla aynı sonucu verir.
- **150'den fazla otomatik test** her değişiklikte çalışır (yapay görüntülerle).

<details>
<summary><b>Diğer yetenekler</b> (tıklayın)</summary>

<br>

> Bu modüller şimdiye kadar yapay görüntülerle test edildi; gerçek üretim verisinde henüz ölçülmedi. Hepsi akış
> kurucuda blok olarak kullanılabilir.

- **Görüntü iyileştirme:** gürültü azaltma ve keskinleştirme filtreleri, gamma, top-hat, frekans süzgeçleri ve
  periyodik desen bastırma, odak / hareket bulanıklığını giderme, parlama bölgesini bulup doldurma.
- **Analiz:** histogram ölçüleri, baskın renkler ve oranları, renk farkı (ΔE).
- **Geometri ve ölçüm:** kamera kalibrasyonu ve mm ölçeği; genişlik, kenar konumu, çizgi açısı, düzlük, daire çapı,
  yuvarlaklık, iki çizgi arası açı, mesafe, paralellik ve diklik; çizgi ve köşe bulma.
- **Bölütleme:** eşikleme, blob analizi (alan, çevre, kompaktlık, en / boy, delik sayısı) ve kurallarla sınıflandırma,
  kenar tabanlı ve bölge birleştirmeli bölütleme, renk kümeleme, örneklerden öğrenen piksel sınıflandırma.
- **Eşleme:** şablon eşleme, özellik noktalarıyla eşleme (dönme, ölçek, perspektif, kısmi örtülme), esnek (bükülen)
  yüzey eşleme, DXF teknik çizimle karşılaştırma.
- **Doku:** LBP, GLCM, Gabor öznitelikleri; pürüzlülük, periyot ve homojenlik ölçümü; sağlam dokudan öğrenen doku
  kontrolü; boncuk / dikiş / conta izi boyunca kopukluk, incelme, taşma ve kayma kontrolü.
- **Robot ve konum:** tutma noktası ve açısı, kamera pikselinden robot koordinatına kalibrasyon, el-göz kalibrasyonu,
  kameranın parçaya göre konumu (PnP).
- **Hareket:** ardışık karelerde kayma ve optik akış, nesne takibi (Kalman süzgeci), zamanlı çekim ve bant hızına
  göre çekim aralığı.

</details>

---

## Kurulum ve çalıştırma

Kaynak kod özel depodadır; aşağıdaki adımlar erişim verildiğinde uygulamanın nasıl kurulup çalıştırıldığını özetler.

- **Gereksinimler:** Windows 10 / 11, Python 3.10 ya da üstü. Ekran kartı gerekmez; geliştirme ve tüm denemeler
  ekran kartı olmayan bir dizüstü bilgisayarda (yalnız işlemci) yapıldı.
- **Kurulum:** Python sanal ortamı açılır ve proje bağımlılıklarıyla birlikte kurulur.
- **Çalıştırma:** masaüstü kısayoluna çift tıklanır; arayüz kendi penceresinde ya da tarayıcıda açılır.
- **Testler:** otomatik testler tek komutla çalışır (yapay görüntülerle, ekran kartı gerekmez).
- **PLC olmadan hat sinyali:** projedeki küçük PLC benzetimi ayrı pencerede çalıştırılır; yazmaçları okuyup ekrana
  yazar.

**Kamerasız hızlı deneme:** Hat sayfasında *Kontrol: Akış* ve hazır örneklerden biri (parça ölçümü, conta, kumaş,
karışık parça sayımı, robot alma noktası) seçilir; **"Bu örneğin fotoğraflarını banda koy"** ve **"Hattı başlat"**
düğmelerine basılır. Örneklerin yapay fotoğrafları ilk seferde kendiliğinden üretilir.

**Kendi ürününü öğretmek:** Öğret sayfasında yeni ürün açılır, 20-30 sağlam fotoğraf (aynı ışık, aynı açı) yüklenir
ve *Sağlam ürünle öğret* düğmesine basılır (birkaç dakika sürer). Bitince ürün Kontrol ve Hat sayfalarında seçilebilir.

## Kullanılan teknolojiler

| Alan | Kullanılanlar |
|---|---|
| Dil | Python |
| Derin öğrenme | PyTorch (önceden eğitilmiş WideResNet50), ONNX Runtime (CPU hızlandırma) |
| Görüntü işleme | OpenCV, NumPy, scikit-image, Pillow |
| Makine öğrenmesi | scikit-learn (hata türü sınıflandırıcı, en yakın komşu araması) |
| Kod ve yazı okuma | zxing-cpp (barkod / QR / DataMatrix), RapidOCR |
| Arayüz | Streamlit (çok sayfalı), React Flow tabanlı akış tuvali, pywebview (masaüstü penceresi) |
| Kayıt ve rapor | SQLite, pandas, Excel / CSV dışa aktarma |
| Hat haberleşmesi | Modbus TCP |
| Test ve sürüm | pytest, Git |

## Durum ve sınırlar

- **Anomali modeli** (sağlamdan öğrenen kısım) açık kalite kontrol veri setlerinde ölçüldü ve bu ölçümlerle adım adım
  iyileştirildi. **Gerçek bir üretim hattında henüz kullanılmadı**; gerçek üretim verisiyle doğrulama bir sonraki ve
  en önemli adım.
- **Kurallı araçlar ve akış blokları** (ölçüm, kod / yazı okuma, sayım, renk, baskı, doku, robot, hareket vb.)
  şimdiye kadar **yapay test görüntüleriyle** denendi; gerçek kamera ve gerçek parçayla ölçülmedi. Yukarıdaki
  ekranlar da yapay görüntülerdir (örneğin hareket takibinde yapay videoda bir fazladan iz çıktığı görülebilir).
- **Hız sınırı:** Bant benzetiminde ağır bir akış (ör. ölçüm + çizimle karşılaştırma) parça başına birkaç saniye
  sürebilir; bant bundan hızlıysa bazı parçalar kontrol edilmeden geçer. Sayfa bunları **"kaçırılan"** olarak sayıp
  uyarır; kontrolü ayrı süreçte çalıştırarak bu sınırı kaldırmak üzerinde çalışıyorum.
- Planlananlar: dış sistemlerin çağırabileceği bir REST API, nesne tespit modelleriyle karşılaştırma.

## Benim rolüm

Geliştirmede yapay zekâ destekli yazılım araçlarını kullandım. Problem tanımı, mimari kararlar, hangi yöntemin
deneneceği, test ve ölçüm süreçleri benim yönetimimde ilerledi. Bu projeyle görüntü işleme, anomali tespiti,
endüstriyel haberleşme ve ölçüme dayalı geliştirme konularında deneyim kazandım; temelleri öğrenmeye devam ediyorum.

---

### In English

A vision-based quality inspection system for production lines. It learns from 20-30 good-part images only
(PatchCore-style anomaly detection), localizes defects with a heatmap, explains each NOK decision next to the most
similar good sample and classifies defect types. Rule-based tools (mm measurement with calibration, caliper,
template matching, presence check, barcode/OCR, part counting, color, print, texture, blob analysis, motion
tracking, DXF comparison) can be combined in a no-code block flow builder. A conveyor simulation shows the full line
cycle: part arrives, auto-trigger, inspection, OK / NOK / uncertain decision sent to a PLC over Modbus TCP. Runs on
CPU only (ONNX Runtime). All screenshots use synthetic images; the rule-based tools have only been tested on
synthetic images, and the system has not been used on a real production line yet. Source code is private; a live
demo is available on request.
