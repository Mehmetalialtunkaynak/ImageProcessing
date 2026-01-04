# Beyin MR Görüntülerinde Eşikleme Segmentasyonu

## 🎯 Proje Özeti

Bu proje, Beyin MR görüntülerinde **Otsu eşikleme** ve **adaptif segmentasyon** yöntemlerini kullanarak tümör ve doku analizi yapmaktadır.

## 📁 Dosya Yapısı

```
ImageProcessing/
├── BrainMRI_FullAnalysis.m    ← ANA DOSYA (Bunu Çalıştırın!)
├── Dataset/
│   └── Testing/
│       ├── glioma_tumor/
│       ├── meningioma_tumor/
│       ├── no_tumor/
│       └── pituitary_tumor/
└── Analysis_Results/          ← ÇIKTI KLASÖRÜ (Otomatik oluşur)
    ├── Figures/               ← 8 adet HD görsel
    ├── Reports/               ← Metin raporları
    ├── Data/                  ← CSV ve MAT dosyaları
    └── Individual_Results/    ← HER GÖRÜNTÜNÜN BİREYSEL SONUCU
        ├── High_Accuracy/     ← Yüksek doğruluk (%70+)
        ├── Medium_Accuracy/   ← Orta doğruluk (%40-70)
        └── Low_Accuracy/      ← Düşük doğruluk (<%40)
```

## 🚀 Nasıl Çalıştırılır

### Adım 1: MATLAB'ı Açın
MATLAB programını başlatın.

### Adım 2: Klasöre Gidin
MATLAB'ın **Current Folder** kısmında bu projenin olduğu klasöre gidin:
```
C:\Users\Ali\Desktop\EEM-Görüntü İşleme-Mehmet Ali Altunkaynak\ImageProcessing
```

### Adım 3: Kodu Çalıştırın
Komut penceresine yazın:
```matlab
BrainMRI_FullAnalysis
```
veya **Editor** sekmesinden dosyayı açıp **Run** butonuna tıklayın.

### Adım 4: Bekleyin
- Yüzlerce görüntü işlenecek
- Her görüntü için bireysel sonuç kaydedilecek
- 8 adet özet figür oluşturulacak
- İşlem ~5-15 dakika sürebilir

## 📊 Çıktılar

### 1. Özet Figürler (Figures/ klasöründe)

| Dosya | Açıklama |
|-------|----------|
| `Fig1_Overview.png` | 4 kategori genel bakış |
| `Fig2_Histogram.png` | Histogram ve Otsu eşik analizi |
| `Fig3_Segmentation.png` | Segmentasyon karşılaştırması |
| `Fig4_Morphology.png` | Morfolojik işlemler adımları |
| `Fig5_Statistics.png` | İstatistiksel analiz grafikleri |
| `Fig6_Heatmap.png` | Yoğunluk ısı haritası |
| `Fig7_Boundary.png` | Sınır ve kenar tespiti |
| `Fig8_Clinical_Report.png` | Klinik rapor formatı |

### 2. Bireysel Sonuçlar (Individual_Results/ klasöründe)

Her görüntü için ayrı bir PNG dosyası oluşturulur:
- Orijinal görüntü
- CLAHE uygulanmış
- Segmentasyon sonucu
- Renkli overlay
- Sınır tespiti
- Doğruluk oranı

### 3. Raporlar (Reports/ klasöründe)

- `Analysis_Report.txt` - Detaylı metin raporu

### 4. Veri Dosyaları (Data/ klasöründe)

- `statistics.csv` - Tüm istatistikler (Excel'de açılabilir)
- `complete_analysis.mat` - MATLAB veri dosyası

## 🎨 Görsel Özellikleri

### Akademik Makale Formatı
- ✅ **Beyaz arkaplan** - Baskı ve Word'e uyumlu
- ✅ **Siyah yazılar** - Okunabilir
- ✅ **Renkli görselleştirmeler** - Kategoriye özel renkler

### Renk Kodları

| Kategori | Renk |
|----------|------|
| Glioma | 🔴 Kırmızı |
| Meningioma | 🟠 Turuncu |
| Normal | 🟢 Yeşil |
| Hipofiz | 🔵 Mavi |
| Tümör | 🟡 Sarı sınır |

### Doğruluk Kategorileri

| Doğruluk | Açıklama | Klasör |
|----------|----------|--------|
| %70+ | Yüksek başarı | `High_Accuracy/` |
| %40-70 | Orta başarı | `Medium_Accuracy/` |
| <%40 | Düşük başarı | `Low_Accuracy/` |

## 📝 Makaleye Ekleme

### En Yüksek Doğruluklu Görüntüler

Makale için `Individual_Results/High_Accuracy/` klasöründeki sonuçları kullanın.

### Önerilen Figür Sırası

1. **Şekil 1**: `Fig1_Overview_HD.png` - Genel bakış
2. **Şekil 2**: `Fig2_Histogram_HD.png` - Histogram analizi
3. **Şekil 3**: `Fig3_Segmentation_HD.png` - Segmentasyon
4. **Şekil 4**: `Fig4_Morphology_HD.png` - Morfoloji
5. **Şekil 5**: `Fig5_Statistics_HD.png` - İstatistikler
6. **Şekil 6**: `Fig6_Heatmap_HD.png` - Isı haritası
7. **Şekil 7**: `Fig7_Boundary_HD.png` - Sınır tespiti
8. **Şekil 8**: `Fig8_Clinical_Report_HD.png` - Klinik rapor

### Word'e Ekleme

1. Word belgesini açın
2. **Ekle → Resim** seçin
3. `Analysis_Results/Figures/` klasöründen HD dosyaları seçin
4. Boyutlandırın ve açıklama ekleyin

## ⚙️ Konfigürasyon

`BrainMRI_FullAnalysis.m` dosyasının başındaki ayarları değiştirebilirsiniz:

```matlab
% Doğruluk eşikleri
cfg.accuracy.high = 70;    % %70+ yüksek doğruluk
cfg.accuracy.medium = 40;  % %40-70 orta doğruluk

% Tümör tespit parametreleri
cfg.tumorMinArea = 80;             % Minimum alan (piksel)
cfg.tumorIntensityThresh = 0.55;   % Yoğunluk eşiği

% Görsel ayarları
cfg.dpi = 300;             % Çözünürlük
```

## 🔧 Sorun Giderme

### "Dataset bulunamadı" hatası
Klasör yapısının doğru olduğundan emin olun:
```
Dataset/Testing/glioma_tumor/
Dataset/Testing/meningioma_tumor/
Dataset/Testing/no_tumor/
Dataset/Testing/pituitary_tumor/
```

### "Image Processing Toolbox" hatası
MATLAB'ın Image Processing Toolbox yüklü olmalıdır.

## 📚 Kullanılan Yöntemler

1. **CLAHE**: Kontrast artırma
2. **Otsu**: Otomatik eşik belirleme
3. **Morfolojik işlemler**: Opening, Closing, Fill
4. **Tümör tespiti**: Yoğunluk tabanlı analiz
5. **Sınır tespiti**: Kenar algılama

---

**Versiyon**: 5.0 Academic Paper Edition  
**Tarih**: Ocak 2026
