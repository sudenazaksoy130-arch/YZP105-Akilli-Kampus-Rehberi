# GÖREV 2 – YAPAY ZEKÂ MODEL SONUÇLARININ KAPSAMLI ANALİZİ

## 1. Giriş ve Çalışmanın Amacı

Akıllı Kampüs Rehberi projesinde yapay zekâ teknolojilerinden yararlanılarak kampüs içerisindeki yön tabelalarının tanınması ve kullanıcıların doğru noktalara yönlendirilmesi amaçlanmaktadır.

Bir kampüs içerisinde bulunan giriş, danışma, kütüphane, laboratuvar ve öğrenci işleri gibi farklı noktaların doğru tanınması, sistemin güvenilir çalışması açısından oldukça önemlidir. Özellikle yanlış yönlendirmeler öğrencilerin ve ziyaretçilerin zaman kaybetmesine neden olabilir.

Bu görevde, yön tabelalarını tanıması beklenen yapay zekâ modeline ait altı farklı test sonucu incelenmiştir. Modelin gerçek etiketleri ile tahminleri karşılaştırılmış, doğru ve yanlış sonuçlar belirlenmiş ve modelin performansı çeşitli ölçütlerle değerlendirilmiştir.

Çalışmanın temel amaçları şunlardır:

- Yapay zekâ modelinin tahmin performansını değerlendirmek.
- Modelin doğruluk oranını hesaplamak.
- Kütüphane sınıfı için Precision değerini bulmak.
- Düşük güven oranına sahip tahminleri belirlemek.
- Yüksek güven oranıyla yapılan yanlış tahminleri incelemek.
- Modelin güvenilirliğini ve geliştirilmesi gereken yönlerini belirlemek.
- Kampüs yönlendirme sisteminde insan kontrolünün önemini açıklamak.

## 2. Model Sonuçlarının İncelenmesi

Modelin değerlendirilmesi için altı farklı test sonucu verilmiştir. Her testte bir gerçek etiket, modelin tahmini ve tahminin güven oranı bulunmaktadır.

Gerçek etiket, görselde veya test örneğinde bulunması gereken doğru sınıfı ifade eder. Model tahmini ise yapay zekânın ilgili örneği hangi sınıfa ait olarak değerlendirdiğini gösterir.

Güven oranı, modelin kendi tahminine ilişkin bildirdiği güven düzeyidir. Ancak bu oran, tahminin kesinlikle doğru olduğunu garanti etmez.

### 2.1. Test sonuçları tablosu

| Test | Gerçek Etiket | Model Tahmini | Güven Oranı | Değerlendirme |
|---|---|---|---|---|
| 1 | Kütüphane (K) | Kütüphane (K) | %93 | Doğru |
| 2 | Laboratuvar (L) | Kütüphane (K) | %84 | Yanlış |
| 3 | Öğrenci İşleri (O) | Öğrenci İşleri (O) | %92 | Doğru |
| 4 | Kütüphane (K) | Laboratuvar (L) | %55 | Yanlış |
| 5 | Laboratuvar (L) | Laboratuvar (L) | %95 | Doğru |
| 6 | Öğrenci İşleri (O) | Kütüphane (K) | %52 | Yanlış |

### 2.2. Doğru tahminlerin değerlendirilmesi

Modelin doğru tahmin yaptığı testler 1, 3 ve 5 numaralı örneklerdir.

**Test 1:** Gerçek etiket Kütüphane (K), modelin tahmini de Kütüphane (K) olmuştur. %93 güven oranıyla doğru sonuç elde edilmiştir. Model bu örnekte hedef sınıfı başarılı şekilde tanımıştır.

**Test 3:** Gerçek etiket Öğrenci İşleri (O), modelin tahmini de Öğrenci İşleri (O) olmuştur. %92 güven oranı bulunmaktadır. Bu sonuç, modelin ilgili örneği doğru sınıflandırdığını göstermektedir.

**Test 5:** Gerçek etiket Laboratuvar (L), modelin tahmini de Laboratuvar (L) olmuştur. %95 güven oranıyla doğru tahmin gerçekleştirilmiştir. İncelenen sonuçlar arasında en yüksek güven oranlı doğru tahminlerden biridir.

Bu üç örnek, modelin bazı testlerde başarılı sınıflandırma yapabildiğini göstermektedir. Ancak başarılı birkaç tahmin, modelin bütün kampüs ortamlarında güvenilir çalışacağını kanıtlamaz.

### 2.3. Yanlış tahminlerin değerlendirilmesi

Modelin yanlış tahmin yaptığı testler 2, 4 ve 6 numaralı örneklerdir.

**Test 2:** Gerçek etiket Laboratuvar (L) olmasına rağmen model Kütüphane (K) tahmini yapmıştır. Üstelik model bu yanlış tahmini %84 güven oranıyla gerçekleştirmiştir. Bu durum özellikle dikkat çekicidir. Çünkü güven oranı yüksek olmasına rağmen sonuç yanlıştır.

**Test 4:** Gerçek etiket Kütüphane (K) iken model Laboratuvar (L) tahmini yapmıştır. Güven oranı %55'tir. Bu değer, belirlenen %80 güven eşiğinin altında olduğu için insan kontrolüne gönderilmelidir.

**Test 6:** Gerçek etiket Öğrenci İşleri (O) olmasına rağmen model Kütüphane (K) tahmininde bulunmuştur. Güven oranı %52'dir. Bu sonuç da düşük güvenli ve yanlış bir tahmindir.

Yanlış tahminler incelendiğinde modelin özellikle farklı sınıfları birbirinden ayırma konusunda geliştirilmesi gerektiği görülmektedir.

## 3. Accuracy (Doğruluk Oranı) Hesaplaması

Accuracy, bir yapay zekâ modelinin yaptığı tüm tahminler içerisinde doğru olan tahminlerin oranını gösterir.

Bu ölçüt, modelin genel sınıflandırma başarısını değerlendirmek için kullanılır.

### 3.1. Formül

Accuracy = Doğru Tahmin Sayısı / Toplam Tahmin Sayısı

Yüzde olarak hesaplamak için sonuç 100 ile çarpılır.

### 3.2. Hesaplama

- Toplam test sayısı: 6
- Doğru tahmin sayısı: 3
- Yanlış tahmin sayısı: 3

Accuracy = (3 / 6) × 100

**Accuracy = %50**

### 3.3. Sonucun yorumlanması

Modelin doğruluk oranı %50 olarak hesaplanmıştır. Bu sonuç, modelin test edilen altı örneğin yalnızca üçünde doğru tahmin yaptığını göstermektedir.

Diğer üç örnekte ise yanlış sınıflandırma yapılmıştır.

Bir kampüs yönlendirme sisteminde yanlış sınıflandırmalar kullanıcıların yanlış koridorlara veya farklı binalara yönlendirilmesine neden olabilir. Bu nedenle %50 doğruluk oranı, sistemin gerçek kullanım için yeterli güvenilirliğe sahip olmadığını göstermektedir.

Ancak test sayısının yalnızca altı olması da dikkate alınmalıdır. Bu kadar küçük bir test kümesi, modelin genel performansı hakkında kesin bir sonuca ulaşmak için yeterli değildir. Daha fazla örnekle ve farklı koşullarda test yapılmalıdır.

## 4. Precision (Kesinlik) Hesaplaması

Precision, modelin belirli bir sınıf için yaptığı pozitif tahminlerin ne kadarının gerçekten doğru olduğunu gösterir.

Bu çalışmada özellikle Kütüphane (K) sınıfı ele alınmıştır.

Örneğin model bir tabelayı Kütüphane olarak tanıdığında, bu tabelanın gerçekten Kütüphane olup olmadığını değerlendirmek için Precision kullanılır.

### 4.1. Kütüphane sınıfına ait tahminlerin incelenmesi

Modelin Kütüphane (K) tahmini yaptığı örnekler şunlardır:

- Test 1: Gerçek K, tahmin K. Doğru tahmin.
- Test 2: Gerçek L, tahmin K. Yanlış tahmin.
- Test 6: Gerçek O, tahmin K. Yanlış tahmin.

Buna göre:

- True Positive (TP): 1
- False Positive (FP): 2

### 4.2. Precision formülü

Precision = TP / (TP + FP)

Precision = 1 / (1 + 2)

Precision = 1 / 3

**Precision = %33,33**

### 4.3. Sonucun yorumlanması

Kütüphane sınıfı için Precision değeri %33,33 olarak hesaplanmıştır.

Bu sonuç, modelin Kütüphane olarak tahmin ettiği üç örnekten yalnızca birinin gerçekten Kütüphane olduğunu göstermektedir.

Başka bir ifadeyle, model Kütüphane tahmini yaptığında yanılma ihtimali bu test grubunda oldukça yüksektir.

Kampüs yönlendirme sistemi açısından bu durum önemlidir. Çünkü kullanıcıya yanlış bir hedef gösterilmesi zaman kaybına ve yön bulma sorunlarına yol açabilir.

Bu nedenle Kütüphane sınıfına ait tahminlerin doğruluğunu artırmak için daha fazla ve çeşitli Kütüphane tabelası görseliyle eğitim yapılmalıdır.

## 5. TP, FP, TN ve FN Kavramlarının Açıklanması

Sınıflandırma modellerinin performansını değerlendirmek için kullanılan temel kavramlardan bazıları TP, FP, TN ve FN değerleridir.

Bu kavramları açıklarken Kütüphane (K) sınıfını pozitif sınıf olarak kabul edelim. Diğer iki sınıfı (Laboratuvar ve Öğrenci İşleri) ise Kütüphane dışındaki sınıflar olarak değerlendirelim.

### 5.1. True Positive (TP) – Doğru Pozitif

Modelin bir örneği Kütüphane olarak tahmin ettiği ve gerçek etiketin de Kütüphane olduğu durumdur.

Bu çalışmada Test 1, TP örneğidir.

### 5.2. False Positive (FP) – Yanlış Pozitif

Modelin gerçek etiketi farklı olmasına rağmen bir örneği Kütüphane olarak tahmin ettiği durumdur.

Test 2 ve Test 6, FP örnekleridir.

### 5.3. True Negative (TN) – Doğru Negatif

Modelin bir örneği Kütüphane olarak tahmin etmediği ve gerçek etiketin de Kütüphane olmadığı durumdur.

Bu çalışmada Test 3 ve Test 5, TN örnekleridir.

### 5.4. False Negative (FN) – Yanlış Negatif

Gerçek etiketi Kütüphane olmasına rağmen modelin o örneği Kütüphane olarak tahmin etmediği durumdur.

Bu çalışmada Test 4, FN örneğidir.

### 5.5. Karışıklık matrisi

Kütüphane sınıfı pozitif kabul edildiğinde sonuçlar aşağıdaki şekilde gösterilebilir:

| Gerçek / Tahmin | Kütüphane Tahmini | Kütüphane Dışı Tahmin |
|---|---:|---:|
| Gerçek Kütüphane | TP = 1 | FN = 1 |
| Gerçek Kütüphane Dışı | FP = 2 | TN = 2 |

Bu tablo, modelin Kütüphane sınıfını tanıma performansını daha anlaşılır hale getirir.

## 6. Güven Oranı %80'in Altında Olan Örneklerin İnsan Kontrolüne Gönderilmesi

Bir yapay zekâ modelinin her tahmini doğrudan kabul edilmemelidir. Özellikle modelin güven oranı düşük olduğunda tahminin insan tarafından incelenmesi daha güvenli bir yaklaşım olacaktır.

Bu çalışmada %80 güven oranı bir kontrol eşiği olarak belirlenmiştir.

Güven oranı %80'in altında olan örnekler:

| Test | Model Tahmini | Güven Oranı | Yapılması Gereken |
|---|---|---:|---|
| 4 | Laboratuvar (L) | %55 | İnsan kontrolü |
| 6 | Kütüphane (K) | %52 | İnsan kontrolü |

Test 4 ve Test 6 düşük güven oranına sahip oldukları için doğrudan kullanıcıya yönlendirme amacıyla kullanılmamalıdır.

Bu örnekler bir görevli veya sistem yöneticisi tarafından kontrol edilmelidir.

### İnsan kontrolü neden önemlidir?

- Yanlış yönlendirme riskini azaltır.
- Modelin kararsız kaldığı durumlarda daha güvenli karar verilmesini sağlar.
- Yanlış sınıflandırmaların fark edilmesini kolaylaştırır.
- Sistem performansının zaman içerisinde geliştirilmesine yardımcı olur.
- Kullanıcının hatalı bilgiye dayanarak hareket etmesini önler.

Bununla birlikte, güven oranının %80'in üzerinde olması da tahminin kesinlikle doğru olduğu anlamına gelmez. Test 2 bu durumun açık bir örneğidir.

Bu nedenle insan kontrolü yalnızca düşük güvenli sonuçlarla sınırlı düşünülmemeli; özellikle güvenlik açısından önemli yönlendirmelerde ek doğrulama yöntemleri de kullanılmalıdır.

## 7. Yüksek Güven Oranıyla Yapılan Yanlış Tahminin Analizi

Çalışmanın en dikkat çekici sonuçlarından biri Test 2'dir.

Bu testte:

- Gerçek etiket: Laboratuvar (L)
- Model tahmini: Kütüphane (K)
- Güven oranı: %84
- Sonuç: Yanlış

Model yanlış tahmin yapmasına rağmen kendi sonucuna yüksek bir güven oranı vermiştir.

Bu durum yapay zekâ sistemlerinin önemli sınırlamalarından birini göstermektedir.

Güven oranı, modelin tahminine ilişkin hesapladığı bir güven ölçüsüdür. Gerçek dünyadaki doğruluk garantisi değildir.

### Bu durumun olası nedenleri

1. **Benzer görseller:** Laboratuvar ve Kütüphane tabelalarında benzer renkler, şekiller veya semboller bulunabilir.
2. **Yetersiz eğitim verisi:** Model yeterli sayıda farklı Laboratuvar tabelası görmemiş olabilir.
3. **Görsel kalitesi:** Bulanık, karanlık veya düşük çözünürlüklü görseller yanlış sınıflandırmaya neden olabilir.
4. **Farklı çekim açıları:** Tabelanın eğik veya kısmen kapalı olması modelin doğru özellikleri algılamasını zorlaştırabilir.
5. **Yanlış etiketleme:** Eğitim verilerindeki bazı görseller yanlış sınıflandırılmış olabilir.

Bunlar test sonuçlarından kesin olarak kanıtlanmış nedenler değildir; modelin geliştirilmesi sırasında araştırılması gereken olası hata kaynaklarıdır.

## 8. Modelin Güçlü ve Zayıf Yönleri

### 8.1. Güçlü yönleri

- Bazı örneklerde yüksek güven oranıyla doğru tahmin yapabilmiştir.
- Kütüphane, Laboratuvar ve Öğrenci İşleri gibi farklı sınıfları tanıyabildiğini göstermiştir.
- Doğru tahminlerde güven oranları %90'ın üzerindedir.
- Görsel sınıflandırma yöntemi kampüs tabelalarının tanınması için kullanılabilir bir yaklaşımdır.

### 8.2. Zayıf yönleri

- Genel doğruluk oranı %50'dir.
- Kütüphane sınıfının Precision değeri %33,33'tür.
- Bazı yanlış tahminlerde güven oranı yüksek çıkmıştır.
- Farklı sınıfları birbirinden ayırma konusunda hatalar bulunmaktadır.
- Altı örnekten oluşan test grubu modelin genel başarısını değerlendirmek için yetersizdir.

## 9. Modelin Performansını Artırmak İçin Öneriler

Modelin daha başarılı ve güvenilir çalışabilmesi için çeşitli geliştirme yöntemleri uygulanabilir.

### 9.1. Eğitim verilerinin artırılması

Her kampüs noktasına ait daha fazla tabela görseli toplanmalıdır.

Örneğin Kütüphane tabelaları farklı ışık koşullarında, farklı uzaklıklardan ve farklı açılardan fotoğraflanmalıdır.

Böylece model yalnızca tek bir tabela görünümüne bağlı kalmadan farklı görselleri tanımayı öğrenebilir.

### 9.2. Veri çeşitliliğinin artırılması

Eğitim verilerinde gündüz, gece, aydınlık, karanlık, bulanık ve farklı açılardan çekilmiş görsellere yer verilmelidir.

Bu yöntem, modelin gerçek kampüs ortamında karşılaşabileceği farklı koşullara daha iyi uyum sağlamasına yardımcı olabilir.

### 9.3. Veri etiketlerinin kontrol edilmesi

Eğitim sırasında kullanılan görsellerin doğru sınıflandırılması gerekir.

Yanlış etiketlenmiş bir görsel, modelin yanlış özellikleri öğrenmesine neden olabilir.

Bu nedenle veri seti düzenli olarak kontrol edilmelidir.

### 9.4. İnsan kontrolünün sisteme eklenmesi

Güven oranı belirlenen eşikten düşük olan tahminler otomatik olarak insan kontrolüne gönderilmelidir.

Ayrıca yüksek güvenli fakat kritik yönlendirmeler de harita verileriyle karşılaştırılarak doğrulanmalıdır.

### 9.5. Modelin düzenli test edilmesi

Model yalnızca eğitim verileri üzerinde değerlendirilmemelidir.

Eğitimde kullanılmamış yeni görsellerle de test yapılmalıdır. Böylece modelin daha önce görmediği tabelaları tanıma başarısı ölçülebilir.

## 10. Akıllı Kampüs Rehberi Açısından Güvenilirlik Değerlendirmesi

Akıllı Kampüs Rehberi yalnızca tabelaları tanıyan bir sistem olarak düşünülmemelidir. Aynı zamanda doğru harita bilgisine sahip olması ve güvenli rota önermesi gerekir.

Örneğin model bir tabelayı Kütüphane olarak tanısa bile sistemin harita üzerindeki bağlantıları kontrol etmesi gerekir.

Bir bağlantı kapalıysa modelin önerdiği rota doğrudan kullanıcıya sunulmamalıdır.

Bu nedenle sistemde üç farklı aşamanın birlikte çalışması önemlidir:

1. **Görsel tanıma:** Yapay zekâ, yön tabelasının hangi noktayı gösterdiğini tahmin eder.
2. **Harita ve rota kontrolü:** Sistem, tanınan hedefin haritadaki konumunu ve açık yolları kontrol eder.
3. **Sonuç doğrulama:** Belirsiz veya çelişkili sonuçlarda kullanıcıdan açıklama istenir ya da insan kontrolüne başvurulur.

Bu yaklaşım, yalnızca yapay zekâ tahminine dayanan bir sistemden daha güvenilir bir yapı oluşturabilir.

## 11. Genel Sonuç ve Değerlendirme

Bu görev kapsamında yapay zekâ modeline ait altı test sonucu ayrıntılı olarak incelenmiştir.

Yapılan hesaplamalar sonucunda modelin doğruluk oranı %50, Kütüphane sınıfı için Precision değeri ise %33,33 olarak bulunmuştur.

Model üç örnekte doğru, üç örnekte yanlış tahmin yapmıştır. Özellikle Test 2'de %84 güven oranıyla yanlış tahmin yapılması, güven oranının tek başına doğruluğu garanti etmediğini göstermiştir.

Test 4 ve Test 6 ise %80 güven eşiğinin altında kaldıkları için insan kontrolüne gönderilmesi gereken örneklerdir.

Elde edilen sonuçlar, modelin bazı durumlarda başarılı tahminler yapabildiğini ancak mevcut test sonuçlarına göre henüz yeterince güvenilir olmadığını göstermektedir.

Akıllı Kampüs Rehberi projesinde yapay zekâ modeli tek başına karar veren bir sistem olarak kullanılmamalıdır. Modelin tahminleri harita bilgisi, rota algoritmaları ve insan kontrolüyle desteklenmelidir.

Sonuç olarak daha fazla eğitim verisi, doğru etiketleme, farklı koşullarda test ve insan denetimi sayesinde sistemin performansı geliştirilebilir. Böylece kampüs içerisindeki ziyaretçilere daha doğru, güvenilir ve kullanışlı yönlendirme hizmeti sunulabilir.
