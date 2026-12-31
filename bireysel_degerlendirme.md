# GÖREV 4 – BİREYSEL DEĞERLENDİRME

## 1. Yapay Zekânın Kampüs Rehberinde Kullanılması

Yapay zekâ, üniversite kampüslerinde öğrencilerin ve ziyaretçilerin ihtiyaç duydukları bilgilere daha hızlı ulaşmalarını sağlamak amacıyla kullanılabilir. Akıllı Kampüs Rehberi projesinde yapay zekânın temel görevi, kullanıcıların gitmek istedikleri noktayı belirlemek, kampüs haritasındaki bağlantıları incelemek ve uygun rotayı önermektir.

Bu sistem sayesinde kullanıcılar kütüphane, laboratuvar, danışma ve öğrenci işleri gibi noktalara ulaşmak için yardım alabilir. Ayrıca kapalı yolların belirlenmesi, alternatif rotaların oluşturulması ve yön tabelalarının tanınması gibi işlemler de gerçekleştirilebilir.

Böyle bir sistemin doğru çalışabilmesi için güncel kampüs haritasına, güvenilir verilere ve doğru karar verme kurallarına ihtiyaç vardır.

## 2. Yön Tabelalarının Tanınmasında Kullanılan Yapay Zekâ Yöntemi

Kampüsteki yön tabelalarının ve işaretlerin tanınması için denetimli öğrenme yöntemi kullanılabilir.

Denetimli öğrenmede yapay zekâ modeline önceden etiketlenmiş görüntüler gösterilir. Örneğin giriş, çıkış, kütüphane, laboratuvar ve asansör tabelalarının fotoğrafları sisteme tanıtılır. Model bu görüntüler arasındaki özellikleri öğrenerek yeni bir görüntünün hangi sınıfa ait olduğunu tahmin etmeye çalışır.

Görüntü sınıflandırma işlemlerinde Evrişimsel Sinir Ağları (CNN) kullanılabilir. CNN modelleri görüntülerdeki kenar, şekil, renk ve desen gibi özellikleri öğrenebilir.

Ayrıca önceden eğitilmiş MobileNet veya ResNet gibi modeller kullanılarak transfer öğrenme yapılabilir. Böylece modelin sıfırdan eğitilmesine gerek kalmadan kampüs tabelalarına uygun hâle getirilmesi mümkün olabilir.

Ancak tabelaların farklı ışık koşullarında, farklı açılarda veya kısmen kapalı şekilde görüntülenmesi modelin başarısını etkileyebilir. Bu nedenle eğitim verilerinin çeşitli ve yeterli sayıda olması önemlidir.

## 3. ELIZA ile Günümüz Büyük Dil Modellerinin Karşılaştırılması

ELIZA, 1960'lı yıllarda Joseph Weizenbaum tarafından geliştirilen erken dönem sohbet programlarından biridir. Kullanıcının yazdığı ifadelerde belirli kelimeleri ve kalıpları tespit ederek önceden tanımlanmış cevaplar üretir.

Günümüzde kullanılan büyük dil modelleri ise çok daha geniş metin verileri üzerinden eğitilir. Kullanıcının yazdığı ifadelerin bağlamını değerlendirebilir, farklı konularda açıklamalar oluşturabilir ve doğal dile daha yakın cevaplar verebilir.

**ELIZA'nın özellikleri:**

- Önceden belirlenmiş kelime ve kalıplara dayanır.
- Sınırlı konularda cevap verebilir.
- Yeni bilgileri anlamlandırma kapasitesi oldukça sınırlıdır.
- Cevapları belirlenmiş kurallara göre oluşturur.

**Günümüz büyük dil modellerinin özellikleri:**

- Geniş veri kümeleri üzerinden eğitilir.
- Bağlamı ve kullanıcı isteğini değerlendirebilir.
- Farklı konularda açıklama ve öneri oluşturabilir.
- Karmaşık sorulara cevap verebilir.
- Yanlış veya gerçekte bulunmayan bilgiler üretebilir.

Sonuç olarak ELIZA daha çok kural ve kalıp eşleştirmesine dayanan bir sistemken günümüz büyük dil modelleri daha gelişmiş dil işleme ve metin üretme yeteneklerine sahiptir. Ancak her iki yaklaşımda da cevapların doğruluğunun kontrol edilmesi önemlidir.

## 4. Kural Tabanlı Sistemlerin Kullanım Alanları

Kural tabanlı sistemler, önceden belirlenmiş koşullara göre karar veren yapay zekâ sistemleridir.

Akıllı Kampüs Rehberi projesinde bu sistemler özellikle belirli ve kesin kuralların uygulanması gereken durumlarda kullanılabilir.

Örneğin:

- Kullanıcı hedefini belirtmediyse önce hedef sorulmalıdır.
- Başlangıç noktası bilinmiyorsa kullanıcıdan başlangıç bilgisi alınmalıdır.
- Kapalı yollar rota hesaplamasına dahil edilmemelidir.
- Haritada bulunmayan konumlar için bağlantı uydurulmamalıdır.
- Rota bulunamıyorsa kullanıcıya bu durum açıklanmalıdır.
- Her bağlantının maliyeti 1 ise en kısa rota bağlantı sayısına göre hesaplanmalıdır.

Bu kurallar sayesinde sistemin belirli durumlarda tutarlı ve kontrol edilebilir kararlar vermesi sağlanabilir.

Özellikle güvenlik açısından önemli olan kapalı yolların kullanılmaması gibi durumlarda kural tabanlı yaklaşım oldukça faydalıdır.

## 5. Yanlış Rota Önerilerini Önlemek İçin Alınabilecek Önlemler

Yapay zekâ sistemleri bazen yanlış veya eksik bilgilere dayanarak hatalı cevaplar oluşturabilir. Kampüs rehberi gibi kullanıcıları fiziksel olarak yönlendiren bir sistemde bu durum sorunlara yol açabilir.

Yanlış rota önerilerini azaltmak için aşağıdaki önlemler alınmalıdır:

1. **Güncel harita kullanımı:** Kampüs haritası düzenli olarak güncellenmelidir.
2. **Kapalı yolların kontrolü:** Kullanıma kapalı bağlantılar rota hesaplamasından çıkarılmalıdır.
3. **Rota doğrulaması:** Önerilen rotanın haritadaki bağlantılara uygunluğu kontrol edilmelidir.
4. **Eksik bilgileri sorma:** Kullanıcının hedefi veya başlangıç noktası belli değilse tahmin yapılmamalıdır.
5. **Harita dışına çıkmama:** Haritada bulunmayan yollar ve konumlar gerçekmiş gibi gösterilmemelidir.
6. **Alternatif rota hesaplama:** Bir bağlantı kapandığında diğer açık bağlantılar kullanılarak yeni rota oluşturulmalıdır.
7. **Test işlemleri:** Sistem farklı başlangıç, hedef ve kapalı yol senaryolarıyla düzenli olarak test edilmelidir.
8. **İnsan kontrolü:** Şüpheli veya doğrulanamayan durumlarda kullanıcıya yetkili bir kişiden bilgi alması önerilmelidir.

Bu önlemler sistemin güvenilirliğini artırabilir ve kullanıcıların yanlış yönlendirilme ihtimalini azaltabilir.

## 6. Kullanıcı Verilerinin Gizliliği ve Güvenliği

Akıllı kampüs rehberi gibi sistemler kullanıcıların konum bilgileri ve kullanım alışkanlıkları gibi verileri işleyebilir. Bu nedenle kişisel verilerin korunması oldukça önemlidir.

Gizliliği sağlamak için şu önlemler alınmalıdır:

- Yalnızca hizmet için gerekli olan veriler toplanmalıdır.
- Kullanıcıdan gerekli durumlarda açık rıza alınmalıdır.
- Kişisel bilgiler gereksiz yere üçüncü kişilerle paylaşılmamalıdır.
- Veriler güvenli yöntemlerle saklanmalıdır.
- Yetkisiz erişimi önlemek için erişim kontrolleri uygulanmalıdır.
- Veriler aktarılırken ve saklanırken uygun şifreleme yöntemleri kullanılmalıdır.
- Kullanım amacı sona eren veriler belirlenen saklama politikalarına göre silinmelidir.

Kullanıcıların hangi verilerinin toplandığı ve bu verilerin hangi amaçlarla kullanıldığı açıkça belirtilmelidir.

## 7. İnsan Kontrolünün Gerekli Olduğu Durumlar

Yapay zekâ her durumda tek başına karar vermemelidir. Özellikle yanlış kararların güvenlik sorunlarına yol açabileceği durumlarda insan kontrolü önemlidir.

Aşağıdaki durumlarda insan desteği alınmalıdır:

- Yapay zekânın tabelayı düşük güvenle tanıması.
- Haritada bulunmayan bir konumun sorulması.
- Birden fazla rota arasında çelişki oluşması.
- Kullanıcının hedefini açıkça belirtmemesi.
- Kampüste yeni bir yolun açılması veya mevcut bir yolun kapatılması.
- Engelli kullanıcılar için erişilebilir rota gerektiğinde.
- Acil çıkış veya güvenlik açısından önemli bir yönlendirme yapılacağında.

Bu durumlarda sistem kesin olmayan bir cevap vermek yerine kullanıcıdan ek bilgi istemeli veya yetkili bir kişiye danışılmasını önermelidir.

## 8. Proje Hakkındaki Kişisel Değerlendirmem

Bu proje sayesinde yapay zekânın yalnızca sorulara cevap veren bir teknoloji olmadığını, aynı zamanda belirli kurallar ve algoritmalar kullanarak karar verme süreçlerinde de kullanılabileceğini öğrendim.

Özellikle basit ve geliştirilmiş promptları karşılaştırdığım deneylerde, yapay zekâya verilen talimatların cevapların kalitesini etkileyebildiğini gözlemledim.

Basit promptlarda bazı durumlarda doğru cevaplar alınmasına rağmen eksik bilgiler varsayılabilmiştir. Geliştirilmiş promptlarda ise sistemin görevleri ve sınırları daha açık şekilde tanımlandığı için cevaplar daha düzenli ve kontrollü olmuştur.

Ayrıca yapay zekânın her zaman doğru bilgi vermediğini, özellikle haritada bulunmayan yerler hakkında tahmin yürütmesinin yanlış yönlendirmelere neden olabileceğini fark ettim.

Bana göre başarılı bir akıllı kampüs rehberi yalnızca hızlı cevap veren değil, gerektiğinde soru soran, emin olmadığı bilgileri belirtmekten kaçınan ve doğrulanmış verilerle çalışan bir sistem olmalıdır.

Bu projede öğrendiğim en önemli konulardan biri, yapay zekâ sistemlerinde doğruluk ve güvenilirliğin en az hız ve kullanım kolaylığı kadar önemli olduğudur.

## 9. Genel Sonuç

Akıllı Kampüs Rehberi projesi, yapay zekânın günlük hayatta karşılaşılan yön bulma problemlerine nasıl uygulanabileceğini göstermektedir.

Denetimli öğrenme, görüntü sınıflandırma, kural tabanlı sistemler, BFS algoritması ve doğru prompt hazırlama gibi yöntemler birlikte kullanılarak daha güvenilir bir sistem tasarlanabilir.

Ancak sistemin başarılı olabilmesi için güncel verilerle çalışması, sonuçlarının test edilmesi, kullanıcı gizliliğinin korunması ve gerekli durumlarda insan kontrolüne başvurulması gerekir.

Sonuç olarak yapay zekâ, doğru tasarlandığında kampüs içerisinde bilgiye ulaşmayı kolaylaştırabilir ve kullanıcı deneyimini geliştirebilir.
