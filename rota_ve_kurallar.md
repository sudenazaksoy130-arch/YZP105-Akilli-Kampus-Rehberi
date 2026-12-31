# GÖREV 1 – ROTA PLANLAMA VE KARAR KURALLARI

## 1. Giriş

Bu bölümde üniversite kampüsünde bulunan noktalar arasındaki bağlantılar incelenerek Giriş noktasından Kütüphaneye ulaşmak için en kısa rotalar belirlenmiştir.

Çalışmada tüm bağlantıların açık olduğu durum ile belirlenen bir bağlantının kapalı olduğu durum ayrı ayrı değerlendirilmiştir. Ayrıca BFS ve DFS arama algoritmaları karşılaştırılmış ve akıllı kampüs rehberinin kullanabileceği IF–THEN karar kuralları oluşturulmuştur.

## 2. Öğrenci Senaryosu

Öğrenci numaramın son rakamı çift olduğu için çift numaralı öğrencilere verilen senaryo kullanılmıştır.

Senaryo bilgileri:

- Başlangıç noktası: Giriş (G)
- Hedef nokta: Kütüphane (K)
- Kapalı bağlantı: Danışma – Kütüphane (D–K)
- Her bağlantının maliyeti: 1 adım
- Bağlantı türü: Çift yönlü

## 3. Kampüs Haritası ve Bağlantılar

Kampüste bulunan noktalar aşağıdaki gibidir:

| Sembol | Nokta |
|---|---|
| G | Giriş |
| D | Danışma |
| A | Asansör |
| K | Kütüphane |
| L | Laboratuvar |
| O | Öğrenci İşleri |

Noktalar arasındaki bağlantılar:

1. G – D
2. G – A
3. D – K
4. D – O
5. A – L
6. A – O
7. K – L

Bağlantılar çift yönlüdür. Listede bulunmayan iki nokta arasında doğrudan geçiş yapılamaz.

## 4. Tüm Bağlantılar Açıkken En Kısa Rota

İlk olarak bütün bağlantıların açık olduğu durum incelenmiştir.

Başlangıç noktası Giriş (G), hedef nokta ise Kütüphane (K) olarak belirlenmiştir.

Olası rotalar incelendiğinde:

**Birinci rota:**

G → D → K

Adımlar:
- Girişten Danışmaya geçiş: 1 adım.
- Danışmadan Kütüphaneye geçiş: 1 adım.

Toplam: 2 adım.

**İkinci rota:**

G → A → L → K

Adımlar:
- Girişten Asansöre geçiş: 1 adım.
- Asansörden Laboratuvara geçiş: 1 adım.
- Laboratuvardan Kütüphaneye geçiş: 1 adım.

Toplam: 3 adım.

Bu rotalar karşılaştırıldığında en kısa rotanın G → D → K olduğu görülmektedir.

**Sonuç: Tüm bağlantılar açıkken en kısa rota 2 adımdır.**

## 5. Kapalı Bağlantı Durumunda Alternatif En Kısa Rota

Çift numaralı öğrenci senaryosunda Danışma ile Kütüphane arasındaki D–K bağlantısı kapalıdır.

Bu nedenle G → D → K rotası kullanılamaz.

Kapalı bağlantı dikkate alınarak diğer bağlantılar incelenmiştir.

Bulunan alternatif rota:

**G → A → L → K**

Adımlar:

- Girişten Asansöre: 1 adım.
- Asansörden Laboratuvara: 1 adım.
- Laboratuvardan Kütüphaneye: 1 adım.

Toplam adım sayısı:

1 + 1 + 1 = 3 adım.

Bu rota kapalı olan D–K bağlantısını kullanmamaktadır. Ayrıca Kütüphaneye ulaşmak için 3 adımdan daha kısa geçerli bir alternatif bulunmamaktadır.

**Sonuç: D–K bağlantısı kapalıyken en kısa alternatif rota G → A → L → K olup toplam 3 adımdır.**

## 6. Rotaların Karşılaştırılması

| Durum | Rota | Adım Sayısı |
|---|---|---:|
| Tüm bağlantılar açık | G → D → K | 2 |
| D–K bağlantısı kapalı | G → A → L → K | 3 |

Kapalı bağlantı nedeniyle en kısa rota değişmiştir. Alternatif rotanın adım sayısı ilk rotaya göre 1 artmıştır.

## 7. BFS ve DFS Algoritmalarının Karşılaştırılması

### BFS (Breadth First Search)

BFS, Türkçede genişlik öncelikli arama olarak adlandırılır.

Bu algoritma başlangıç noktasından hareket ederek önce en yakın komşu noktaları ziyaret eder. Daha sonra bir sonraki seviyedeki noktalara geçer.

BFS algoritmasının özellikleri:

- Seviyeler halinde ilerler.
- Önce başlangıç noktasına yakın olan noktaları inceler.
- Ağırlıksız grafiklerde en kısa yolu bulabilir.
- Ziyaret edilen noktaları takip ederek aynı noktaların gereksiz yere tekrar incelenmesini önler.

Kampüs örneğinde BFS kullanıldığında Giriş noktasından Kütüphaneye ulaşmak için en az bağlantı içeren rota bulunabilir.

### DFS (Depth First Search)

DFS, Türkçede derinlik öncelikli arama olarak adlandırılır.

Bu algoritma bir noktadan başlayarak seçtiği yol üzerinde mümkün olduğunca derine ilerler. Gidecek başka nokta kalmadığında geri dönerek diğer yolları inceler.

DFS algoritmasının özellikleri:

- Bir yolu derinlemesine inceler.
- Geri izleme yöntemini kullanır.
- Bir hedefe ulaşabilir ancak bulduğu ilk yolun en kısa yol olacağı garanti değildir.
- Bazı durumlarda BFS'ye göre daha az bellek kullanabilir.

### BFS ve DFS Karşılaştırma Tablosu

| Özellik | BFS | DFS |
|---|---|---|
| Çalışma şekli | Genişlik öncelikli | Derinlik öncelikli |
| İlerleme | Seviye seviye | Yol boyunca derinlemesine |
| En kısa yol | Ağırlıksız grafikte bulur | Garanti etmez |
| Kullanım alanı | En kısa rota bulma | Yol ve bağlantı araştırma |
| Veri yapısı | Kuyruk (Queue) | Yığın (Stack) veya özyineleme |

### Bu Problem İçin Hangi Algoritma Daha Uygundur?

Bu problem için BFS algoritması daha uygundur.

Bunun nedeni kampüs bağlantılarının eşit maliyetli olması ve kullanıcıya mümkün olan en kısa rotanın sunulmasının istenmesidir.

BFS, başlangıç noktasından itibaren bağlantıları seviyeler halinde inceleyerek hedefe en az adımda ulaşan rotayı bulabilir.

DFS ise önce bir yolu derinlemesine inceleyebilir ve daha uzun bir rota bulabilir. Bu nedenle en kısa rotayı garanti etmez.

**Sonuç olarak, akıllı kampüs rehberinde en kısa yol bulma işlemi için BFS algoritmasının kullanılması daha doğru bir tercihtir.**

## 8. IF–THEN Karar Kuralları

Akıllı kampüs rehberinin farklı durumlarda doğru karar verebilmesi için kural tabanlı bir yaklaşım kullanılabilir.

IF–THEN yapısı, bir koşul gerçekleştiğinde sistemin nasıl davranması gerektiğini belirler.

### Kural 1: Bağlantının Kapalı Olması

**IF:** Kullanıcının gitmek istediği rotada bulunan bir bağlantı kapalıysa,

**THEN:** Sistem kapalı bağlantıyı rota hesaplamasından çıkarır ve açık bağlantıları kullanarak alternatif en kısa rotayı hesaplar.

**Kendi senaryomdaki uygulaması:**

Benim senaryomda hedef Kütüphane (K), kapalı bağlantı ise Danışma–Kütüphane (D–K) bağlantısıdır.

Kullanıcı Giriş noktasından Kütüphaneye gitmek istediğinde sistem D–K bağlantısının kapalı olduğunu kontrol eder.

Bu bağlantıyı kullanmadan G → A → L → K rotasını oluşturur ve kullanıcıya 3 adımlık alternatif yolu gösterir.

### Kural 2: Kullanıcının Hedefini Belirtmemesi

**IF:** Kullanıcı kampüs içerisinde bir yere gitmek istediğini söylüyor ancak hedef noktayı belirtmiyorsa,

**THEN:** Sistem doğrudan rota oluşturmaz. Kullanıcıya hangi noktaya gitmek istediğini sorar.

**Kendi senaryomdaki uygulaması:**

Kullanıcı "Bir yere gitmem gerekiyor, bana yol göster." dediğinde sistem hedef bilgisi olmadığını fark eder.

Bu durumda kullanıcıya "Hangi noktaya gitmek istiyorsunuz? Kütüphane, Laboratuvar, Danışma, Asansör veya Öğrenci İşleri seçeneklerinden birini belirtebilir misiniz?" şeklinde açıklayıcı bir soru sorar.

Kullanıcı hedefini belirttikten sonra rota hesaplama işlemi gerçekleştirilir.

## 9. Genel Değerlendirme

Bu görevde kampüs haritası kullanılarak en kısa rota hesaplamaları yapılmıştır. Tüm bağlantılar açıkken Girişten Kütüphaneye ulaşmak için 2 adımlık G → D → K rotası bulunmuştur.

D–K bağlantısı kapatıldığında ise alternatif olarak 3 adımlık G → A → L → K rotası belirlenmiştir.

BFS ve DFS algoritmaları incelenmiş ve eşit maliyetli bağlantılardan oluşan bu problemde en kısa rotayı bulmak için BFS'nin daha uygun olduğu sonucuna ulaşılmıştır.

Ayrıca kapalı bağlantılar ve eksik hedef bilgisi gibi durumlarda sistemin nasıl davranması gerektiğini açıklayan iki IF–THEN karar kuralı oluşturulmuştur.

Bu çalışma sonucunda güvenilir bir kampüs rehberinin yalnızca yol tarif etmesinin yeterli olmadığı, aynı zamanda bağlantı durumlarını kontrol etmesi ve eksik bilgiler karşısında kullanıcıdan açıklama istemesi gerektiği anlaşılmıştır.
