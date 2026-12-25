# Oyuncu becerilerinden mevki tahmini

Bir futbolcunun FC'deki beceri puanlarına bakarak mevkisini tahmin eden ders projesi (Yapay Zekaya Giriş).

- [Mevki-tahmini.ipynb](Mevki-tahmini.ipynb): bütün kod ve çıktılar
- [Rapor.pdf](Rapor.pdf): 3 sayfalık rapor

## Veri

[SoFIFA 2024, Hugging Face](https://huggingface.co/datasets/jmacd867/SoFifa-Dataset-2024), hazırlayan jmacd867, lisansı [GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html). Dosya değiştirilmeden [data/raw/all_fifa_players.csv](data/raw/all_fifa_players.csv) olarak eklendi. Ham dosyada 37.158 satır ve 77 sütun var. Her oyuncu iki kez geçtiği için kopyalar silindi, 18.579 oyuncu kaldı.

Ana deneyde yalnız saha oyuncuları ve 16 beceri kullanıldı: şut, pas, top kontrolü, fizik ve savunma puanları. Veri %80 eğitim, %20 test olarak ayrıldı.

## Sonuç

3.295 test oyuncusunda savunma, orta saha ve forvet tahmini:

| Model | Doğruluk | F1 |
|---|---:|---:|
| Dummy (hep orta saha) | %42,06 | %19,74 |
| KNN | %86,10 | %84,96 |
| **Random Forest** | **%87,62** | **%86,49** |

![Random Forest karmaşıklık matrisi](gorseller/karmasiklik-matrisi.png)

En sık hata, 161 forvetin orta saha sanılması. Bu oyuncuların 100'ünde ek mevki olarak orta saha da yazıyor.

## Çalıştırma

Python 3.12 ile denendi.

```
pip install -r requirements.txt
jupyter notebook Mevki-tahmini.ipynb
```

Veri dosyası `data/raw/` klasöründe. Dosya bulunamazsa defter onu Hugging Face'ten kendisi indirir.

Veri araştırmasında, kodda ve hata ayıklamada Claude ve Codex'ten yardım alındı.
