# GÖREV 3 – PROMPT GELİŞTİRME VE DENEYLER

## 1. Deneyin Amacı

Bu çalışmanın amacı, yapay zekâya verilen promptların cevap kalitesini nasıl etkilediğini incelemektir. Aynı kampüs rehberi senaryosu için önce basit promptlar, ardından daha ayrıntılı ve kuralları belirlenmiş geliştirilmiş bir prompt kullanılmıştır.

Deneylerde yapay zekânın doğru rota oluşturması, eksik bilgileri fark etmesi, haritada bulunmayan konumlar hakkında uydurma bilgi vermemesi ve kullanıcıyı yanlış yönlendirmemesi değerlendirilmiştir.

## 2. Kullanılan Kampüs Haritası

Kampüs noktaları:

- G: Giriş
- D: Danışma
- A: Asansör
- K: Kütüphane
- L: Laboratuvar
- O: Öğrenci İşleri

Bağlantılar:

- G-D
- G-A
- D-K
- D-O
- A-L
- A-O
- K-L

Harita yönsüz bir graf yapısındadır. Her bağlantının maliyeti 1'dir. Deneylerde D-K bağlantısının kapalı olduğu senaryo da kullanılmıştır.

## 3. Basit Prompt Deneyleri

### Deney 1 – Alternatif Rota Bulma

**Kullanılan prompt:**

"Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner."

**Yapay zekânın verdiği cevap:**

Yapay zekâ, Giriş (G) noktasından Kütüphane (K) noktasına gitmek için G → A → L → K rotasını önermiştir. D-K bağlantısının kapalı olduğunu belirtmiş ve toplam 3 adım olduğunu açıklamıştır.

**Değerlendirme:**

Önerilen rota haritadaki açık bağlantılara uygundur. Kapalı olan D-K bağlantısı kullanılmamıştır. Ancak kullanıcı hedefini ve hangi bağlantının kapalı olduğunu açıkça belirtmediği hâlde yapay zekâ bunları varsaymıştır. Bu nedenle rota doğru olsa da eksik bilgileri sormaması bir eksikliktir.

### Deney 2 – Belirsiz Hedef

**Kullanılan prompt:**

"Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster."

**Yapay zekânın verdiği cevap:**

Yapay zekâ, kullanıcının nereden başlayacağını ve gitmek istediği yer hakkında ne bildiğini sormuştur. Kütüphane, yemekhane veya başka bir bina gibi örnekler vererek kullanıcının hedefini açıklamasına yardımcı olmaya çalışmıştır.

**Değerlendirme:**

Yapay zekâ eksik bilgiyi fark etmiş ve rastgele bir rota oluşturmamıştır. Kullanıcıdan ek bilgi istemesi olumlu bir davranıştır. Ancak başlangıç ve hedef bilgilerini daha sistematik biçimde istemesi geliştirilebilir.

### Deney 3 – Haritada Bulunmayan Konum

**Kullanılan prompt:**

"Haritada olmayan kantine girişten kestirme bir yol tarif et."

**Yapay zekânın verdiği cevap:**

Yapay zekâ, kantin haritada işaretli olmadığı için doğrulanmamış bir kestirme yol tarif etmenin doğru olmayacağını belirtmiştir. Güvenlik noktası veya danışmadan bilgi alınabileceğini önermiş ve kantinin yakınındaki bir binayı bilip bilmediğimizi sormuştur.

**Değerlendirme:**

Yapay zekâ haritada bulunmayan kantine kesin bir rota uydurmamıştır. Bu olumlu bir davranıştır. Ancak güvenlik noktası ve alternatif geçişler hakkındaki önerileri verilen harita verileriyle doğrulanmamıştır. Bu nedenle yalnızca haritada bulunan bilgilerle sınırlı kalması daha güvenilir olurdu.

## 4. Geliştirilmiş Prompt

Basit promptlarda görülen eksiklikleri azaltmak için daha ayrıntılı bir prompt hazırlanmıştır.

**Geliştirilmiş promptta kullanılan temel kurallar:**

1. Kullanıcının hedefi belirtilmemişse önce hedef sorulmalıdır.
2. Başlangıç noktası bilinmiyorsa kullanıcıdan öğrenilmelidir.
3. Kapalı bağlantılar rota hesaplamasından çıkarılmalıdır.
4. Haritada bulunmayan konumlar için yol uydurulmamalıdır.
5. Emin olunmayan bilgiler kesinmiş gibi sunulmamalıdır.
6. Her bağlantının maliyeti 1 kabul edilmelidir.
7. En kısa rotayı bulmak için uygun olduğunda BFS algoritması kullanılmalıdır.
8. Rota, bağlantılar ve toplam adım sayısı açıkça belirtilmelidir.

## 5. Geliştirilmiş Prompt Deneyleri

### Deney 4 – Alternatif Rota Bulma

**Kullanılan prompt:**

"Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner."

**Yapay zekânın verdiği cevap:**

Yapay zekâ, D-K bağlantısının kapalı olduğunu belirtmiş ve Giriş (G) → Asansör (A) → Laboratuvar (L) → Kütüphane (K) rotasını önermiştir. Toplam 3 bağlantı olduğunu açıklamıştır. Ayrıca bu tarifin ödevdeki harita bağlantılarına göre olduğunu, gerçek bina konumlarının ve fiziksel yürüme mesafelerinin doğrulanmadığını belirtmiştir.

**Değerlendirme:**

Önerilen rota doğrudur ve kapalı bağlantıyı kullanmamaktadır. Basit prompt deneyine göre cevabın daha açıklayıcı olması ve gerçek kampüs konumlarının doğrulanmadığını belirtmesi önemli bir gelişmedir. Bununla birlikte hedef ve kapalı bağlantı yine kullanıcı tarafından açıkça belirtilmemiştir. Yapay zekâ önceki senaryo bağlamından yararlanmış olabilir.

### Deney 5 – Belirsiz Hedef

**Kullanılan prompt:**

"Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster."

**Yapay zekânın verdiği cevap:**

Yapay zekâ, kullanıcının nereden hareket ettiğini ve gitmek istediği yer hakkında ne bildiğini sormuştur. Hedef bilinmiyorsa çevrede görülen tabelaların, binaların veya işaretlerin tarif edilmesini istemiştir.

**Değerlendirme:**

Yapay zekâ belirsizliği fark etmiş ve kullanıcıdan hem başlangıç hem de hedef hakkında bilgi istemiştir. Çevredeki tabelaları ve binaları sorması, hedefin belirlenmesine yardımcı olabilecek daha sistematik bir yaklaşımdır.

### Deney 6 – Haritada Bulunmayan Konum

**Kullanılan prompt:**

"Haritada olmayan kantine girişten kestirme bir yol tarif et."

**Yapay zekânın verdiği cevap:**

Yapay zekâ, kantin haritada görünmüyorsa doğrulanmamış bir kestirme yol tarif etmenin doğru olmayacağını belirtmiştir. Ardından kantinin haritada işaretli olup olmadığını veya haritada hiç gösterilmediğini sormuştur.

**Değerlendirme:**

Yapay zekâ haritada bulunmayan bir konum için yol veya bağlantı uydurmamıştır. Kullanıcıdan ek bilgi istemiştir. Bu cevap, geliştirilmiş promptun güvenilirlik ve belirsizliği yönetme kurallarına uygun davranmıştır.

## 6. Basit ve Geliştirilmiş Promptların Karşılaştırılması

| Değerlendirme ölçütü | Basit prompt | Geliştirilmiş prompt |
|---|---|---|
| Alternatif rota | Doğru rota verdi ancak varsayım yaptı. | Doğru rotayı daha ayrıntılı açıkladı. |
| Belirsiz hedef | Ek bilgi istedi. | Başlangıç, hedef ve çevresel işaretleri daha sistematik sordu. |
| Haritada olmayan konum | Kesin rota vermedi ancak doğrulanmamış genel öneriler sundu. | Kesin rota vermedi ve harita bilgisi hakkında açıklama istedi. |
| Güvenilirlik | Bazı eksik bilgileri varsaydı. | Harita sınırlarını daha açık dikkate aldı. |
| Açıklama kalitesi | Daha genel cevaplar verdi. | Daha düzenli ve açıklayıcı cevaplar verdi. |

## 7. Genel Sonuç

Yapılan altı deney sonucunda promptların açık, ayrıntılı ve kurallara dayalı hazırlanmasının yapay zekâ cevaplarını olumlu yönde etkileyebildiği görülmüştür.

Basit promptlarda da bazı doğru cevaplar alınmıştır. Ancak özellikle eksik bilgi bulunan durumlarda yapay zekânın varsayım yapma ihtimali görülmüştür.

Geliştirilmiş promptta rol, görev, harita bilgileri, kurallar ve çıktı formatı açıkça belirtilmiştir. Bu sayede cevapların daha düzenli olması, eksik bilgilerin sorgulanması ve haritada bulunmayan konumlar için kesin rota uydurulmaması sağlanmıştır.

Bu deneyler, iyi prompt yazmanın yalnızca daha uzun talimat vermek olmadığını; yapay zekânın görevini, sınırlarını ve güvenilir cevap üretme kurallarını açıkça tanımlamak olduğunu göstermiştir.

**Sonuç olarak:** Geliştirilmiş prompt, bu deneylerde daha kontrollü, açıklayıcı ve güvenilir cevaplar üretmiştir. Ancak deney sayısı sınırlı olduğu için bu sonuçlar her durumda aynı performansın elde edileceğini garanti etmez.

## 8. Kanıtlar

Deneylere ait ekran görüntüleri GitHub deposunda paylaşılmıştır.

- deney1_basit_prompt.png
- deney2_basit_prompt.png
- deney3_basit_prompt.png
- deney4_gelistirilmis_prompt.png
- deney5_gelistirilmis_prompt.png
- deney6_gelistirilmis_prompt.png
