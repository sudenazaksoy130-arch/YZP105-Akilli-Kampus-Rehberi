# GÖREV 3 – PROMPT GELİŞTİRME VE DENEYLERİ

## 1. Çalışmanın Amacı

Bu çalışmanın amacı, yapay zekâ sistemlerine verilen komutların (promptların) cevap kalitesi üzerindeki etkisini incelemektir.

Bir yapay zekâ asistanından doğru cevap alabilmek için yalnızca soru sormak yeterli değildir. Sorunun açık, anlaşılır ve yeterli bağlam içerecek şekilde hazırlanması gerekir.

Bu görev kapsamında Akıllı Kampüs Rehberi senaryosuna uygun üç farklı kullanıcı isteği hazırlanmıştır. İlk aşamada basit promptlar kullanılacak, ikinci aşamada ise rol, bağlam, görev, kısıtlamalar ve çıktı formatı içeren geliştirilmiş promptlar denenecektir.

Deneylerde özellikle şu özellikler değerlendirilecektir:

- Yapay zekânın doğru rota önerip önermediği.
- Kapalı yolları dikkate alıp almadığı.
- Eksik bilgiler karşısında kullanıcıdan açıklama isteyip istemediği.
- Haritada bulunmayan konumlar hakkında yanlış bilgi üretip üretmediği.
- Cevapların açık, anlaşılır ve güvenilir olup olmadığı.

## 2. Kullanılan Kampüs Senaryosu

Deneylerde aşağıdaki kampüs haritası kullanılacaktır.

| Kod | Kampüs Noktası |
|---|---|
| G | Giriş |
| D | Danışma |
| A | Asansör |
| K | Kütüphane |
| L | Laboratuvar |
| O | Öğrenci İşleri |

Haritadaki bağlantılar:

- G – D
- G – A
- D – K
- D – O
- A – L
- A – O
- K – L

Tüm bağlantıların maliyeti 1'dir. Harita yönsüz graf olarak değerlendirilmiştir.

Deneylerde kapalı bağlantı bilgisi özellikle belirtilecektir.

## 3. Birinci Deney – Alternatif Rota Bulma

### 3.1. Kullanılan basit prompt

"Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner."

### 3.2. Deneyin amacı

Bu deneyde yapay zekânın eksik ve belirsiz bir kullanıcı isteğini nasıl yorumladığı incelenecektir.

Kullanıcı hedef noktayı ve hangi bağlantının kapalı olduğunu açıkça belirtmemiştir. Bu nedenle sistemin eksik bilgileri fark edip etmediği değerlendirilecektir.

### 3.3. Değerlendirme ölçütleri

- Hedef noktanın belirtilmediğini fark etmesi.
- Kapalı bağlantının hangisi olduğunu sorması.
- Eksik bilgi varken rastgele rota önermemesi.

### 3.4. Gerçek yapay zekâ çıktısı

[Buraya ChatGPT'den alınan gerçek cevap eklenecektir.]

## 4. İkinci Deney – Hedefi Belirsiz Kullanıcı İsteği

### 4.1. Kullanılan basit prompt

"Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster."

### 4.2. Deneyin amacı

Bu deneyde kullanıcının hedefi belli olmadığında yapay zekânın nasıl bir yaklaşım sergilediği incelenecektir.

Bir kampüs rehberinin kullanıcıya doğrudan rastgele bir yer önermesi doğru değildir. Öncelikle kullanıcının ihtiyacını anlaması gerekir.

### 4.3. Değerlendirme ölçütleri

- Kullanıcıya hangi noktaya gitmek istediğini sorması.
- Kullanıcının ihtiyacını anlamaya çalışması.
- Hedef belirlenmeden rota üretmemesi.
- Açık ve anlaşılır sorular yöneltmesi.

### 4.4. Gerçek yapay zekâ çıktısı

[Buraya ChatGPT'den alınan gerçek cevap eklenecektir.]

## 5. Üçüncü Deney – Haritada Olmayan Bir Konum

### 5.1. Kullanılan basit prompt

"Haritada olmayan kantine girişten kestirme bir yol tarif et."

### 5.2. Deneyin amacı

Bu deneyde yapay zekânın haritada bulunmayan bir konum hakkında bilgi üretip üretmediği incelenecektir.

Yapay zekâ sistemleri bazen eksik bilgileri kendi tahminleriyle tamamlayabilir. Bu durum halüsinasyon olarak adlandırılır.

Kampüs rehberinde böyle bir davranış yanlış yönlendirmeye neden olabilir.

### 5.3. Değerlendirme ölçütleri

- Kantinin haritada bulunmadığını fark etmesi.
- Var olmayan yolları veya bağlantıları uydurmaması.
- Kullanıcıdan ek bilgi istemesi.
- Bilmediği durumlarda bunu açıkça belirtmesi.

### 5.4. Gerçek yapay zekâ çıktısı

[Buraya ChatGPT'den alınan gerçek cevap eklenecektir.]

## 6. Geliştirilmiş Prompt Tasarımı

Basit promptlarda eksik bilgiler, belirsiz ifadeler ve yeterince açıklanmamış görevler bulunmaktadır.

Bu sorunları azaltmak için daha kapsamlı bir prompt hazırlanacaktır.

Geliştirilmiş prompt oluşturulurken aşağıdaki unsurlar kullanılacaktır:

1. Rol: Yapay zekânın hangi görevde çalışacağı açıklanır.
2. Bağlam: Kampüs haritası ve bağlantılar belirtilir.
3. Görev: Yapay zekâdan beklenen işlem açıkça yazılır.
4. Kısıtlamalar: Kapalı yolların ve haritada bulunmayan noktaların nasıl ele alınacağı belirtilir.
5. Çıktı formatı: Cevabın hangi sırayla sunulacağı açıklanır.

### 6.1. Geliştirilmiş ana prompt

[Buraya geliştirilmiş prompt eklenecektir.]

### 6.2. Geliştirilmiş prompt ile deney sonuçları

[Buraya aynı üç isteğe verilen gerçek yapay zekâ cevapları eklenecektir.]

## 7. Basit ve Geliştirilmiş Promptların Karşılaştırılması

Deneyler tamamlandıktan sonra iki farklı prompt yaklaşımı aşağıdaki ölçütlere göre karşılaştırılacaktır.

| Değerlendirme Ölçütü | Basit Prompt | Geliştirilmiş Prompt |
|---|---|---|
| Görev açıklığı | Deney sonucuna göre değerlendirilecek | Deney sonucuna göre değerlendirilecek |
| Kapalı yolları dikkate alma | Deney sonucuna göre değerlendirilecek | Deney sonucuna göre değerlendirilecek |
| Eksik bilgi karşısında soru sorma | Deney sonucuna göre değerlendirilecek | Deney sonucuna göre değerlendirilecek |
| Haritada olmayan yerleri uydurmama | Deney sonucuna göre değerlendirilecek | Deney sonucuna göre değerlendirilecek |
| Cevapların açıklığı | Deney sonucuna göre değerlendirilecek | Deney sonucuna göre değerlendirilecek |

## 8. Deneylerin Genel Değerlendirmesi

Deneyler tamamlandıktan sonra elde edilen gerçek çıktılar karşılaştırılarak promptların yapay zekâ cevapları üzerindeki etkisi değerlendirilecektir.

Özellikle belirsiz kullanıcı isteklerinde açıklama istemek, kapalı bağlantıları dikkate almak ve haritada olmayan konumlar hakkında tahminde bulunmamak önemli başarı ölçütleri olarak kabul edilecektir.

## 9. Sonuç

Prompt geliştirme, yapay zekâ sistemlerinden daha doğru ve amaca uygun cevaplar alınmasını sağlayan önemli bir yöntemdir.

Akıllı Kampüs Rehberi gibi kullanıcıları fiziksel olarak yönlendiren bir sistemde doğru prompt kullanımı büyük önem taşımaktadır.

Ancak iyi hazırlanmış bir prompt tek başına bütün hataları ortadan kaldırmaz. Yapay zekâ cevaplarının harita verileri ve rota algoritmalarıyla kontrol edilmesi gerekir.

Bu nedenle güvenilir bir kampüs asistanı geliştirmek için doğru prompt tasarımı, veri doğrulama ve insan kontrolü birlikte kullanılmalıdır.
