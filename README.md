# Banka Müşterisi Kaybı: Hangi Müşteriler Ayrılma Riski Taşıyor?

**BIL545 – Veri Madenciliğinde İleri Konular**  
**Üsküdar Üniversitesi · 2026–2027 Güz · Grup 01**  
**Konu:** 9.28 – Banka müşterisi kaybı  
**Depo:** https://github.com/gulsenmurat/proje1

**Güncel çalışma: Proje 2 — Final**

- [Proje 2 — Final dosyaları](./proje2/)
- [Proje 1 — Vize arşivi](./proje1/README.md)

## Grup

| Üye | Öğrenci numarası |
|---|---|
| Murat Gülşen | 264309500 |
| Halil Çankaroğlu | 264329016 |
| Mesut İşsever | 264329015 |
| Alp Aydın Özçelik | 244312033 |
| Melih Turgut | 244309019 |

- **Grup adı:** Grup 01
- **Grup tipi:** 5 kişi; Bölüm 1–3 ile Ek Paket 1 ve Ek Paket 2
- **İletişim sorumlusu:** Murat Gülşen — murat.gulsen@st.uskudar.edu.tr

## Soru

Müşteri özelliklerinden bankadan ayrılma riski ne ölçüde tahmin edilebilir ve elde tutma ekibinin önceliklendirme kararları için kümeleme, aykırı gözlem, alt grup ve açıklanabilirlik analizleri ne sağlar?

## Veri

| Alan | Açıklama |
|---|---|
| **Veri kümesi** | Bank Customer Churn (`Churn_Modelling.csv`) |
| **Kaynak** | [Kaggle](https://www.kaggle.com/datasets/aakash50897/churn-modellingcsv) |
| **Lisans** | Unknown (belirtilmemiş) |
| **Boyut** | 10.000 × 14 |
| **Hedef değişken** | `Exited`: 1 = ayrıldı, 0 = kaldı |

**Verinin indirilmesi:** Veri depoda bulunmaz. Kaggle bağlantısından `Churn_Modelling.csv` dosyasını indirip Colab'a yükleyin.

## Depo yapısı

```text
.
├── README.md
├── proje1/
│   ├── README.md
│   ├── BIL545_Proje1_Grup01.ipynb
│   ├── p1_hat.joblib
│   ├── p1_meta.json
│   ├── p1_model_tum_veri.joblib
│   ├── p1_kural_kanit.csv
│   └── alp_dogrulama.json
└── proje2/
    └── BIL545_Proje2_Grup01.ipynb
```

## Çalıştırma

1. Defteri Colab'da açın: [Proje 2](https://colab.research.google.com/github/gulsenmurat/proje1/blob/main/proje2/BIL545_Proje2_Grup01.ipynb) · [Proje 1](https://colab.research.google.com/github/gulsenmurat/proje1/blob/main/proje1/BIL545_Proje1_Grup01.ipynb).
2. Veri dosyasını yükleyin. Proje 2 için ayrıca [p1_hat.joblib](proje1/p1_hat.joblib) ve [p1_meta.json](proje1/p1_meta.json) dosyalarını `/content` dizinine yükleyin.
3. Proje 2 için scikit-learn 1.6.1 kullanın; gerekirse `%pip install scikit-learn==1.6.1` çalıştırıp çalışma zamanını yeniden başlatın.
4. **Çalışma Zamanı → Tümünü çalıştır.** Sürümler ilk hücrede yazdırılır.

## Sonuç özeti

### Proje 2 (final)

**Proje 1'den düzeltilenler:** Eksiklik mekanizmaları, NumOfProducts için zamansal sızıntı duyarlılığı, Simpson yorumu ve 1-SE budama kuralı yeniden değerlendirilmiştir.

| Deney | ROC AUC (ortalama ± SS) |
|---|---|
| Ana HGB modeli | 0,8593 ± 0,0087 |
| NumOfProducts hariç | 0,7941 ± 0,0106 |
| Aykırı eğitim kayıtları çıkarıldığında | 0,8599 ± 0,0092 |
| Küme bilgisi eklenince | 0,8595 ± 0,0095 |
| Küme başına model | 0,8529 ± 0,0103 |

**Bölüm bulguları:**
- Kümeleme: k=2; kararlılık (ARI) 0,990 ± 0,004, siluet 0,145 ± 0,004. Ayrım tekrarlanabilir ama zayıftır ve büyük ölçüde bakiyenin sıfır olup olmamasına dayanır. DBSCAN ise müşterileri ürün sayısına göre ayırır (K-Means ile ARI yaklaşık 0,20).
- Aykırı gözlem: IF–LOF Spearman 0,6239; ilk 20 kayıtta ortaklık yoktur. Aykırı kayıtların çıkarılması belirgin başarım katkısı göstermemiştir.
- **Alt grup analizi ve adillik (4.4).** 0,50 eşiğinde ayrılanları yakalama oranı 18–29 yaşta %11,0 ± 4,9, 50–59 yaşta %80,3 ± 4,8 oldu. Her test katındaki en yüksek ve en düşük oran arasındaki fark ortalama 70,1 ± 5,9 yüzde puandı. Bu fark tek başına ayrımcılığı kanıtlamaz.
- Ek paket 1: Küme bilgisi eklenmesi belirgin katkı sağlamamış, ayrı küme modelleri daha düşük AUC vermiştir.
- **Açıklanabilirlik (4.6).** HGB modelinde ürün sayısı karıştırıldığında test ROC AUC değeri 0,1301 ± 0,0089, yaş karıştırıldığında 0,1155 ± 0,0066 düştü. Eğitim verisinde ortalama ayrılma tahmini iki üründe en düşüktü (%11,4 ± 0,3). Bu sonuç, ikinci bir ürünün ayrılmayı önleyeceğini göstermez.

**Sınırlılıklar:**
- NumOfProducts ölçüm zamanı bilinmediğinden olası zamansal sızıntı adayıdır.
- Dış ve zamansal doğrulama yoktur; sonuçlar nedensellik veya operasyonel adillik garantisi değildir.
- Veri lisansı kesinleştirilmemiştir.

### Proje 1 (vize)

- **Baseline:** ROC AUC 0,500 ± 0,000.
- **En iyi seçilen model:** HistGradientBoosting, ROC AUC 0,859 ± 0,009.
- **Sızıntı deneyi:** Yanlış kurulum 0,898 ± 0,006; doğru kurulum 0,775 ± 0,012. Sızıntı başarımı yapay olarak yükseltmiştir.
- **Önemli bulgular:** Ayrılma oranı %20,37; Python ve Weka'da 116 hedef birliktelik kuralı eşleşmiştir.
- [Ayrıntılı Proje 1 sonuçları](proje1/README.md).

## Katkı beyanı

| Üye | Proje 2 sorumluluğu | Sunumda anlatacağı alt başlık |
|---|---|---|
| Murat Gülşen | 4.1 | Proje 1 düzeltmeleri, model kartı, araştırma yönü |
| Halil Çankaroğlu | 4.2 (1.1–1.4): eğilim ve ölçekleme, k seçimi, K-Means–DBSCAN karşılaştırması, profiller ve karıştırma sınaması; slayt 5–7 | Kümeleme |
| Mesut İşsever | 4.3 (2.1–2.3): profil karşılaştırması, veri hatası kontrolü, işaretleme ve rastgele çıkarma deneyleri; slayt 8–10 | Aykırı gözlem |
| Alp Aydın Özçelik | 4.4 (3.0–3.2): alt grup hata oranları, adillik ölçütleri, ürün sayısı ve eşik kontrolleri; 4.6 (E2.0–E2.1): permütasyon önemi, kısmi bağımlılık ve vekil özellik taraması; slayt 11–14 | Alt grup analizi, adillik ve açıklanabilirlik |
| Melih Turgut | 4.5 (E1.1–E1.3) | Kümeleme ve sınıflandırma |

[Proje 1 katkı beyanı](proje1/README.md#10-katkı-beyanı-ve-sunum).

## Yapay zekâ beyanı

ChatGPT; kod taslağı, yöntem açıklamaları, notebook ve README düzenlemesi ile sunum hazırlığında kullanılmıştır. Claude (Anthropic); 1.1–1.4 bölümlerinin kodlarında ve yorum taslaklarında, slayt 5–7'de; 2.1–2.3 bölümlerinin ek deney kodu, yorum taslakları ve slayt 8–10 ile metin düzenlemelerinde kullanılmıştır. Ayrıntılar defterin yapay zekâ beyanındadır. [Proje 1 beyanı](proje1/README.md).

Alp Aydın Özçelik, 4.4 ve 4.6 kapsamındaki kodlar, sayısal kontroller, grafikler, yorumlar, katkı beyanı, 11–14. slaytlar ve konuşma taslağı için ChatGPT ve Codex’ten yararlandı.

## Kaynaklar

- [Veri kümesi – Kaggle](https://www.kaggle.com/datasets/aakash50897/churn-modellingcsv)
- Ben-Hur, Elisseeff ve Guyon (2002). A stability based method for discovering structure in clustered data. PSB.
- Liu, Ting ve Zhou (2008). Isolation forest. ICDM.
- Mehrabi vd. (2021). A survey on bias and fairness in machine learning. ACM Computing Surveys.
- Kaufman vd. (2012). Leakage in data mining. ACM TKDD.
- BIL545 Proje 2 yönergesi, 8 Aralık 2026.
- Proje 1 Grup 01 teslim defteri.
- Breunig, M. M., Kriegel, H.-P., Ng, R. T. ve Sander, J. (2000). LOF: Identifying Density-Based Local Outliers. SIGMOD.
- Ester, M., Kriegel, H.-P., Sander, J. ve Xu, X. (1996). A Density-Based Algorithm for Discovering Clusters in Large Spatial Databases with Noise. KDD.
- Friedman, J. H. (2001). Greedy Function Approximation: A Gradient Boosting Machine. Annals of Statistics, 29(5), 1189–1232.
- [Proje 1 akademik kaynakları](proje1/README.md#12-kaynaklar).

## Sunum videosu

**Proje 2:** https://drive.google.com/drive/folders/1mHurBpgSPKWUWPVBdeLeT-4cvmI3QPVK?usp=drive_link
