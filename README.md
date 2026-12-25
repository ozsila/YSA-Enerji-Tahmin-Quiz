# YSA ile Günlük Enerji Tüketimi Tahmini

Ortam sıcaklığı, kişi sayısı, aktif cihaz sayısı ve cihaz kullanım süresinden günlük enerji tüketimini (kWh) tahmin eden yapay sinir ağı.

- **Mimari:** 4 giriş, 64-32-16 nöronlu ReLU gizli katmanlar, 1 nöronlu linear çıkış (2945 parametre)
- **Kayıp fonksiyonları:** MSE ve MAE (Adam, öğrenme oranı 0.001, 20 epoch, batch size 32)

> Model henüz eğitilmedi. `YSA_Enerji_Tahmin.ipynb` çalıştırıldığında model, grafikler ve karşılaştırma sonuçları eklenir, bu README güncellenir.
