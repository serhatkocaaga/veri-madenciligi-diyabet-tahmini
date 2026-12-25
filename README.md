# Diyabet Hastalığı Tahmini

Veri Madenciliği dersi ödevi. Caner Erden'in *Python ile Veri Madenciliği* kitabının 13. bölümündeki **Diyabet Hastalığı Tahmini Örneği** (s. 311-316) uygulanmıştır.

**Hazırlayan:** Serhat Kocaağa

## Problem

Bir kişinin sağlık ölçümlerine bakarak şeker hastası olup olmadığını tahmin etmek (0: hasta değil, 1: hasta).

## Veri seti

[Pima Indians Diabetes Database](https://www.kaggle.com/uciml/pima-indians-diabetes-database): 768 kişi, 8 özellik ve 1 hedef sütun (`Outcome`).

## Yapılan adımlar

1. Veri seti yüklendi ve incelendi.
2. 0 olarak girilmiş eksik ölçümler bulundu, sütun ortalamasıyla dolduruldu.
3. Korelasyon analiziyle sonuçla en ilişkili üç özellik seçildi: `Glucose`, `BMI`, `Age`.
4. Lojistik regresyon ve destek vektör makineleri 10 katlı çapraz doğrulama ile karşılaştırıldı.
5. Model `pickle` ile kaydedildi, tekrar yüklenip yeni bir kişi için tahmin yapıldı.

![Korelasyon haritası](gorseller/korelasyon.png)

## Sonuçlar

| Model | Doğruluk |
|---|---|
| Lojistik Regresyon | 0.767 |
| Destek Vektör Makineleri (doğrusal) | 0.766 |

İki model de yaklaşık %77 doğruluk verdi. Sonuçlar kitaptakilerle aynıdır.

## Çalıştırma

```bash
pip install -r requirements.txt
jupyter notebook diyabet_tahmini.ipynb
```

## Dosyalar

- `diyabet_tahmini.ipynb`: kodlar, açıklamalar ve çıktılar
- `diabetes.csv`: veri seti
- `requirements.txt`: gerekli kütüphaneler
