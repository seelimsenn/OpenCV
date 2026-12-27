# OpenCV alıştırmaları

**Türkçe** · [English](README.en.md)

OpenCV ile görüntü işlemeyi öğrenirken yazdığım 25 kısa Python betiği. Her dosya tek bir konuyu gösterir:
resim okumaktan eşiklemeye, kenar bulmaya ve canlı kamera görüntüsüne kadar.

![Dört betiğin çıktısı: eşikleme, morfolojik gradyan, köşe bulma ve çizim](gorseller/ornek-ciktilar.png)

*Soldan sağa: `thresholding.py`, `morphological.py`, `corner-detection.py`, `cizim-fonksiyonlari.py`.*

## Çalıştırma

```bash
pip install opencv-python numpy matplotlib
```

Betikleri deponun ana klasöründen çalıştır, çünkü resimleri `gorseller/` klasöründen okuyorlar:

```bash
python filtreler/thresholding.py
```

Resim pencereleri herhangi bir tuşla, video ve kamera pencereleri `q` ile kapanır.

## İçindekiler

**`temel/`**: resimle ilk adımlar

| Dosya | Konu |
|---|---|
| `resim-okuma-gosterme-kaydetme.py` | Resmi okuma, pencerede gösterme, kaydetme |
| `temel-islemler.py` | Resmin boyutu, tek bir pikselin rengini okuma ve değiştirme |
| `goruntu-mantigi.py` | Resmin aslında bir sayı tablosu olduğunu 10x10 piksellik örnekle görme |
| `roi.py` | Resmin bir bölgesini kesip alma (ROI) |
| `renk-uzayi.py` | BGR, RGB, HSV ve gri arasında dönüşüm |
| `window-resize.py` | Resmi sabit bir boyuta getirme |
| `aspect-ratio.py` | En boy oranını bozmadan boyutlandırma |

**`cizim/`**: resmin üstüne çizme

| Dosya | Konu |
|---|---|
| `cizim-fonksiyonlari.py` | Çizgi, dikdörtgen, daire, çokgen ve elips |
| `yazi-yazdirma.py` | Resme yazı yazma |
| `trackbar.py` | Kaydırma çubuklarıyla renk karıştırma |

**`donusumler/`**: resimleri birleştirme ve taşıma

| Dosya | Konu |
|---|---|
| `resimleri-toplama.py` | İki resmi toplama |
| `agirlikli-toplama.py` | İki resmi belli oranlarda karıştırma |
| `bitwise.py` | VE, VEYA, ÖZEL VEYA ve DEĞİL işlemleri |
| `matrix.py` | Resmi kaydırma |
| `resmi-dondurme.py` | Resmi döndürme |

**`filtreler/`**: temizleme ve analiz

| Dosya | Konu |
|---|---|
| `smoothing-images.py` | Ortalama, Gauss, medyan ve bilateral bulanıklaştırma |
| `thresholding.py` | Sabit ve uyarlanır eşikleme |
| `morphological.py` | Aşındırma, genişletme, açma, kapama, gradyan ve top hat |
| `histogram.py` | Renk kanallarının histogramı |
| `corner-detection.py` | Köşe noktalarını bulma |

**`video-kamera/`**: hareketli görüntü

| Dosya | Konu | Kaynak |
|---|---|---|
| `video-okuma-izleme.py` | Görüntüyü kare kare okuma | web kamerası |
| `video-kaydetme.py` | Kamerayı `webcam.mp4` dosyasına kaydetme | web kamerası |
| `renk-uzayi-video.py` | Videoyu griye çevirerek oynatma | `antalya.mp4` |
| `canny-edge-detection.py` | Canlı görüntüde Canny kenar bulma | web kamerası |
| `body-mask.py` | HSV aralığını çubuklarla ayarlayıp maske çıkarma | web kamerası |

## Devamı

Burada öğrendiklerimle önce [kan hücrelerini sayan iki betik](https://github.com/seelimsenn/OpenCV_Proje)
yazdım, sonra onları [ölçülmüş bir projeye](https://github.com/seelimsenn/blood-cell-counter) çevirdim.
