# YSA-Enerji-Tahmin-Quiz

## Proje Amacı
Ortam sıcaklığı (°C), evde bulunan kişi sayısı, aktif elektronik cihaz sayısı ve ortalama cihaz kullanım süresine (saat) göre akıllı evlerin günlük enerji tüketimini (kWh) yapay sinir ağı ile tahmin etmek.

## Veri Seti ve Ön İşleme
- Veri seti: `enerji_veri_seti.csv` (1000 satır, 5 sütun, eksik veri yok)
- Bölüm: %80 eğitim / %20 test (`random_state=42`)
- Ölçeklendirme: Yalnızca eğitim verisine `fit_transform` uygulanan `StandardScaler` (`scaler.joblib`)

## Model Mimarisi
- Giriş katmanı: 4 özellik
- Gizli katmanlar: `Dense(64, relu)` → `Dense(32, relu)` → `Dense(16, relu)`
- Çıkış katmanı: `Dense(1, linear)`
- Toplam parametre: **2.945** (tümü eğitilebilir)

## Eğitim Ayarları
- Kayıp fonksiyonları: **MSE** ve **MAE** (aynı başlangıç ağırlıkları ve aynı train/test bölümü)
- Optimizer: **Adam** (`learning_rate=0.001`)
- Epoch: **20**, Batch size: **32**, Validation split: **0.20**

## Model Karşılaştırma Sonuçları (Ortak Test Seti)

| Model | MSE | MAE | RMSE | R² |
| :--- | :---: | :---: | :---: | :---: |
| MSE Modeli | 8.1136 | 2.2175 | 2.8484 | 0.7336 |
| **MAE Modeli** | **5.3470** | **1.8458** | **2.3124** | **0.8244** |

**Kazanan Model:** **MAE Modeli**. 20 epoch sonunda aynı başlangıç ağırlıklarından eğitilen iki model arasında MAE ile eğitilen model hem mutlak/karesel hata metriklerinde daha düşük değer verdi hem de varyans açıklama gücü (R² = 0.8244) daha yüksek çıktı. Kaydedilen model: `enerji_tahmin_modeli.keras`.

## Kaydedilen Model ile Senaryo Tahminleri
- **Senaryo 1** (22.0°C, 2 kişi, 6 cihaz, 4.0 saat): **10.71 kWh**
- **Senaryo 2** (37.0°C, 4 kişi, 15 cihaz, 9.5 saat): **27.59 kWh**
- **Senaryo 3** (9.0°C, 3 kişi, 11 cihaz, 7.0 saat): **19.84 kWh**

## Görseller ve Dosyalar
- Kaynak notebook: `.ipynb`
- Veri seti: `enerji_veri_seti.csv`
- Kaydedilen model: `enerji_tahmin_modeli.keras`
- Ölçekleyici: `scaler.joblib`
- Grafikler: `egitim_dogrulama_kayip.png`, `gercek_vs_tahmin.png`
- Değerlendirme soruları: `cevaplar.md`
