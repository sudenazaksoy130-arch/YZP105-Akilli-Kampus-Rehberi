# YZP105 – AKILLI KAMPÜS REHBERİ

**Ders:** YZP105  
**Proje:** Yapay Zekâ Destekli Akıllı Kampüs Rehberi  
**Çalışma Türü:** Bireysel Ödev  
**Kullanılan Yapay Zekâ Aracı:** ChatGPT

---

## 1. PROJENİN AMACI

Bu çalışmanın temel amacı, bir üniversite kampüsünde ziyaretçilere ve öğrencilere yol gösterebilen, yön tabelalarını tanıyabilen ve kullanıcıların sorularına cevap verebilen yapay zekâ destekli bir kampüs rehberinin çalışma mantığını incelemektir.

Günümüzde üniversite kampüsleri içerisinde kütüphane, laboratuvar, danışma, öğrenci işleri ve diğer birimler farklı konumlarda bulunmaktadır. Özellikle kampüsü ilk defa ziyaret eden kişiler aradıkları noktaları bulmakta zorlanabilmektedir.

Bu projede, kampüs içerisindeki noktalar arasında en kısa rotayı hesaplayabilen, kapalı bağlantıları dikkate alabilen ve kullanıcıdan eksik bilgi geldiğinde açıklayıcı sorular sorabilen bir yapay zekâ asistanı senaryosu ele alınmıştır.

Çalışma kapsamında yalnızca rota hesaplaması değil, aynı zamanda yapay zekâ sistemlerinin karar verme süreçleri, tahmin doğrulukları, güven skorları ve güvenilirlikleri de değerlendirilmiştir.

## 2. PROJENİN KAPSAMI

Proje dört temel görevden oluşmaktadır:

1. Kampüs haritasının incelenmesi, en kısa rotaların belirlenmesi ve karar kurallarının oluşturulması.
2. Yapay zekâ modelinin yön tabelalarını tanıma sonuçlarının analiz edilmesi ve performans ölçütlerinin hesaplanması.
3. Farklı promptların geliştirilmesi, test edilmesi ve elde edilen yanıtların karşılaştırılması.
4. Yapay zekâ teknolojileri, sistem güvenilirliği, insan kontrolü ve kişisel verilerin korunması hakkında bireysel değerlendirme yapılması.

## 3. ÖĞRENCİ SENARYOSU

Bu çalışmada öğrenci numaramın son rakamının çift olması nedeniyle çift numaralı öğrencilere verilen senaryo kullanılmıştır.

**Senaryo bilgileri:**

- Başlangıç noktası: Giriş (G)
- Hedef nokta: Kütüphane (K)
- Kapalı bağlantı: Danışma – Kütüphane (D–K)
- Bağlantı maliyeti: Her bağlantı 1 adım
- Bağlantı türü: Çift yönlü

Çalışmanın rota hesaplamaları ve karar kuralları bu senaryoya göre hazırlanmıştır.

## 4. KULLANILAN KAMPÜS HARİTASI

Kampüs içerisinde bulunan noktalar:

| Sembol | Açıklama |
|---|---|
| G | Giriş |
| D | Danışma |
| A | Asansör |
| K | Kütüphane |
| L | Laboratuvar |
| O | Öğrenci İşleri |

Noktalar arasındaki bağlantılar:

- G – D
- G – A
- D – K
- D – O
- A – L
- A – O
- K – L

Listede bulunmayan bağlantılar mevcut değildir. Her bağlantının maliyeti 1 adımdır.

## 5. KULLANILAN YAPAY ZEKÂ ARACI

Bu çalışmada OpenAI tarafından geliştirilen ChatGPT kullanılmıştır.

ChatGPT'den aşağıdaki konularda yararlanılmıştır:

- Kampüs rotalarının incelenmesi.
- BFS ve DFS algoritmalarının karşılaştırılması.
- IF–THEN karar kurallarının oluşturulması.
- Model sonuçlarının analiz edilmesi.
- Accuracy ve Precision hesaplamalarının kontrol edilmesi.
- Farklı promptların hazırlanması ve test edilmesi.
- Yapay zekâ sistemlerinin güvenilirliği hakkında değerlendirme yapılması.

Yapay zekâ tarafından üretilen sonuçlar doğrudan doğru kabul edilmemiş, verilen kampüs bilgileri ve problem koşulları dikkate alınarak değerlendirilmiştir.

## 6. PROJEDE İNCELENEN YAPAY ZEKÂ KONULARI

Bu proje kapsamında aşağıdaki yapay zekâ konuları ele alınmıştır:

- Arama algoritmaları: BFS ve DFS.
- Kural tabanlı karar sistemleri.
- Görüntü işleme ve tabela tanıma.
- Evrişimli sinir ağları (CNN).
- Aktarımlı öğrenme (Transfer Learning).
- Model performans ölçütleri.
- Prompt mühendisliği.
- Büyük dil modelleri.
- Yapay zekâ güvenilirliği ve insan kontrolü.
- Kişisel verilerin korunması.

## 7. DEPO DOSYA YAPISI

Çalışmada her görev ayrı bir Markdown dosyasında düzenlenmiştir.

| Dosya | İçerik |
|---|---|
| README.md | Projenin amacı ve genel bilgileri |
| rota_ve_kurallar.md | Rota hesaplamaları, BFS, DFS ve karar kuralları |
| model_analizi.md | Model tahminleri, Accuracy, Precision ve değerlendirmeler |
| prompt_deneyleri.md | Promptlar, gerçek model çıktıları ve karşılaştırmalar |
| bireysel_degerlendirme.md | Yapay zekâ konularına ilişkin kişisel değerlendirmeler |
| kanitlar/ | Çalışma sırasında alınan ekran görüntüleri |

## 8. ÇALIŞMANIN GERÇEKLEŞTİRİLME YÖNTEMİ

Çalışma bireysel olarak gerçekleştirilmiştir. İlk olarak kampüs haritası ve öğrenciye ait senaryo incelenmiştir. Daha sonra rota hesaplamaları yapılmış ve sistemin farklı durumlarda nasıl karar vermesi gerektiği değerlendirilmiştir.

İkinci aşamada verilen yön tabelası tanıma sonuçları kullanılarak modelin performansı analiz edilmiştir.

Üçüncü aşamada yapay zekâya farklı promptlar verilerek yanıtların doğruluğu, açıklığı ve güvenilirliği karşılaştırılmıştır.

Son aşamada ise yapay zekâ teknolojilerinin kampüs rehberinde kullanımı, olası hatalar ve insan kontrolünün gerekliliği değerlendirilmiştir.

## 9. SONUÇ VE BEKLENTİ

Bu çalışma sonucunda yapay zekâ destekli bir kampüs rehberinin yalnızca yol tarif etmekten ibaret olmadığı; doğru karar verebilmesi için güvenilir veri, uygun algoritmalar, doğru promptlar ve hata kontrol mekanizmalarına ihtiyaç duyduğu gösterilmek istenmektedir.

Özellikle kapalı bağlantıların dikkate alınması, eksik kullanıcı bilgilerinin tamamlanması ve kaynakta bulunmayan bilgilerin üretilmemesi güvenilir bir kampüs rehberi için önemli kriterlerdir.

Ayrıca yüksek güven skoruna sahip tahminlerin bile hatalı olabileceği ve bazı durumlarda insan kontrolünün gerekli olduğu vurgulanmaktadır.

---

**Not:** Bu depo, YZP105 dersi kapsamında hazırlanan bireysel Akıllı Kampüs Rehberi ödevine aittir.
