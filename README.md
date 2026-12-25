# YSA ile Günlük Enerji Tüketimi Tahmini

## Projenin amacı

Bir akıllı evin ortam sıcaklığı, evde bulunan kişi sayısı, aktif cihaz sayısı ve ortalama cihaz kullanım süresinden günlük enerji tüketimini (kWh) tahmin eden bir yapay sinir ağı geliştirmek ve MSE ile MAE kayıp fonksiyonlarını karşılaştırmak.

## Veri seti

`enerji_veri_seti.csv`, 2000 satırlık sentetik bir veri setidir. Tüketim şu ilişkiyle üretilmiştir:

`tüketim = 2 + 0.25·|sıcaklık − 21| + 0.8·kişi + 0.12·cihaz·süre + gürültü`

Gürültünün ortalaması 0, standart sapması 0.8 kWh'dir. Eksik veri yoktur. Veri %80 eğitim (1600), %20 test (400) olarak ayrılmış; özellikler yalnızca eğitim verisine göre `StandardScaler` ile ölçeklenmiştir.

## Model mimarisi

| Katman | Nöron | Aktivasyon | Parametre |
|---|---|---|---|
| Giriş | 4 özellik | - | 0 |
| Gizli 1 | 64 | ReLU | 320 |
| Gizli 2 | 32 | ReLU | 2080 |
| Gizli 3 | 16 | ReLU | 528 |
| Çıkış | 1 | Linear | 17 |

Toplam parametre sayısı: **2945**

## Kullanılan kayıp fonksiyonları ve eğitim

- **Mean Squared Error (MSE):** Hataların karesinin ortalaması; büyük hataları daha çok cezalandırır.
- **Mean Absolute Error (MAE):** Hataların mutlak değerinin ortalaması; aykırı değerlere daha dayanıklıdır.

İki model aynı veri bölümleri ve aynı başlangıç ağırlıklarıyla eğitilmiştir: Adam, öğrenme oranı 0.001, 20 epoch, batch size 32, validation split 0.20.

## Model karşılaştırma sonuçları

Aynı test verisi (400 satır) üzerinde:

| Model | MSE | MAE | RMSE | R² |
|---|---|---|---|---|
| MSE modeli | 1.2817 | 0.9008 | 1.1321 | 0.9684 |
| **MAE modeli** | **1.0153** | **0.8132** | **1.0076** | **0.9750** |

**MAE kaybıyla eğitilen model dört metrikte de daha başarılıdır**; RMSE değeri %11 daha düşüktür. MSE modelinin kaybı 20. epoch'ta hâlâ düşmektedir, yani bu model henüz tam yakınsamamıştır. Daha uzun eğitimde fark kapanabilir.

![Kayıp grafikleri](grafikler/kayip_grafikleri.png)

![Gerçek ve tahmin edilen tüketim](grafikler/gercek_tahmin_karsilastirma.png)

## Örnek tahminler

Kaydedilen model yeniden yüklenerek, eğitim tekrarlanmadan elde edilmiştir.

| Senaryo | Sıcaklık (°C) | Kişi | Cihaz | Süre (saat) | Tahmin (kWh) |
|---|---|---|---|---|---|
| Tek kişi, ılık gün | 22 | 1 | 4 | 3 | 6.04 |
| 4 kişilik aile, soğuk gün | 8 | 4 | 10 | 6 | 15.47 |
| Kalabalık ev, sıcak gün | 36 | 6 | 18 | 10 | 31.67 |

## Dosyalar

- `YSA_Enerji_Tahmin.ipynb`: Python kaynak kodu ve çıktıları
- `enerji_veri_seti.csv`: veri seti
- `enerji_tahmin_modeli.keras`: kaydedilen model (MAE modeli)
- `scaler.pkl`: kaydedilen ölçeklendirme nesnesi
- `grafikler/`: performans grafikleri
- `DEGERLENDIRME_SORULARI.md`: değerlendirme sorularının cevapları

## Çalıştırma

`pip install -r requirements.txt` komutundan sonra notebook hücreleri sırayla çalıştırılır. Farklı donanım ve kütüphane sürümlerinde metrikler az miktarda değişebilir.
