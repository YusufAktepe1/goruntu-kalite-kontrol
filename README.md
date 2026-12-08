# Görüntü Tabanlı Kalite Kontrol Sistemi

Üretim hattında kamera görüntüsünden hatalı ürünü bulan, hatanın yerini gösteren ve kararı PLC'ye ileten bir kalite
kontrol sistemi.

> Bu depo tanıtım amaçlıdır; kaynak kod özeldir. Canlı gösterim için iletişime geçebilirsiniz.

![Hat ekranı: bant benzetimi ve OK / NOK kararı](gorseller/hat.png)

## Çözmeye çalıştığım problem

Görsel kalite kontrolde asıl zorluk veridir: iyi çalışan bir hatta hatalı parça azdır ve her hata türü önceden
bilinmez. Hatalı örneklerden öğrenen yöntemler, hiç görmedikleri bir hatayı kaçırabilir. Üstelik sahada karar
yalnız doğru değil, hızlı, açıklanabilir ve hatla entegre olmalıdır.

Hedefim: **yalnız sağlam ürünü öğrenip ondan sapan her şeyi yakalayan, hatanın yerini gösteren ve kararını
doğrudan hatta ileten** bir sistem.

## Ne yapıyor?

| | |
|---|---|
| **Az örnekle öğrenme** | 20-30 sağlam ürün fotoğrafıyla öğrenen anomali tespiti; hatalı örnek gerekmez. |
| **Hata yeri ve türü** | Hatanın yeri ısı haritasıyla gösterilir; ikinci bir model hata türünü (çizik, leke, eksik parça…) tahmin eder. Bir fotoğrafta birden çok hata türü bulunabilir. |
| **Kurallı kontroller** | mm cinsinden ölçüm, şablon eşleme, renk ve doku kontrolü, parça sayma, barkod ve yazı okuma, çizimle (DXF) karşılaştırma. |
| **Akış kurucu** | Kontrol adımlarını blok olarak bağlayıp kod yazmadan kontrol tarifi kurma; koşullu dallar ve değişkenler. |
| **Hat entegrasyonu** | Görüntüden otomatik tetik, PLC'ye Modbus TCP ile OK / NOK sinyali, robot için tutma noktası ve açı. |
| **Kayıt ve rapor** | Her karar, hatalı görüntü ve hata haritası kaydedilir; operatör yanlış kararı düzeltebilir. |
| **Hız** | ONNX Runtime ile hızlandırılmış çıkarım; ekran kartı olmadan fotoğraf başına yaklaşık 0,2-0,6 sn. |

## Ekranlar

| Hata yeri (doku kontrolü) | Parça sayımı |
|---|---|
| ![](gorseller/hata_yeri.png) | ![](gorseller/sayim.png) |

**Akış kurucu:** kontrol adımları blok olarak bağlanır.

![](gorseller/akis.png)

*Tüm görseller bu proje için üretilmiş yapay fotoğraflardır.*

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

**Anomali tespiti kısaca:** Önceden eğitilmiş bir görüntü ağı, sağlam fotoğrafların küçük parçalarını sayısal
özelliklere çevirir ve bunlar bir "hafızada" saklanır. Yeni fotoğrafta hafızaya en uzak düşen parçalar hatalı bölge
sayılır. Bu yüzden hatalı örnek toplamak gerekmez.

**Üç karar:** Sistem yalnız OK / NOK demez. Karar sınıra çok yakınsa **"emin değilim"** der ve parça
operatöre gider. Böylece belirsiz durumlar sessizce geçmez.

## Örnek senaryolar

Sistemi gerçek kamera olmadan göstermek için hazırladığım beş senaryo (yapay fotoğraflarla, bant benzetiminde):

1. **Parça ölçümü:** Plakanın eni, boyu ve delik çapı tolerans içinde mi; plaka teknik çizimle örtüşüyor mu?
2. **Conta kontrolü:** Kapaktaki conta izinde kopukluk, incelme, taşma ya da kayma var mı?
3. **Kumaş kontrolü:** Dokuda leke, iplik kaçığı ya da delik var mı?
4. **Karışık parça sayımı:** Tepside pul, somun ve vidadan doğru sayıda mı var; kırık ya da yabancı parça var mı?
5. **Robot alma noktası:** Banttaki parçanın tutma noktası ve açısı robot koordinatına çevrilir.

## Tasarım kararları

- **Ölçmeden karar yok.** Her ayar değişikliği sabit bir test setinde ölçülür: kaç hatalı kaçtı, kaç sağlam boşuna
  reddedildi. Ölçümde işe yaramayan fikirler (ör. bazı çözünürlük ve model büyütme denemeleri) elendi.
- **Yanlış alarm gizlenmez, nedeni düzeltilir.** Hassasiyeti düşürüp yanlış alarmı saklamak yerine yanlış alarma
  yol açan nedene (ışık, hizalama, arka plan) inilir.
- **Parça kontrolsüz geçmez.** Kontrol hata verse ya da kayıt yazılamasa bile PLC'ye "emin değilim" kararı gider.
- **Eski modeller bozulmaz.** Yeni ön işleme davranışları varsayılan kapalı eklenir; öğretilmiş modeller kendi
  ayarlarıyla aynı sonucu verir.
- **150'den fazla otomatik test** her değişiklikte çalışır.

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

## Kullanılan teknolojiler

Python · PyTorch · ONNX Runtime · OpenCV · scikit-learn · Streamlit · SQLite · Modbus TCP · Git

## Durum ve sonraki adımlar

- Sistem çalışıyor ve açık veri setlerinde ölçüldü. **Gerçek üretim verisiyle doğrulama** bir sonraki ve en
  önemli adım.
- Planlananlar: dış sistemlerin çağırabileceği bir REST API, nesne tespit modelleriyle karşılaştırma.

## Benim rolüm

Geliştirmede yapay zekâ destekli yazılım araçlarını kullandım. Problem tanımı, mimari kararlar, hangi yöntemin
deneneceği, test ve ölçüm süreçleri benim yönetimimde ilerledi. Bu projeyle görüntü işleme, anomali tespiti,
endüstriyel haberleşme ve ölçüme dayalı geliştirme konularında deneyim kazandım; temelleri öğrenmeye devam ediyorum.

---

### In English

A vision-based quality inspection system for production lines: it learns from 20-30 good-part images only
(PatchCore-style anomaly detection), localizes defects with a heatmap, classifies defect types, runs rule-based
checks (measurement, template matching, color, texture, barcode/OCR) and sends OK / NOK / uncertain decisions to a
PLC over Modbus TCP. Optimized for CPU inference (ONNX Runtime). Source code is private; a live demo is available on request.
