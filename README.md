# 🧠 Deep-Learning

Marmara Üniversitesi, Yapay Zeka Operatörlüğü (YZO) programı **Derin Öğrenme** dersi çalışmalarım.
**Ders hocası:** Vedat Topuz · **Araçlar:** Python, TensorFlow / Keras, scikit-learn

## Çalışmalar

| Çalışma | Ne yapıldı? | Sonuç |
|---|---|---|
| [Perceptron](perceptron.py) | AND kapısı, kütüphane kullanmadan | Hata sıfırlanana kadar eğitim |
| [Ödev 1](ödev1) | Regresyonda ağ meta parametrelerinin etkisi | Kod ve rapor |
| [Meta parametre analizi](DL-Meta-Parametre) | Aynı problemin notebook hali, 6 deney | [Grafikler](DL-Meta-Parametre/grafikler) ve rapor |
| [Ödev 2: Diyabet](ödev2) | 100.000 kayıtla diyabet tahmini, 5 farklı değişiklik | F1 **0,80** · AUC **0,98** |
| [IMDb duygu analizi](DL-İMDB) | Film yorumlarını LSTM ile sınıflandırma | Doğruluk **%86,5** · AUC **0,94** ([v2 sonuçları](DL-İMDB/sonuclar_v2)) |
| [Karaciğer hastalığı](DL-Karaciger) | Keras MLP, Random Forest ve SVM karşılaştırması | Notebook |
| [NVIDIA Jetson TX2](DL-Jetson-TX2) | IMDB modelinde dropout ile aşırı öğrenmeyi azaltma, kart üzerinde eğitim | Doğruluk **%88,4** |

> Jetson çalışmasının [ayrı bir reposu](https://github.com/muhammedhasancolak-stack/derin-ogrenme-jetson-tx2-imdb-dropout) da var.

## Öne çıkan grafik

Ödev 2'deki deneylerin karşılaştırması:

![Diyabet deneylerinin metrik karşılaştırması](ödev2/karsilastirma_grafikleri.png)
