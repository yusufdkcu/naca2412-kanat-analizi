# NACA 2412 Kanat Analizi

NACA 2412 profili için 2B ve sonlu kanat (3B) kaldırma eğimlerini karşılaştıran ve düz uçuşta gereken hücum açısını hesaplayan Python projesi.

## Sonuçlar

Girdiler: kütle 1100 kg, kanat alanı 16 m², hız 55 m/s, deniz seviyesi (ρ = 1.225 kg/m³), AR = 7.5, e = 0.9.

| Büyüklük | Değer |
|---|---|
| Ağırlık | 10 791 N |
| Dinamik basınç | 1852.81 Pa |
| Gereken CL | 0.364 |
| Gereken hücum açısı (3B) | 2.22° |
| Gereken hücum açısı (2B) | 1.24° |

![CL–α eğrileri](cl-alpha.png)

## Yöntem

1. NACA 4 haneli profil denklemleriyle profil koordinatları (m = 0.02, p = 0.40, t = 0.12)
2. İnce profil teorisiyle 2B eğim: a₀ = 2π
3. Sonlu kanat düzeltmesi: a = a₀ / (1 + a₀ / (π·e·AR))
4. Düz uçuş koşulu: L = W, yani CL = W / (q·S)

## Dosyalar

- Colab notebook'u (`.ipynb`): kod ve grafikler
- `NACA_2412_Sonlu_Kanat_Analizi.pdf`: tam rapor

## Çalıştırma

Notebook'u Google Colab'da açıp hücreleri sırayla çalıştır. Gerekli kütüphaneler: `numpy`, `matplotlib`.

## Sınırlar

Doğrusal model kullanılmıştır. Stall, Reynolds sayısı, yüzey pürüzlülüğü, kanat burulması ve gövde etkisi modellenmemiştir. Sıfır kaldırma açısı (−2.08°) yaklaşık bir değerdir.

## Kaynaklar

- Anderson, J. D., *Fundamentals of Aerodynamics*, McGraw-Hill
- [Airfoil Tools](http://airfoiltools.com)
