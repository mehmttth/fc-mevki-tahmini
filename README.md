# Oyuncu becerilerinden mevki tahmini

FC'deki beceri puanlarına bakarak bir futbolcunun mevkisini tahmin eden ders projesi (Yapay Zekaya Giriş).

- [Mevki-tahmini.ipynb](Mevki-tahmini.ipynb): bütün kod ve çıktılar
- [Rapor.pdf](Rapor.pdf): 3 sayfalık rapor

## Sonuç

3.295 saha oyuncusunda savunma, orta saha ve forvet tahmini:

| Model | Doğruluk | F1 |
|---|---:|---:|
| Dummy (hep orta saha) | %42,06 | %19,74 |
| KNN | %86,10 | %84,96 |
| **Random Forest** | **%87,62** | **%86,49** |

![Random Forest karmaşıklık matrisi](gorseller/karmasiklik-matrisi.png)

## Çalıştırma

Python 3.12 ile denendi.

```
pip install -r requirements.txt
jupyter notebook Mevki-tahmini.ipynb
```

Veri dosyası depoda yok, defter ilk çalıştırmada kendisi indirir.

Veri: [SoFIFA 2024, Hugging Face](https://huggingface.co/datasets/jmacd867/SoFifa-Dataset-2024)

Projede Claude ve Codex'ten yardım alındı, ayrıntısı raporda.
