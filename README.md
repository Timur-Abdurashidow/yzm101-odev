# YZM101 - Ödev: Algoritma ve Dokümantasyon

* **Öğrenci Adı Soyadı:** Timur Abdurashidov
* **Öğrenci Numarası:** 260411193
* **Seçilen Senaryo:** Senaryo B (Öğrenci Not Değerlendirmesi)

## 1. Problem Tanımı ve Süreç

Bu sistem, bir öğrencinin vize ve final notlarını girdi olarak alır ve vizenin %40'ı, finalin %60'ı olacak şekilde ağırlıklı ortalamasını hesaplar. Ortalama 40'ın altındaysa çıktı olarak "Kaldı" yazdırır. 40 ve üzerindeyse ortalamanın düştüğü aralığa göre harf notunu (AA, BB, CC veya DD) "Geçti" bilgisiyle birlikte verir.

| Ortalama Aralığı | Sonuç |
|---|---|
| 85 - 100 | Geçti - AA |
| 70 - 84 | Geçti - BB |
| 55 - 69 | Geçti - CC |
| 40 - 54 | Geçti - DD |
| 0 - 39 | Kaldı |

## 2. Sözde Kod (Pseudocode)

```text
BAŞLA
  GİRDİ: vize, final
  ortalama ← vize × 0.4 + final × 0.6
  EĞER (ortalama < 40) İSE: ÇIKTI "Kaldı"
  DEĞİLSE EĞER (ortalama ≥ 85) İSE: ÇIKTI "Geçti - AA"
  DEĞİLSE EĞER (ortalama ≥ 70) İSE: ÇIKTI "Geçti - BB"
  DEĞİLSE EĞER (ortalama ≥ 55) İSE: ÇIKTI "Geçti - CC"
  DEĞİLSE: ÇIKTI "Geçti - DD"
BİTİR
```

## 3. Akış Şeması (Flowchart)

<img src="assets/flowchart.png" alt="Akış Şeması" width="420">

## 4. Kullanılan Araçlar ve Karşılaşılan Zorluklar

* **Akış Şeması Aracı:** draw.io
* **Kısa Değerlendirme:** En çok, harf notu aralıklarını karar sembolleriyle doğru sırada kurmakta ve GitHub'a dosya yüklemekte zorlandım.

## 5. Depo Bağlantısı

https://github.com/Timur-Abdurashidow/yzm101-odev
