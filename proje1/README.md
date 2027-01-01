# Banka Müşterisi Kaybı: Hangi Müşteriler Ayrılma Riski Taşıyor?

**BIL545 – Veri Madenciliğinde İleri Konular**  
**Üsküdar Üniversitesi · 2026–2027 Güz · Grup 01**  
**Konu:** 9.28 – Banka müşterisi kaybı  
**Depo:** https://github.com/gulsenmurat/proje1

## 1. Grup bilgileri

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
- **Sunum ve teslim:** Ders yönergesine göre 8. hafta; GitHub ve STIX

## 2. Araştırma sorusu

*Bank Customer Churn* veri kümesindeki müşteri özellikleri kullanılarak bankadan ayrılma riski tahmin edilebilir mi ve elde tutma ekibinin hangi müşteri gruplarına öncelik vermesi gerektiği güvenilir biçimde değerlendirilebilir mi?

Çalışma yalnızca model başarımına odaklanmaz; veri sızıntısının önlenmesi, dürüst çapraz doğrulama, istatistiksel karşılaştırmalar, açıklanabilirlik, birliktelik kuralları ve öznitelik seçiminin güvenilirliği de incelenir.

## 3. Veri kümesi

| Alan | Açıklama |
|---|---|
| **Veri kümesi** | Bank Customer Churn / `Churn_Modelling.csv` |
| **Kaynak** | [Aakash Aggrawal — Kaggle veri kümesi](https://www.kaggle.com/datasets/aakash50897/churn-modellingcsv) |
| **Erişim tarihi** | İlk erişim: 10 Ekim 2026; kaynak dosyasının yeniden indirilip doğrulanması: 2 Kasım 2026 |
| **Lisans** | **Unknown / belirtilmemiş.** Açık yeniden dağıtım izni varsayılmaz. |
| **Boyut** | **10.000 müşteri × 14 sütun** |
| **Hedef** | `Exited`: **1 = bankadan ayrıldı**, **0 = bankada kaldı** |
| **Sınıf dağılımı** | 2.037 ayrılan (**%20,37**), 7.963 kalan (**%79,63**) |
| **Analizde kullanılan özellikler** | CreditScore, Age, Tenure, Balance, NumOfProducts, EstimatedSalary, HasCrCard, IsActiveMember, Geography, Gender |
| **Ana modele alınmayan sütunlar** | `RowNumber`, `CustomerId`, `Surname` |

**Veri dosyası bu GitHub deposunda yayımlanmamaktadır.** Projeyi çalıştırmak için Kaggle bağlantısından `Churn_Modelling.csv` dosyasını indirin. Google Colab defteri dosyayı ilk veri yükleme hücresinde sizden ister. `CustomerId` yalnızca gerekli satır eşleştirmelerinde tutulur; tahmin özelliği olarak kullanılmaz.

Verinin toplanma zamanı, ilk üreticisi ve örneklemin temsiliyeti yeterince belgelenmediğinden sonuçların bütün banka müşterilerine genellenebileceği varsayılmaz. Ders yönergesindeki bilinen ve akademik yeniden paylaşıma izin veren lisans koşulu, kaynağın **Unknown** lisansıyla doğrulanamamaktadır; bu koşulun sağlandığı iddia edilmez.

## 4. Proje 1 kapsamı

| Bölüm | Kapsam |
|---|---|
| **1. Veri, ön işleme ve sızıntı** | Veri künyesi, keşifsel analiz, eksiklik ve sıfır değerler, soyadı kodlama, veri sızıntısı deneyi, Baseline/Lojistik Regresyon, Weka ZeroR–J48 kontrolü |
| **2. Sınıflandırma ve dürüst değerlendirme** | Beş modelin karşılaştırılması, karar ağacı kuralları, GridSearchCV ve iç içe çapraz doğrulama, McNemar ve 5×2cv testleri, model ve OOF çıktıların hazırlanması |
| **3. Veri küpü ve birliktelik** | Roll-up/drill-down ve alt gruplar, ayrıklaştırma, FP-Growth, support/confidence/lift/Kulczynski/IR, Weka Apriori kontrolü |
| **Ek Paket 1** | Karar ağacı budama eğrisi, Rastgele Orman OOB–test doyum eğrisi, Gini–permütasyon öznitelik önemi |
| **Ek Paket 2** | Filtre/sarmalayıcı/gömülü öznitelik seçimi, 100 alt örneklemde kararlılık ve gürültü kontrolü, seçimin katkısının düzeltilmiş t-testiyle değerlendirilmesi |

Deneylerde temel rasgelelik tohumu `SEED = 42`'dir. Ana model karşılaştırmalarında **5 kat × 5 tekrar tabakalı çapraz doğrulama** kullanılır. Ana ölçüt **ROC AUC**; yardımcı ölçütler Average Precision, F1, Balanced Accuracy ve Accuracy'dir.

## 5. Proje 1 sonuçlarının özeti

### 5.1 Sınıflandırma modelleri

Aşağıdaki sonuçlar, 5 katlı ve 5 tekrarlı çapraz doğrulamadaki **ROC AUC ortalaması ± standart sapmasıdır**:

| Model | ROC AUC | F1 | Average Precision |
|---|---:|---:|---:|
| Baseline (DummyClassifier) | 0,500 ± 0,000 | 0,000 | 0,204 |
| Karar Ağacı | 0,822 ± 0,010 | 0,567 | 0,628 |
| k-NN (k=25) | 0,835 ± 0,009 | 0,482 | 0,620 |
| Rastgele Orman | 0,859 ± 0,008 | 0,574 | 0,688 |
| **Gradyan Artırma (seçilen)** | **0,859 ± 0,009** | **0,594** | **0,698** |

**Nihai tercih:** Gradyan Artırma (*HistGradientBoostingClassifier*). ROC AUC bakımından Rastgele Orman'a çok yakınken F1, Average Precision ve Balanced Accuracy (0,726) açısından daha iyi sonuç vermiştir. **Bu fark istatistiksel olarak kanıtlanmış bir üstünlük değildir:** 5×2cv t-testinde `p = 0,6352` elde edilmiştir.

Kaydedilen `p1_hat.joblib`, **2.1 bölümündeki varsayılan parametreli** Gradyan Artırma hattıdır; 2.3'te yapılan optimizasyonun sonucu değildir. GridSearchCV için 0,8666 ve iç içe çapraz doğrulama için yaklaşık 0,866 ± 0,007 ROC AUC ayrıca raporlanmıştır.

### 5.2 Veri sızıntısının etkisi

- **Yanlış kurulum (hedef kodlama + seçim tüm veri üzerinde):** ROC AUC **0,898 ± 0,006**.
- **Doğru kurulum (işlemler çapraz doğrulama içinde):** ROC AUC **0,775 ± 0,012**.
- **Yorum:** Yaklaşık **0,123 ROC AUC puanlık yapay iyileşme**, veri sızıntısının başarıyı olduğundan yüksek gösterebildiğini ortaya koyar. Ana analizlerde ön işleme adımları `Pipeline` içinde yapılır.

### 5.3 Veri küpü ve birliktelik kuralları

- Genel müşteri ayrılma oranı **%20,37**; ayrılma oranları yaş, ülke ve aktif üyelik durumuna göre farklılaşır.
- FP-Growth (`mlxtend==0.25.0`, `min_support=0,02`, `max_len=4`) ile **7.927 sık öğe kümesi** bulunmuştur. Tüm genel kuralları oluşturmadan, sık öğe kümelerinin desteklerinden `Exited=Ayrildi` sonucuna yönelik **116 kural** hesaplanmıştır (`min_confidence=0,30`).
- **Weka 3.8.7 Apriori** karşılaştırmasında Python'daki **116 hedef kuralının tamamı** eşleşmiştir. Weka'da toplam **132 hedef kuralı** olup, bunların **16'sı** Python analizinin `max_len=4` sınırını aşmaktadır. Ortak kuralların hesaplanan güven ve lift değerleri uyumludur.
- En dikkat çekici birlikteliklerden biri, **50–59 yaş, pasif üyelik ve tek ürün** grubunda yaklaşık **%86,9 güven** ve **4,264 lift** değeridir. Bu ilişkiler nedensellik göstermez.

### 5.4 Ek paketler: model karmaşıklığı ve öznitelik seçimi

- **E1.1 – Budama:** En yüksek test ROC AUC **0,8402** (yaklaşık 55 yaprak); 1-SE kuralıyla **0,8362** (yaklaşık 28 yaprak).
- **E1.2 – OOB doyum:** 500 ağaçta yaklaşık **0,1387 OOB hatası** ve **0,1327 test hatası**. 150 ağaçtan sonraki kazanım sınırlıdır.
- **E1.3 – Öznitelik önemi:** Bağımsız rastgele değişkenin Gini önemi **0,09255**, test verisindeki permütasyon önemi **0,00161**; Gini öneminin sürekli değişkenlere yanlı olabileceği görülmüştür.
- **E2.1 – Seçim yöntemleri:** ROC AUC değerleri seçimsiz **0,765**, filtre **0,760**, sarmalayıcı **0,763**, gömülü **0,745**.
- **E2.2 – Kararlılık:** Gömülü yöntemde rastgele üç gürültü değişkeni **%93, %100 ve %85** oranlarında seçilmiştir. Yüksek seçim sıklığı tek başına gerçek fayda kanıtı değildir.
- **E2.3 – İstatistiksel katkı:** Filtre ve sarmalayıcı yöntemlerde seçimsiz modele göre anlamlı fark tespit edilmezken, gömülü yöntemde performans düşüşü anlamlı bulunmuştur (**p < 0,0001**).

## 6. Depo yapısı ve dosyalar

Ders yönergesine uygun olarak her projenin dosyaları kendi klasöründedir:

```text
.
├── README.md
├── proje1/
│   ├── BIL545_Proje1_Grup01.ipynb
│   ├── p1_hat.joblib
│   ├── p1_meta.json
│   ├── p1_model_tum_veri.joblib
│   ├── p1_kural_kanit.csv
│   └── alp_dogrulama.json
└── proje2/
    └── BIL545_Proje2_Grup01.ipynb
```

| Dosya | Açıklama |
|---|---|
| [`proje1/BIL545_Proje1_Grup01.ipynb`](./BIL545_Proje1_Grup01.ipynb) | Proje 1'in kodları, çalıştırma çıktıları, grafikler, okuma notları, yorumlar, Weka karşılaştırmaları ve beyanları |
| [`proje1/p1_hat.joblib`](./p1_hat.joblib) | 2.5'te oluşturulan **henüz eğitilmemiş** ön işleme + Gradyan Artırma `Pipeline`'ı; Proje 2'de ilgili veri üzerinde yeniden eğitilmek üzere |
| [`proje1/p1_model_tum_veri.joblib`](./p1_model_tum_veri.joblib) | Aynı hattın **tüm veriyle eğitilmiş** örneği; yalnızca açıklama/inceleme amacıyla; çapraz doğrulama başarımının kanıtı veya bağımsız test modeli değildir |
| [`proje1/p1_meta.json`](./p1_meta.json) | Tohum, özellikler, dışlanan sütunlar, seçilen model ve parametreleri, CV/OOF protokolleri, ROC AUC özeti, veri SHA-256 özeti ve çalışma sürümleri |
| [`proje1/p1_kural_kanit.csv`](./p1_kural_kanit.csv) | 116 hedef kuralı için toplulaştırılmış müşteri sayıları, ölçütler ve hedef kapsama oranı |
| [`proje1/alp_dogrulama.json`](./alp_dogrulama.json) | Teslim defterinin SHA-256 özeti, 26 kod hücresinin kimlikleri, süreleri ve doğrulama sonuçları |

`p1_meta.json` içindeki `cv_roc_auc_ort=0.8593316162707018`, `cv_roc_auc_std=0.008677503913869976`, `seed=42` ve `sklearn_surumu=1.6.1` değerleri notebook'un 2.5 bölümünde kaydedilen bilgilerle tutarlıdır. Model dosyaları aynı bölümde `joblib.dump` aracılığıyla üretilir.

**Veri paylaşımı:** `Churn_Modelling.csv`, `p1_temiz_veri.csv` ve müşteri düzeyinde `CustomerId`, `y_true`, `oof_proba` içeren `p1_oof.csv` dosyaları genel erişime açık GitHub deposuna yüklenmez. Proje 2'de ihtiyaç duyulursa kısıtlı erişimli bir ortamda tutulur. `joblib`/pickle model dosyaları yalnızca güvenilen kaynaktan yüklenmelidir; ayrıca scikit-learn sürümleri farklıysa yeniden üretmek tercih edilmelidir.

**Not:** Notebook 2.5, müşteri düzeyindeki temiz veri ve OOF dosyalarının açık depoya yüklenmemesi gerektiğini açıkça belirtir. [Proje 2 defteri](../proje2/BIL545_Proje2_Grup01.ipynb) `proje2/` klasöründe yer alır.

## 7. Google Colab'da çalıştırma

**[Proje 1 notebook'unu Colab'da aç](https://colab.research.google.com/github/gulsenmurat/proje1/blob/main/proje1/BIL545_Proje1_Grup01.ipynb)**

1. [Kaggle veri kümesini](https://www.kaggle.com/datasets/aakash50897/churn-modellingcsv) indirin; dosya adı `Churn_Modelling.csv` olmalıdır.
2. Notebook'u Colab'da açın. Hazırlık hücresindeki iki kurulum komutunu sırayla çalıştırın. İlk komut doğrulamada kullanılan NumPy, pandas, SciPy, scikit-learn, Matplotlib, joblib ve statsmodels sürümlerini kurar; ikinci komut `!pip install -q --no-deps mlxtend==0.25.0` şeklindedir. `mlxtend 0.25.0` paket metaverisi scikit-learn ≥1.8.0 istediğinden, kaydedilmiş modellerin 1.6.1 sürümünü korumak için otomatik bağımlılık yükseltmesi kapatılmıştır. Projede kullanılan FP-Growth işlevi bu sabitlenmiş ortamda çalıştırılarak doğrulanmıştır; mlxtend paketinin tüm işlevlerinin uyumlu olduğu iddia edilmez. Kurulum mevcut oturumdaki paketi değiştirdiyse **Çalışma Zamanı → Oturumu yeniden başlat** seçeneğini kullanın.
3. **Çalışma Zamanı → Tümünü çalıştır** deyin; yükleme ekranında `Churn_Modelling.csv` dosyasını seçin.
4. `mlxtend` sürümünün **0.25.0**, veri boyutunun **10.000 × 14**, sık öğe kümesi sayısının **7.927** ve yalnızca hedef kurallarının sayısının **116** olduğunu kontrol edin. Kod hücreleri, grafikler ve açıklama bölümleri tamamlandıktan sonra notebook'u kaydedin.
5. Proje 2 için kullanılacak model ve meta veriyi yeniden üretmek gerektiğinde 2.5 hücresinin oluşturduğu dosyalardan uygun olanları indirin. Müşteri düzeyindeki veri/OOF CSV'lerini **açık depoya** yüklemeyin.

<a id="calistirma-notlari"></a>

### Çalıştırma notları

**31 Aralık 2026** · [Teslim defterindeki](./BIL545_Proje1_Grup01.ipynb) 83 hücrenin 26’sı kod içeriyor. Yerel IPython oturumunda bu 26 hücrenin tamamı sırayla, 116,21 saniyede hatasız tamamlandı. Paketler önceden kurulduğu için iki kurulum komutu atlandı. [Doğrulama kaydı](./alp_dogrulama.json) hücrelerin sıfırdan başlayan dizinlerini, kimliklerini, sürelerini ve paket sürümlerini içerir. Kayıtlı çıktılar korundu. Tekrar çalıştırma yerel ortamda yapıldı. Weka masaüstü yerine defterdeki ZeroR, J48 ve Apriori çıktı metinleri kullanıldı.

Defterin SHA-256 özeti `471d099aa6d16519150fd0e58dabf744f8dd6e4edd7a0a624a5088abde655b97` olarak hesaplandı. Kullandığımız CSV kopyasının özeti de [p1_meta.json](./p1_meta.json) içindeki ham veri özetiyle birebir eşleşti. Defter değişirse doğrulama kaydının da yenilenmesi gerekir.

| Kontrol | Yerel sonuç |
|---|---|
| 2.4 · Sınıflandırma hatası | 5×2 testinde t = −0,505 ve p = 0,6352. Ortalama hata farkı +0,156 yüzde puan. En küçük Holm düzeltilmiş McNemar p-değeri 0,2637. |
| 2.5 · Aktarım | 10.000 müşterinin her biri tam bir kez test katında yer aldı. Kimlikler, etiketler, olasılık aralığı ve model bilgileri doğrulandı. Eğitilmiş model dosyalarının baytları farklıydı. Aynı 10.000 satırda tahmin edilen ayrılma olasılıkları arasındaki en büyük mutlak fark 0,0 oldu. |
| 3.3–3.4 · Birliktelik | 7.927 sık öğe kümesinden 116 kural elde edildi. Beş ölçüt müşteri sayımlarıyla doğrulandı. [Kural tablosu](./p1_kural_kanit.csv) bayt düzeyinde eşleşti. 116 kuralın tamamı Weka çıktısında bulundu. Güven ve lift farkları 10⁻¹²’nin altındaydı. |

**Kayıtlı çıktı ile yerel tekrar arasındaki farklar.** 2.5’teki karşılaştırma, defterin 2.1 tablosuna dayanır. Rastgele Orman için kayıtlı ve yerel F1 sırasıyla 0,574 ve 0,573, dengeli doğruluk 0,711 ve 0,710 oldu. Gradyan Artırma seçimi ve 2.4’teki karar değişmedi. E1.3’te rastgele değişkenin Gini önemi 0,09255’ten 0,09238’e, permütasyon önemi 0,00161’den 0,00170’e değişti. E2.2’de gömülü yöntemin üç gürültü değişkenini seçme oranları kayıtlı çıktıda %93, %100 ve %85, yerel tekrarda %95, %100 ve %84 oldu.

**Ortam uyarıları.** Matplotlib’in Agg arka ucu grafik penceresi açmadı. E1.3’te joblib, bir işçi sürecinin durduğunu bildirdi. Beş kat da tamamlandı. Tek işçiyle ayrıca tekrarlanan E1.3 aynı yuvarlanmış değerleri verdi.

<details>
<summary>Önceki sürümlerin çalıştırma geçmişi</summary>

- **1 Kasım 2026.** 2.4’te önceki t = −0,211 ve p = 0,8416 değerleri, hedefli tekrarda t = −0,505 ve p = 0,6352 oldu. İki sonuç da %5 düzeyinde aynı kararı verdi. 3.3’te 26.657 genel kuralı üretip süzmek yerine, sık öğe kümelerinden doğrudan 116 hedef kuralı hesaplanmaya başlandı.
- **2 Kasım 2026.** [Önceki doğrulama kaydı](https://github.com/gulsenmurat/proje1/blob/7229eaed175303870ad109bd8cc19394658b840d/proje1/alp_dogrulama.json) o tarihteki 28 kod hücreli sürüme aittir. O sürümün 169,4 saniyelik süresi ve hücre dizinleri güncel defter için kullanılmadı.

</details>

**Weka:** Weka 3.8.7 ile ZeroR, J48 ve Apriori karşılaştırmaları ayrıca yapılmıştır. Notebook'ta Weka'nın gerçek çıktı metinleri bulunmaktadır; Colab'da **Tümünü çalıştır** komutu Weka masaüstü uygulamasındaki deneyleri yeniden çalıştırmaz.

## 8. Proje 2 (final)

[Proje 2 defteri](../proje2/BIL545_Proje2_Grup01.ipynb), Proje 1’deki model hattını ve değerlendirme protokolünü kullanır. Kümeleme, aykırı gözlem, alt grup analizi, adillik ve açıklanabilirlik bulguları [deponun ana README dosyasında](../README.md) özetlenmiştir.

## 9. Varsayımlar ve sınırlılıklar

- Veri kümesinin özgün toplama süreci, dönem bilgisi ve hedef etiketinin gerçek banka kayıtlarıyla doğrulanması belgelenmemiştir.
- Sınıf dağılımı dengesizdir (ayrılma **%20,37**); bu nedenle tek başına accuracy yanıltıcı olabilir.
- `Balance = 0` otomatik olarak eksik veri kabul edilmemiş, alternatifleri deneysel olarak incelenmiştir.
- `Surname`, `RowNumber`, `CustomerId` ana modelin girdileri arasında değildir; aynı aileden kişilerin farklı katlara düşme olasılığı dışlanamamaktadır.
- Veri küpü ve birliktelik kuralları **ilişki** gösterir; nedensellik veya gerçek bankacılık süreçlerinde doğrudan uygulanabilirlik kanıtı değildir.
- Modellerde eşik optimizasyonu, bağımsız zamansal sınama ve müdahalenin maliyet/fayda hesabı yapılmadığından müşteri iletişim kararı otomatikleştirilmemelidir.
- Öznitelik önemleri, öznitelik seçimi sonuçları ve testlerdeki p-değerleri ilgili deney düzenine bağlıdır; sınırlılıkları ayrıntılı olarak notebook'un **Varsayım Defteri** bölümünde açıklanır.

## 10. Katkı beyanı ve sunum

| Üye | Proje 1 sorumluluk alanları | Proje 1 sunum başlığı |
|---|---|---|
| Murat Gülşen | Hazırlık, 1.1–1.3, 3.1, E1.1; veri kontrolü, analiz/yorum ve koordinasyon | Slayt 2–4 – Amaç, veri kümesi ve eksiklik analizi |
| Halil Çankaroğlu | 1.4–1.7, 3.4; kodlama/kontrol, Weka karşılaştırmaları, README ve GitHub | Slayt 5–6 – Veri sızıntısı |
| Mesut İşsever | 2.1–2.3, E1.3; model karşılaştırması, ayar ve öznitelik önemleri | Slayt 7–10 – Model karşılaştırması, model tercihi ve istatistiksel testler |
| Alp Aydın Özçelik | 2.4–2.5, 3.2–3.3; istatistiksel testler, çıktıların derlenmesi, kaynaklar/teslim; 3.1–3.4 bulgularının sunuma derlenmesi | **PowerPoint’te 17–20. slaytlar – Veri küpü, yaş/ülke/aktiflik, birliktelik kuralları ve Python–Weka** |
| Melih Turgut | E1.2, E2.1–E2.3; OOB, öznitelik seçimi, kararlılık ve varsayım defteri | Slayt 15–17 – Öznitelik önemi ve seçimi |

**Slayt sırası.** Google Drive’daki grup sunumu 25 slayttan oluşur. Alp Aydın Özçelik’in bölümü için kapak birinci slayt sayılarak dosyadaki sıra esas alınmıştır. Diğer üyelerin slayt numaraları ilk görev dağılımına aittir. Genel sonuçlar, akademik kaynaklar ve kapanış grubun ortak sorumluluğundadır.

**Alp Aydın Özçelik’in sunum bölümü.** Murat Gülşen’in hazırladığı grup sunumunda Alp’in anlattığı konular 17–20. slaytlarda yer alır.

| Dosyadaki sıra | Sunum konusu | Defterdeki kaynak |
|---|---|---|
| 17 | Veri küpü: olgu ve üç boyut, 30 küp hücresi, roll-up ve Almanya 50–59 yaş grubunda drill-down | 3.1 |
| 18 | B seçeneğinin gerekçesi: müşteri kayıtlarının ayrıklaştırılması, 35 öğe, FP-Growth, %2 destek ve %30 güven eşikleri | 3.2–3.3 |
| 19 | Birliktelik kuralları: 50–59 yaş, pasif üyelik ve tek ürün profilinde %86,9 güven, 4,264 lift ve %2,2 destek; ölçütlerin ve diğer örnek kuralların yorumu | 3.3 |
| 20 | Python–Weka karşılaştırması: Python’da 116, Weka’da 132 hedef kuralı, 116 ortak kural ve uzunluk sınırından kaynaklanan 16 ek kural | 3.3–3.4 |

Alt grup oranlarında kullanılan paydalar farklıdır: genel 50–59 yaş grubunda **487/869 = %56,04**, Almanya 50–59 yaş grubunda **194/277 = %70,04**; 50–59 yaş, pasif ve tek ürün profilinde **218/251 = %86,85** bulunmuştur. Kurallar ve alt grup oranları nedensellik kanıtı olarak sunulmaz. Toplulaştırılmış kural sayıları ve ölçütleri notebook'un 3.3 bölümünde ve [`p1_kural_kanit.csv`](./p1_kural_kanit.csv) dosyasında incelenebilir.

### Sunum videosu ve slaytlar

Grup sunumunun video kaydı ve 25 slaytlık sunum dosyası, boyutları nedeniyle bu depoda değil, Google Drive klasöründe tutulmaktadır:

**[Proje 1 sunum videosu ve slaytlar (Google Drive)](https://drive.google.com/drive/folders/1nyofIef0s2Tg3YxaMAMDoGpMpqCpID7z?usp=drive_link)**

Videoda her üye, yukarıdaki tabloda belirtilen konuları kendisi anlatmaktadır. Slaytlardaki sayılar `proje1/BIL545_Proje1_Grup01.ipynb` defterinin kayıtlı çıktılarından alınmıştır.

## 11. Yapay zekâ kullanım beyanı

- **ChatGPT (OpenAI):** Python ve Colab kodlarının hatalarının giderilmesi ve dosya kontrolünde kullanılmıştır.
- **Claude (Anthropic):** Proje 1 defterinin ve README'nin ders yönergesine göre gözden geçirilmesinde, deponun `proje1/` klasör yapısına taşınmasında ve README güncellemelerinin hazırlanmasında kullanılmıştır. Önerilen değişiklikler grup üyesi tarafından kontrol edilip onaylanmıştır.


- **Codex (OpenAI), 1 Kasım 2026:** Alp Aydın Özçelik'in talebiyle 2.4–2.5 ve 3.2–3.3 kontrollerinin geliştirilmesi, gerçek veriyle hedefli çalıştırma, kural kanıt tablosu ve bireysel Word sunum metninin hazırlanmasında kullanıldı. Kullanıcı adına kaynakları okuduğu veya sözlü savunma yaptığı iddia edilmez.
- **Codex (OpenAI), 2 Kasım 2026:** Alp'in aynı bölümlerindeki hesapların izlenebilirliğinin geliştirilmesi, tüm kod hücrelerinin yerel ortamda sıralı çalıştırılması, kullanıcı tarafından hazırlanan sunumun veri/kod çıktılarıyla düzeltilmesi ve Word dönüşümünde kullanıldı.
- **Codex (OpenAI), Alp Aydın Özçelik’in sunum hazırlığı:** Veri küpü ve birliktelik kuralları sunumu için 3.1–3.4 bulgularının derlenmesinde, ham CSV'den toplulaştırılmış küp ve profil sayımlarının yeniden kontrolünde, Weka eşleşmelerinin doğrulanmasında ve Word konuşma/soru-cevap metninin hazırlanmasında kullanıldı. Mevcut kod/analiz sahiplikleri korundu.
- **Claude (Anthropic), Mesut İşsever, 26 Kasım 2026:** 2.1–2.3 ve E1.3 bölümlerinin ders yönergesine göre gözden geçirilmesinde, bu bölümlerin yorum taslaklarında, E1.3 hücresindeki küçük bir kod düzeltmesinde, defterin yerel ortamda doğrulama amacıyla çalıştırılmasında ve sunum konuşma notlarının taslağında kullanıldı. Bu bölümlerin analiz kodu ve sonuçları değişmedi; kayıtlı çıktılar korundu. Taslaklar grup üyesi tarafından kontrol edilip düzenlendi.
- **Codex (OpenAI), 31 Aralık 2026.** 2.4 ve 2.5 yorumlarının bulgularla başlayacak biçimde düzenlenmesinde, çalıştırma geçmişinin ayrı bir notta toplanmasında ve teslim defterinin yerel doğrulamasında kullanıldı.

## 12. Kaynaklar

### Veri kaynağı

- Aggrawal, A. (t.y.). *Churn_Modelling.csv*. Kaggle. https://www.kaggle.com/datasets/aakash50897/churn-modellingcsv (Erişim: 10.10.2026; lisans: **Unknown**).

### Proje 1'de kullanılan akademik kaynaklar

- Kaufman, S., Rosset, S., Perlich, C. ve Stitelman, O. (2012). Leakage in data mining: Formulation, detection, and avoidance. *ACM Transactions on Knowledge Discovery from Data*, 6(4), Article 15. https://doi.org/10.1145/2382577.2382579
- Dietterich, T. G. (1998). Approximate statistical tests for comparing supervised classification learning algorithms. *Neural Computation*, 10(7), 1895–1923. https://doi.org/10.1162/089976698300017197
- Han, J., Kamber, M. ve Pei, J. (2012). *Data Mining: Concepts and Techniques* (3. baskı). Morgan Kaufmann.
- Wu, T., Chen, Y. ve Han, J. (2010). Re-examination of interestingness measures in pattern mining: A unified framework. *Data Mining and Knowledge Discovery*, 21(3), 371–397. https://doi.org/10.1007/s10618-009-0161-2
- Meinshausen, N. ve Bühlmann, P. (2010). Stability selection. *Journal of the Royal Statistical Society: Series B*, 72(4), 417–473. https://doi.org/10.1111/j.1467-9868.2010.00740.x
- Pedregosa, F. ve diğerleri (2011). Scikit-learn: Machine learning in Python. *Journal of Machine Learning Research*, 12, 2825–2830. https://www.jmlr.org/papers/v12/pedregosa11a.html
- Raschka, S. (2018). MLxtend: Providing machine learning and data science utilities and extensions to Python's scientific computing stack. *Journal of Open Source Software*, 3(24), 638. https://doi.org/10.21105/joss.00638
- Hall, M., Frank, E., Holmes, G., Pfahringer, B., Reutemann, P. ve Witten, I. H. (2009). The WEKA data mining software: An update. *ACM SIGKDD Explorations Newsletter*, 11(1), 10–18. https://doi.org/10.1145/1656274.1656278

