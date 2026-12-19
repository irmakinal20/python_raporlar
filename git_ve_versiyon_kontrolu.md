#GİT VE VERSİYON KONTROLÜ

##Versiyon Kontrol Sistemi Nedir?
Versiyon kontrol sistemi (Version Control System – VCS), yazılım projelerinde yapılan değişiklikleri takip etmeyi, geçmiş sürümlere dönmeyi ve birden fazla geliştiricinin aynı proje üzerinde çalışmasını sağlayan sistemdir.

Bir yazılım geliştirirken kod sürekli değişir:
- Yeni özellikler eklenir.
- Mevcut özellikler geliştirilir.
- Hatalar düzeltilir.
- Gereksiz kodlar kaldırılır.
- Dosyaların içerikleri güncellenir.
Bu değişiklikler kontrol edilmezse projenin hangi aşamada olduğu, hangi kodun neden değiştirildiği ve eski sürümlere nasıl dönüleceği karışabilir.
Versiyon kontrol sistemleri bu sorunları çözer.

##Versiyon kontrol sistemlerinin sağladığı avantajlar:

1. Geçmişi takip etme: Projede geçmişte yapılan değişiklikler görüntülenebilir.
2. Eski sürümlere dönme: Hatalı bir değişiklik yapıldığında önceki sürümlere dönülebilir.
3. Ekip çalışması: Birden fazla geliştirici aynı projede çalışabilir.
4. Değişiklikleri karşılaştırma: İki sürüm arasındaki kod farklılıkları görülebilir.
5. Güvenli geliştirme: Yeni özellikler ana projeyi bozmadan geliştirilebilir.
6. Sorumluluk takibi: Hangi geliştiricinin hangi değişikliği yaptığı görülebilir.

##Versiyon kontrol sistemlerinin türleri
  Tür	                                Açıklama
Local VCS                  Sürümleri tek bilgisayarda takip eder.
Centralized VCS	           Merkezi bir sunucu üzerinden çalışır.
Distributed VCS	           Her geliştiricide projenin geçmişini içeren yerel depo bulunur.

Git, Distributed Version Control System (Dağıtık Versiyon Kontrol Sistemi) kategorisindedir.

##Git Nedir?
Git, yazılım projelerindeki değişiklikleri takip etmek ve yönetmek için kullanılan dağıtık bir versiyon kontrol sistemidir.
2005 yılında Linus Torvalds tarafından geliştirilmiştir.

 Git sayesinde geliştiriciler:
- Projelerinin geçmişini saklayabilir.
- Kod değişikliklerini kaydedebilir.
- Farklı geliştirme dalları oluşturabilir.
- Ekip arkadaşlarıyla kod paylaşabilir.
- Değişiklikleri birleştirebilir.
- Hatalı değişiklikleri geri alabilir.

##Git ile GitHub aynı şey değildir.
        Git	                                                         GitHub
Versiyon kontrol sistemidir.	                       Git depolarını barındıran çevrim içi platformdur.
Bilgisayarda yerel olarak çalışır.	                   İnternet üzerinden erişilir.
Commit, branch, merge gibi işlemleri yönetir.	       Kod paylaşımı, Pull Request ve ekip iş birliği sağlar.
İnternet olmadan da kullanılabilir.	                   Çevrim içi hizmetlerinden yararlanmak için internet gerekir.


##Git'in Temel Çalışma Mantığı

##Working Directory (Çalışma Dizini):
Projenin üzerinde çalıştığın gerçek dosyalarının bulunduğu yerdir.
Örneğin:
- main.py dosyasına yeni bir fonksiyon ekledin.
- kitap.py dosyasındaki bir hatayı düzelttin.
- Yeni bir uye.py dosyası oluşturdun.
Bu değişiklikler henüz commit olarak kaydedilmemiştir.

##Staging Area (Hazırlık Alanı)
Yaptığın değişikliklerden hangilerini bir sonraki commit işlemine dahil edeceğini seçtiğin alandır.
Örneğin üç dosyada değişiklik yaptın ama yalnızca ikisini kaydetmek istiyorsun.

git add main.py
git add kitap.py
Bu iki dosya staging area alanına eklenir.
Buradaki önemli nokta: git add değişiklikleri GitHub'a göndermez. Sadece commit için hazırlar.

##Repository (Depo)
Git'in proje geçmişini ve commit kayıtlarını tuttuğu alandır.
Repository iki şekilde karşına çıkar:
- Local Repository: Bilgisayarındaki Git deposu.
- Remote Repository: GitHub gibi bir platformda bulunan uzak depo.
Yerel depodaki commit'leri uzak depoya göndermek için git push kullanılır.

##Git'in Temel Mantığı: Snapshot, Commit ve Branch
##Snapshot Nedir?
Snapshot, projenin belirli bir andaki kayıtlı durumunun görüntüsüdür.
Git, commit oluşturduğunda projenin o andaki dosya durumunu kaydeder.
Örneğin:

Bir projenin zaman içindeki durumu
1.İlk Snapshot
  Proje oluşturuldu. main.py ve kitap.py dosyaları mevcut.
   
2.İkinci Snapshot
  Kitap ekleme ve listeleme özellikleri eklendi.
   
3.Üçüncü Snapshot
  Üye yönetimi özelliği eklendi.
   
4.Dördüncü Snapshot
  Kitap ödünç alma ve iade işlemleri tamamlandı.
  
Burada her snapshot projenin belirli bir kayıtlı durumunu temsil eder.

##Git'in snapshot mantığıyla çalışması ne demektir?:
Git, her commit'te yalnızca değişikliklerin listesini tutan basit bir sistem değildir. 
Dosyaların kayıtlı durumlarını referans alan bir yapı kullanır. Değişmeyen dosyalar için yeniden kopya oluşturmak yerine önceki içeriklere referans verebilir.

##Commit Nedir?
Commit, projede yapılan değişikliklerin Git deposuna kaydedilmesidir.
Her commit belirli bir değişikliği temsil eder ve bir açıklama mesajı içerir.

Örneğin:
git add .
git commit -m "feat: kitap ekleme özelliği eklendi"

Bu işlemde:
- git add . bütün uygun değişiklikleri staging alanına ekler.
- git commit değişiklikleri kaydeder.
- -m commit mesajını belirtir.
- Tırnak içindeki metin yapılan değişikliği açıklar.
Bir commit oluşturulduğunda Git bu kayda benzersiz bir kimlik (hash) verir.

##yi bir commit mesajı nasıl yazılır?
Commit mesajı kısa, anlaşılır ve yapılan değişikliği açıklayıcı olmalıdır.

 Kötü commit mesajı                     İyi commit mesajı
  güncelleme	                feat: üye kayıt sistemi eklendi
  düzeltme	                    fix: kitap arama hatası giderildi
  değişiklik	                refactor: kitap sınıfı düzenlendi
  son hali	                    docs: README dosyası güncellendi
  
 Profesyonel projelerde sıkça kullanılan Conventional Commits yaklaşımında bazı ön ekler bulunur:
  Ön ek	              Kullanım amacı
  feat:	            Yeni özellik
  fix:	            Hata düzeltmesi
  docs:	             Dokümantasyon değişikliği
  refactor:	         Davranışı değiştirmeden kod düzenlemesi
  test:	             Test ekleme veya düzenleme
  style:	          Kod biçimlendirme değişikliği
  chore:	          Bakım ve yardımcı işler
 
 ##Commit neden önemlidir?
Bir projede onlarca veya yüzlerce commit bulunabilir.
Böylece geliştirici:
- Hangi özelliğin ne zaman eklendiğini görebilir.
- Hatalı değişikliğin hangi commit ile geldiğini bulabilir.
- Eski kodlarla yeni kodları karşılaştırabilir.
- Ekip arkadaşlarının yaptığı işlemleri inceleyebilir.


##Branch Nedir?
Branch, Git'te farklı geliştirme çalışmalarını birbirinden ayırmak için oluşturulan daldır.
Örneğin bir kütüphane otomasyonu geliştiriyorsun.

Ana projede şu özellikler mevcut:
- Kitap ekleme
- Kitap listeleme
- Üye yönetimi
Sen yeni bir ödünç alma özelliği geliştirmek istiyorsun.
Bunu doğrudan ana kod üzerinde yapmak yerine yeni bir branch oluşturabilirsin.

Bu komut yeni bir branch oluşturur.
git branch feature/odunc-alma

Ardından bu dala geçersin:
git switch feature/odunc-alma


##Branch kullanmanın avantajları
1. Ana proje bozulmadan yeni özellik geliştirilebilir.
2. Birden fazla özellik birbirinden bağımsız geliştirilebilir.
3. Hatalı kodlar ana projeye aktarılmadan incelenebilir.
4. Ekip üyeleri farklı branch'lerde çalışabilir.
5. Geliştirme süreci daha düzenli yürütülebilir.


##Git'te Bilinmesi Gereken Temel Komutlar

##Proje ve depo oluşturma
 Komut	                      Açıklama
git init        	Bulunulan klasörde Git deposu oluşturur.
git clone URL	    Uzak depoyu bilgisayara kopyalar.
git status	        Değişikliklerin mevcut durumunu gösterir.
git log	            Commit geçmişini gösterir.
git log --oneline	Commit geçmişini kısa biçimde gösterir.


##Değişiklikleri kaydetme
  Komut                  	            Açıklama
git add dosya.py	         Belirli dosyayı staging alanına ekler.
git add .	                 Mevcut dizindeki uygun değişiklikleri ekler.
"git commit -m ""mesaj"""	 Değişiklikleri commit eder.
git diff	                 Henüz staging alanına eklenmemiş değişiklikleri gösterir.
git diff --staged	         Staging alanındaki değişiklikleri gösterir.


## Branch işlemleri
 Komut                       	Açıklama
git branch        	     Branch listesini gösterir.
git branch isim        	 Yeni branch oluşturur.
git switch isim	         Branch değiştirir.
git switch -c isim	     Yeni branch oluşturup geçiş yapar.
git merge isim	         Belirtilen branch'i mevcut branch ile birleştirir.
git branch -d isim	     Birleştirilmiş branch'i siler.


## Uzak depo işlemleri
  Komut	                           Açıklama
git remote -v	               Uzak depo adreslerini gösterir.
git remote add origin URL	   Uzak depo bağlantısı ekler.
git push	                 Commit'leri uzak depoya gönderir.
git pull	                Uzak değişiklikleri indirip mevcut branch'e entegre eder.
git fetch	                Uzak değişiklikleri indirir ancak mevcut branch ile birleştirmez.

Özellikle fetch ve pull arasındaki farkı bilİnmeli.
- fetch: Uzak depodaki güncellemeleri getirir ama kendi branch'ine otomatik olarak birleştirmez.
- pull: Uzak değişiklikleri getirir ve yapılandırmaya göre merge veya rebase ile entegre eder.


## Geri alma ve düzeltme komutları
  Komut                          	             Açıklama
git restore dosya.py	            Dosyanın henüz staging'e alınmamış değişikliklerini geri alır.
git restore --staged dosya.py	    Dosyayı staging alanından çıkarır.
git revert commit_id	            Belirtilen commit'in etkisini tersine çeviren yeni commit oluşturur.
git reset --soft HEAD~1	            Son commit'i geri alır, değişiklikleri staging alanında tutar.
git reset --hard HEAD~1	            Son commit'i ve ilgili çalışma değişikliklerini geri alır; veri kaybına neden olabilir.


##Merge ve Rebase Arasındaki Fark
Merge ve rebase, farklı branch'lerdeki değişiklikleri bir araya getirmek için kullanılan iki yöntemdir.
İkisi de farklı geliştirme dallarındaki kodları entegre edebilir ancak çalışma biçimleri farklıdır.

##Merge Nedir?
Merge, iki branch'teki değişiklikleri birleştirme işlemidir.

Örneğin:
- main branch'inde kitap listeleme özelliği bulunuyor.
- feature/odunc-alma branch'inde ödünç alma özelliği geliştiriliyor.
İşlem tamamlandığında feature branch'ini main ile birleştirebilirsin.
Merge işlemi sonucunda Git, branch geçmişini koruyarak birleştirme yapar. Gerekli olduğunda merge commit oluşturur.

Merge avantajları:
- Branch geçmişi korunur.
- Ekip çalışmalarının nasıl birleştiği görülebilir.
- Birleştirme işlemi açıkça takip edilebilir.
- Ortak projelerde geçmişin izlenmesini kolaylaştırır.

Merge dezavantajları:
- Çok fazla merge işlemi geçmişi karmaşıklaştırabilir.
- Commit grafiği daha kalabalık görünebilir.

##Rebase Nedir?
Rebase, bir branch'in commit geçmişini başka bir branch'in güncel başlangıç noktası üzerine yeniden uygulama işlemidir.
Örneğin feature/odunc-alma branch'inde çalışırken main branch'ine yeni commit'ler eklenmiş olsun.

Feature branch'ini güncel main üzerine taşımak için:
git switch feature/odunc-alma
git rebase main
Git, feature branch'indeki commit'leri güncel main'in üzerine yeniden uygular.

Rebase avantajları
- Daha doğrusal ve sade bir commit geçmişi oluşturur.
- Branch geçmişini takip etmek kolaylaşabilir.
- Birleştirme öncesinde güncel kodla çalışmayı sağlar.

Rebase dezavantajları
- Commit kimlikleri değişebilir.
- Geçmiş yeniden yazıldığı için dikkatli kullanılmalıdır.
- Ortak kullanılan branch'lerde sorun oluşturabilir.

##Merge Conflict (Birleştirme Çakışması)
Merge conflict, farklı branch'lerde aynı dosyanın aynı veya birbiriyle uyumsuz bölümlerinde değişiklik yapıldığında Git'in hangi değişikliği kullanacağına karar verememesi durumudur.

##Pull Request (PR) Nedir?
Pull Request, bir geliştiricinin kendi branch'inde yaptığı değişikliklerin başka bir branch'e, genellikle ana branch'e, alınmasını incelemeye sunmasıdır.
Pull Request özellikle ekip çalışmalarında kullanılır.

Örneğin iki kişilik bir yazılım ekibinde çalışıyorsun:
- Sen kitap yönetimi özelliğini geliştiriyorsun.
- Ekip arkadaşın üye yönetimi özelliğini geliştiriyor.
- İkiniz de ayrı branch'lerde çalışıyorsunuz.
Sen geliştirmeyi tamamladığında doğrudan main branch'ine kod göndermek yerine Pull Request açarsın.
Ekip arkadaşın kodunu inceler, hataları veya eksiklikleri belirtir. Değişiklikler onaylandıktan sonra main branch'ine birleştirilir.

##Pull Request Code Review Nasıl Yapılır?
Code Review, bir geliştiricinin başka bir geliştiricinin yazdığı kodu incelemesi ve değerlendirmesidir.
Amaç yalnızca kodda hata aramak değildir. Kodun kalitesini, güvenilirliğini ve sürdürülebilirliğini artırmaktır.

Bir yazılım geliştiricisi Pull Request incelerken şu konulara dikkat etmelidir:

1- Kodun doğruluğu
- Kod istenen özelliği doğru şekilde gerçekleştiriyor mu?
- Yanlış sonuç üreten işlemler var mı?
- Eksik veya hatalı koşullar bulunuyor mu?
- Sınır durumları düşünülmüş mü?

2- Kodun okunabilirliği
- Değişken isimleri anlaşılır mı?
- Fonksiyonlar uygun isimlendirilmiş mi?
- Gereksiz tekrarlar bulunuyor mu?
- Kod gereğinden fazla karmaşık mı?

3- Güvenlik
- Şifre veya API anahtarı gibi gizli bilgiler yanlışlıkla eklenmiş mi?
- Kullanıcıdan alınan veriler uygun şekilde kontrol ediliyor mu?
- Yetkilendirme kontrolleri doğru mu?
- SQL Injection gibi güvenlik açıkları oluşabilir mi?

4- Performans
- Gereksiz döngüler var mı?
- Aynı işlem tekrar tekrar yapılıyor mu?
- Bellek gereksiz kullanılıyor mu?
- Büyük verilerde performans sorunu oluşabilir mi?

5- Testler
- Yeni özellik için test yazılmış mı?
- Eski özellikler bozulmuş mu?
- Testler başarıyla geçiyor mu?

##Git ile Ekip Çalışması Nasıl Yürütülür?
Gerçek yazılım projelerinde ekip üyelerinin aynı dosyalar üzerinde çalışması oldukça yaygındır.Bu nedenle ortak bir Git çalışma düzeni oluşturulmalıdır.
Her geliştirici kendi branch'inde çalışır.

Genel çalışma sırası:
1. Ana branch güncellenir.
2. Geliştirici kendi branch'ini oluşturur.
3. İlgili özelliği geliştirir.
4. Değişiklikleri commit eder.
5. Uzak depoya push yapar.
6. Pull Request açar.
7. Kod incelemesi yapılır.
8. Gerekli düzeltmeler yapılır.
9. Kod main branch'ine merge edilir.

Ekip çalışmasında dikkat edilmesi gerekenler:
- Herkes aynı branch üzerinde kontrolsüz çalışmamalıdır.
- Commit mesajları açıklayıcı olmalıdır.
- Düzenli olarak uzak depodaki değişiklikler alınmalıdır.
- Başkasının kodu incelenmeden doğrudan ana branch'e eklenmemelidir.
- Conflict durumunda ekip üyeleri iletişim kurmalıdır.
- Hassas bilgiler Git deposuna eklenmemelidir.

##.gitignore Nedir?
.gitignore, Git'in takip etmesini istemediğimiz dosya ve klasörleri belirlemek için kullanılan yapılandırma dosyasıdır.
Her proje dosyasının GitHub'a gönderilmesi gerekmez.

Örneğin:
- Geçici dosyalar
- Derleme çıktıları
- IDE ayarları
- Sanal ortam klasörleri
- Gizli anahtarlar ve yerel yapılandırmalar
Bunlar projenin türüne göre .gitignore içerisine eklenebilir.

##Git'te Sık Karşılaşılan Problemler
 Problem	                     Açıklama	                                                 Çözüm yaklaşımı
Merge conflict	        Aynı bölümlerde çakışan değişiklikler	                      Dosyayı inceleyip manuel çözmek
Push rejected	        Uzak depoda yerelde bulunmayan commit'ler var	              Önce fetch/pull ile değişiklikleri entegre etmek
Detached HEAD	        Bir branch yerine doğrudan commit üzerinde bulunmak	          Gerekirse yeni branch oluşturmak
Untracked files	        Git tarafından henüz takip edilmeyen dosyalar	              Gerekliyse git add kullanmak
Wrong commit message    Hatalı commit açıklaması	                                  Paylaşılmamış son commit'i amend etmek
Accidental changes	    Yanlış dosyada değişiklik yapmak	                          git restore ile dikkatlice geri almak


