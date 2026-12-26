#ALGORİTMA VE VERİ YAPILARI

##Algoritma:
Bir problemi çözmek için izlenen sıralı ve mantıklı adımlar bütünüdür.

Örneğin bir listedeki en büyük sayıyı bulmak için:
İlk sayıyı en büyük kabul ederiz.
Listedeki diğer sayıları sırayla kontrol ederiz.
Daha büyük bir sayı bulursak mevcut en büyük sayıyı güncelleriz.
Listenin sonuna geldiğimizde en büyük sayıyı elde ederiz.

##Veri yapısı (Data Structure): 
Verilerin bilgisayar ortamında düzenli bir şekilde saklanmasını, yönetilmesini ve kullanılmasını sağlayan yapılardır.

Örneğin bir kütüphane sisteminde:
Kitapların listelenmesi için dizi veya liste,
Kitap numarasına göre hızlı arama için HashMap,
Son yapılan işlemi geri almak için Stack,
Ödünç alma taleplerini sırayla işlemek için Queue kullanılabilir.


##Neden Veri Yapılarına İhtiyaç Duyarız?

Veri yapılarının temel amacı büyük miktardaki verileri daha düzenli ve verimli yönetebilmektir.

Örneğin bir uygulamada 10.000 kullanıcının bilgilerini sakladığımızı düşünelim.
Bu kullanıcıları:
Listelemek,
Kullanıcı adına göre aramak,
Yeni kullanıcı eklemek,
Kullanıcı silmek,
Kullanıcı bilgilerini güncellemekBisteyebiliriz.
Bütün bu işlemleri tek bir yöntemle gerçekleştirmek her zaman verimli olmayabilir.
Bazı veri yapıları arama işlemlerinde, bazıları ekleme ve silme işlemlerinde, bazıları ise verileri belirli bir sırayla işlemekte daha avantajlıdır.

##Veri yapılarının sağladığı avantajlar
Verilerin düzenli saklanmasını sağlar.
Veri erişimini kolaylaştırır.
Arama, ekleme ve silme işlemlerinin performansını etkiler.
Bellek kullanımının yönetilmesine yardımcı olur.
Büyük ölçekli uygulamaların daha verimli geliştirilmesini sağlar.
Kodun daha anlaşılır ve yönetilebilir olmasına katkıda bulunur.


Veri yapısı seçimi neden önemlidir?
Performansı etkiler.
Belleğin daha verimli kullanılmasını sağlar.
Verilere erişimi kolaylaştırır.
Kodun daha düzenli olmasına yardımcı olur.
Büyük ölçekli uygulamaların daha verimli çalışmasını sağlar.

##Big-O Notasyonu Nedir?
Big-O, bir algoritmanın girdi miktarı arttığında çalışma maliyetinin nasıl değiştiğini ifade etmek için kullanılan matematiksel gösterimdir. 
Başka bir ifadeyle algoritmanın verimliliğini değerlendirmemizi sağlar.
Bir algoritmanın ne kadar hızlı veya yavaş çalışacağını anlamak için önemlidir.
Big-O değerlendirmesinde genellikle girdi sayısı arttıkça işlem sayısının nasıl büyüdüğüne bakılır.

##Temel Big-O türleri

##O(1) – Sabit Zaman
Veri miktarı ne kadar artarsa artsın işlem yaklaşık olarak aynı sayıda adımda gerçekleştirilir.
Örnek: Bir dizinin belirli indeksindeki elemana erişmek.
sayilar = [10, 20, 30, 40, 50]
print(sayilar[2])
Listenin kaç elemanı olursa olsun doğrudan indeks üzerinden erişim yapılır.


##O(n) – Doğrusal Zaman
İşlem sayısı veri miktarıyla doğru orantılı olarak artar.
Örnek: Bir listedeki bütün elemanları dolaşmak.
sayilar = [10, 20, 30, 40, 50]
for sayi in sayilar:
    print(sayi)
5 eleman varsa 5, 100 eleman varsa 100 eleman kontrol edilir.

##O(n²) – Karesel Zaman
İşlem sayısı veri miktarının karesiyle orantılı büyür.
Genellikle iç içe döngülerde karşılaşılır.
sayilar = [1, 2, 3, 4]
for i in sayilar:
    for j in sayilar:
        print(i, j)
4 eleman için 16 işlem çifti oluşturulur. Veri sayısı arttıkça işlem maliyeti çok daha hızlı büyür.

##O(log n) – Logaritmik Zaman
Her adımda arama alanının önemli bir kısmı elenir. Veri miktarı artsa bile işlem sayısı yavaş artar.
Örnek: Sıralı bir listede Binary Search (İkili Arama) algoritması.


##O(n log n) – Doğrusal Logaritmik Zaman
Özellikle verimli sıralama algoritmalarında görülür.
Örnek: Merge Sort ve Heap Sort.

##Big-O karşılaştırması

Big-O              Anlamı                       Genel verimlilik
O(1)                Sabit                         Çok iyi
O(log n)           Logaritmik                      Çok iyi
O(n)                Doğrusal                          İyi
O(n log n)         Doğrusal logaritmik           Genellikle iyi
O(n²)                  Karesel                Büyük verilerde maliyetli

Genel olarak girdi büyüdükçe O(1), O(log n) ve O(n) gibi karmaşıklıklar daha avantajlıdır.

Önemli: Big-O doğrudan saniye cinsinden çalışma süresini göstermez. Girdi büyüklüğüne bağlı olarak algoritmanın maliyetinin nasıl büyüdüğünü açıklar. 
Ayrıca genellikle sabit katsayılar ve daha düşük dereceli terimler dikkate alınmaz.

##Temel Veri Yapıları
##Array (Dizi)

Array, aynı veri türündeki veya belirli dillerde farklı türlerdeki elemanların sıralı şekilde tutulmasını sağlayan veri yapısıdır.
Elemanlara indeks numarasıyla erişilir. İndeksler genellikle 0'dan başlar.

Temel özellikleri:
Elemanlar sıralı şekilde tutulur.
İndeks kullanılarak elemana doğrudan erişilebilir.
İndeks üzerinden erişim O(1) zaman karmaşıklığındadır.
Arama, sıralanmamış bir dizide genellikle O(n) sürer.
Araya eleman eklemek veya silmek, elemanların kaydırılmasını gerektirebilir.

Python'daki list yapısı dinamik dizidir. Yani eleman sayısı gerektiğinde otomatik olarak artırılabilir.

Nerede kullanılır?
Öğrenci listeleri
Ürün listeleri
Sınav notları
Birbiriyle ilişkili sıralı veriler

##Linked List (Bağlı Liste)
Linked List, elemanların birbirine bağlantılar aracılığıyla bağlandığı veri yapısıdır.

Her eleman bir Node (düğüm) olarak adlandırılır. Bir düğüm genellikle iki temel bilgi taşır:
Verinin kendisi
Bir sonraki düğümün adresi veya referansı

Son düğümün sonraki bağlantısı boş olur (None/null).

Temel özellikleri:
Elemanlar bellekte yan yana bulunmak zorunda değildir.
Elemanlar birbirlerine referanslarla bağlanır.
Belirli bir elemana indeksle doğrudan erişim yoktur.
Bir elemana ulaşmak için bağlantılar takip edilir.
Konumu bilinen bir düğümün bağlantısını değiştirmek O(1) olabilir.

##Array ile farkı:
Array'de belirli bir indekse doğrudan ulaşabiliriz. Linked List'te ise ilgili elemana ulaşmak için listeyi baştan itibaren takip etmemiz gerekir.

Nerede kullanılır?
Sıralı ekleme ve silme işlemlerinin yoğun olduğu yapılar,
Bazı bellek yönetimi uygulamaları,
Stack ve Queue gibi yapıların uygulanması.

##Stack (Yığın)
Stack, LIFO (Last In, First Out) mantığıyla çalışan veri yapısıdır.
Türkçesiyle: Son giren, ilk çıkar.
Bir tabak yığınını düşünelim. En son koyduğumuz tabağı ilk alırız.

Temel işlemleri:
Push: Yığına eleman ekler.
Pop: En üstteki elemanı çıkarır.
Peek/Top: En üstteki elemana bakar, silmez.
Bu işlemler uygun bir Stack uygulamasında genellikle O(1) zaman karmaşıklığındadır.

Nerede kullanılır?
Geri alma (Undo) işlemleri
Tarayıcı geçmişinde geri gitme mantığı
Fonksiyon çağrılarının yönetimi
Parantez kontrolü
Metin düzenleyicilerindeki bazı işlem geçmişleri

##Queue (Kuyruk)
Queue, FIFO (First In, First Out) mantığıyla çalışan veri yapısıdır.
Türkçesiyle: İlk giren, ilk çıkar.
Market kasasındaki sırayı düşünelim. İlk sıraya giren kişi ilk hizmet alır.

Temel işlemleri:
Enqueue: Kuyruğa eleman ekler.
Dequeue: Kuyruğun başındaki elemanı çıkarır.
Front/Peek: İlk elemanı gösterir.

Uygun bir Queue uygulamasında bu temel işlemler genellikle O(1) karmaşıklığındadır.

Nerede kullanılır?
Yazıcıya gönderilen belgelerin sıralanması
İşlem kuyrukları
Müşteri hizmetleri sistemleri
Görevlerin sırayla işlenmesi
Ağ paketlerinin yönetimi

##HashMap (Hash Tablosu)
HashMap, verileri anahtar-değer (Key-Value) mantığıyla saklayan veri yapısıdır.
Her veriye bir anahtar üzerinden ulaşılır.

Örneğin bir öğrenci sisteminde:
ogrenci = {
    "ad": "Ahmet",
    "yas": 21,
    "bolum": "Yazılım Geliştirme"
}

print(ogrenci["ad"])

Çıktı: Ahmet

Burada:
Key (Anahtar): ad
Value (Değer): Ahmet

Temel özellikleri:
Veriler anahtar-değer şeklinde tutulur.
Anahtar üzerinden arama oldukça hızlıdır.
Arama, ekleme ve silme işlemleri ortalama O(1) karmaşıklığındadır.
Çok fazla çakışma (Collision) yaşanırsa performans düşebilir.


##Collision (Çakışma) nedir?
Farklı anahtarların aynı hash konumuna yönlendirilmesine çakışma denir. Hash tabloları bu durumu yönetmek için çeşitli yöntemler kullanır.

Nerede kullanılır?
Kullanıcı bilgileri
Telefon rehberleri
Ürün numarasıyla ürün bulma
Kelime sayma uygulamaları
Hızlı veri erişimi gereken sistemler

Python'da Dictionary (dict), HashMap mantığıyla çalışan bir veri yapısıdır.

##Veri Yapılarının Karşılaştırılması
Veri Yapısı               Temel Mantık                        En Önemli Avantajı
Array                İndeksli sıralı veriler                   Hızlı indeks erişimi
Linked List          Düğümler ve bağlantılar              Bağlantı değiştirerek ekleme/silme
Stack                         LIFO                          Son eklenen elemana hızlı erişim
Queue                         FIFO                      İlk eklenen elemanı önce işleme
HashMap                     Key-Value                              Anahtarla hızlı erişim


##Temel işlem karmaşıklıkları
Aşağıdaki tablo, yaygın uygulamalar için genel karmaşıklıkları gösterir.

Veri Yapısı             Erişim                     Arama          Ekleme             Silme
Array                    O(1)                      O(n)         Sona O(1)*          Araya O(n)
Linked List              O(n)                      O(n)         Başa O(1)           Başı silme O(1)
Stack                    O(n)**                    O(n)**         O(1)                O(1)
Queue                    O(n)**                    O(n)**         O(1)                O(1)
HashMap               Anahtarla O(1)*              O(1)*          O(1)*               O(1)*


##Hangi Durumda Hangi Veri Yapısı Kullanılır?
Bir yazılımcının yalnızca veri yapılarının isimlerini bilmesi yeterli değildir. Hangi problemin hangi veri yapısıyla daha verimli çözülebileceğini de bilmesi gerekir.

Örneğin:
Bir öğrenci listesinde elemanlara indeksle erişmek istiyorsak Array tercih edebiliriz.
Elemanların bağlantılar üzerinden yönetilmesi ve belirli konumlardaki ekleme/silme işlemleri önemliyse Linked List düşünülebilir.
Son yapılan işlemin ilk geri alınması gerekiyorsa Stack kullanabiliriz.
Müşterilerin geliş sırasına göre hizmet alması gerekiyorsa Queue kullanabiliriz.
Bir ürünün numarasını kullanarak hızlıca bulmak istiyorsak HashMap tercih edebiliriz.

Veri yapısı seçerken şu soruları sormak gerekir:
Verilere nasıl erişeceğim?
Ne sıklıkla veri ekleyeceğim veya sileceğim?
Verileri belirli bir sırada mı tutmalıyım?
Arama işlemi ne kadar önemli?
Bellek ve performans açısından hangi yapı daha uygun?

## Arama Algoritmaları
##Linear Search (Doğrusal Arama)
Listedeki elemanlar sırayla kontrol edilir.

def linear_search(liste, hedef):
    for i in range(len(liste)):
        if liste[i] == hedef:
            return i

    return -1

En iyi durum: O(1)
Ortalama durum: O(n)
En kötü durum: O(n)

Sıralı olmayan listelerde de kullanılabilir.

## Binary Search (İkili Arama)
Sıralanmış bir listede arama alanını her adımda ikiye böler.

def binary_search(liste, hedef):
    sol = 0
    sag = len(liste) - 1

    while sol <= sag:
        orta = (sol + sag) // 2

        if liste[orta] == hedef:
            return orta

        elif liste[orta] < hedef:
            sol = orta + 1

        else:
            sag = orta - 1

    return -1

En iyi durum: O(1)
Ortalama durum: O(log n)
En kötü durum: O(log n)

Binary Search için verilerin sıralı olması gerekir.

## Sıralama Algoritmaları
Sıralama algoritmaları, verileri belirli bir düzene göre düzenlemek için kullanılır.

##Bubble Sort
Yan yana bulunan elemanları karşılaştırır. Sırası yanlış olan elemanları yer değiştirir.

Ortalama karmaşıklık: O(n²)
En kötü durum: O(n²)
En iyi durum: Optimize edilmiş sürümde O(n)

## Selection Sort
Her adımda sıralanmamış bölümdeki en küçük elemanı bulur ve doğru konuma yerleştirir.

Ortalama: O(n²)
En kötü: O(n²)
En iyi: O(n²)

## Insertion Sort
Elemanları sıralı bölüm içerisine uygun konumlarına yerleştirir.

Ortalama: O(n²)
En kötü: O(n²)
En iyi: O(n)

##Merge Sort
Listeyi küçük parçalara ayırır, parçaları sıralar ve birleştirir.

Ortalama: O(n log n)
En kötü: O(n log n)
Ek bellek: Genellikle O(n)

##Quick Sort
Bir pivot eleman seçer ve diğer elemanları pivotun küçük ve büyük taraflarına ayırır.

Ortalama: O(n log n)
En kötü: O(n²)

Sıralama algoritması seçimi, veri miktarına ve ihtiyaca göre yapılmalıdır.

## Recursion (Özyineleme)
Recursion, bir fonksiyonun kendisini çağırmasıdır.
Özellikle ağaçlar, grafikler ve bazı böl-parçala algoritmalarında kullanılır.
Bir özyinelemeli fonksiyonda iki önemli bölüm bulunur:
Base Case: Fonksiyonun durmasını sağlayan koşul.
Recursive Case: Fonksiyonun kendisini tekrar çağırdığı bölüm.

Örnek:

def faktoriyel(n):
    if n == 1:
        return 1

    return n * faktoriyel(n - 1)

print(faktoriyel(5))

Çıktı: 120

Bu örnekte fonksiyon 5'ten başlayarak kendisini daha küçük değerlerle çağırır ve sonuçları birleştirir.
Base Case bulunmazsa fonksiyon sürekli kendisini çağırabilir ve RecursionError oluşabilir.



##EK KAVRAMLAR
1. Time Complexity (Zaman Karmaşıklığı): Bir algoritmanın girdi miktarına bağlı olarak işlem maliyetinin nasıl arttığını açıklar.

2. Space Complexity (Alan Karmaşıklığı): Bir algoritmanın çalışırken kullandığı ek belleğin girdi miktarına göre nasıl değiştiğini ifade eder.

3. Searching (Arama): Bir veri grubunda istenen elemanı bulma işlemidir. Linear Search ve Binary Search temel arama algoritmalarıdır.

4. Tree (Ağaç): Verilerin hiyerarşik şekilde tutulmasını sağlayan veri yapısıdır. Dosya sistemleri ve arama yapılarında kullanılır.

5. Graph (Graf): Düğümler ve bu düğümler arasındaki bağlantılardan oluşur. Sosyal ağlar, haritalar ve bağlantı sistemlerinde kullanılır.

6. Set (Küme): Tekrarlanan elemanları barındırmayan veri yapısıdır. Python'da set ile kullanılır.
