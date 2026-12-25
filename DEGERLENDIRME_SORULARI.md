# Değerlendirme Soruları

**1. Bu problem neden bir regresyon problemidir?**

Tahmin edilen değer olan günlük enerji tüketimi (kWh) sürekli bir sayıdır. Model bir sınıf seçmez, sayısal bir değer üretir. Bu yüzden çıkışta tek nöron ve linear aktivasyon kullanılır.

**2. MSE ve MAE kayıp fonksiyonları arasındaki fark nedir?**

MSE hataların karesinin, MAE ise mutlak değerinin ortalamasıdır. MSE'nin birimi kWh², MAE'nin birimi kWh'dir; bu yüzden MAE doğrudan yorumlanabilir. MSE'nin gradyanı hata küçüldükçe küçülür, MAE'nin gradyanının büyüklüğü ise sabittir.

**3. Hangi kayıp fonksiyonu büyük tahmin hatalarına karşı daha duyarlıdır?**

MSE. Hatanın karesi alındığı için hata 2 kWh'den 10 kWh'ye çıkınca MAE katkısı 5 kat, MSE katkısı 25 kat artar. Bu nedenle MSE aykırı değerlerden daha çok etkilenir.

**4. Optimizer ve kayıp fonksiyonu arasındaki fark nedir?**

Kayıp fonksiyonu modelin ne kadar hata yaptığını ölçer. Optimizer (burada Adam), bu kaybın gradyanlarını kullanarak ağırlıkları kaybı azaltacak yönde günceller. Biri hedefi tanımlar, diğeri o hedefe nasıl ulaşılacağını belirler.

**5. Modeli kaydetmenin ve yeniden yüklemenin avantajları nelerdir?**

- Eğitim tekrarlanmadan tahmin yapılabilir; zaman ve işlem gücü kazanılır.
- Aynı ağırlıklarla aynı sonuçlar elde edilir.
- Model başka bir bilgisayarda veya uygulamada kullanılabilir.
- Eğitime kalınan yerden devam edilebilir.

Ölçekleyici de kaydedilmelidir, çünkü yeni veriler eğitimdeki ortalama ve standart sapmayla ölçeklenmelidir.
