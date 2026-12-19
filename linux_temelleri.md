#LİNUX TEMELLERİ
##Linux Nedir?
Linux, açık kaynak kodlu, özgürce kullanılabilen ve Unix benzeri bir işletim sistemi çekirdeğidir. 
İlk olarak Linus Torvalds tarafından 1991 yılında geliştirilmiştir.
Teknik olarak Linux, işletim sisteminin çekirdeğidir (Kernel). 
Linux çekirdeği; bilgisayarın donanımı ile yazılımlar arasında iletişim kurulmasını sağlar. Linux çekirdeği üzerine geliştirilen araçlar ve yazılımlarla Ubuntu, Debian, Fedora ve Arch Linux gibi işletim sistemi dağıtımları oluşturulur.


##Linux'un temel özellikleri
Açık kaynak kodludur: Kaynak kodu incelenebilir, değiştirilebilir ve geliştirilebilir.
Çok kullanıcılıdır: Birden fazla kullanıcı aynı sistemde farklı hesaplarla çalışabilir.
Çoklu görev desteği vardır: Aynı anda birden fazla program çalıştırabilir.
Güvenlik ve izin sistemi bulunur: Kullanıcıların dosyalara ve sistem kaynaklarına erişimleri sınırlandırılabilir.
Ağ desteği güçlüdür: Sunucular ve ağ sistemlerinde yaygın olarak kullanılır.
Özelleştirilebilir: İhtiyaca göre farklı masaüstü ortamları ve yazılım paketleri kullanılabilir.


##Linux nerelerde kullanılır?
Web sunucularında
Bulut bilişim sistemlerinde
Yazılım geliştirme ortamlarında
Siber güvenlik çalışmalarında
Yapay zekâ ve makine öğrenmesi altyapılarında
Süper bilgisayarlarda
Gömülü sistemlerde ve IoT cihazlarında
Android işletim sisteminin çekirdeğinde

##Linux Dağıtımları (Distributions)

Linux dağıtımı, Linux çekirdeğini ve çeşitli sistem araçlarını bir araya getirerek kullanılabilir bir işletim sistemi oluşturan yazılım bütünüdür.
Yazılımcıların karşılaşabileceği başlıca Linux dağıtımları şunlardır:
DAĞITIM                     ÖZELLİKLERİ

Ubuntu                  Kullanımı kolaydır. Yazılım geliştirme ve sunucu işlemlerinde yaygındır.

Debian                  Kararlılığıyla bilinir. Birçok sunucuda kullanılır.

Fedora                  Güncel teknolojileri ve yazılım paketlerini sunar.

Arch Linux              Özelleştirilebilir, daha fazla teknik bilgi gerektirir.

Linux Mint              Linux'a yeni başlayanlar için kullanımı kolay bir seçenektir.

Kali Linux              Siber güvenlik ve penetrasyon testi çalışmalarında kullanılır.


##Terminal Nedir?

Terminal, işletim sistemine metin tabanlı komutlar göndererek işlem yapmamızı sağlayan arayüzdür.
Grafiksel arayüzde fare kullanarak yaptığımız birçok işlemi terminal üzerinden komutlarla gerçekleştirebiliriz.

Örneğin:
Dosya oluşturmak
Klasör silmek
Program yüklemek
Dosya aramak
Dosya izinlerini değiştirmek
Çalışan işlemleri görüntülemek
Sunucuları yönetmek

Linux terminalinde komutlar genellikle şu yapıya sahiptir:

komut [seçenekler] [hedef]

Örnek:
ls -l /home

Burada:
ls: Komutun kendisidir.
-l: Ayrıntılı listeleme seçeneğidir.
/home: İşlem yapılacak dizindir.

##Temel Linux Terminal Komutları

##ls – Dosya ve Klasörleri Listeleme
ls komutu, bulunulan dizindeki dosya ve klasörleri listeler.
Kullanım örnekleri:

ls : Dosya ve klasörleri listeler.
ls -l : Dosyaları ayrıntılı bilgilerle gösterir.
ls -a : Gizli dosyaları da gösterir.
ls -lh : Dosya boyutlarını okunabilir biçimde gösterir.
ls -la : Gizli dosyalar dahil ayrıntılı listeleme yapar.

Yazılımcılar bu komutu proje dosyalarını, klasörleri ve yapılarını incelemek için kullanır.

##cd – Dizin Değiştirme
cd (Change Directory), terminalde başka bir klasöre geçmek için kullanılır.
Örnekler:

cd Belgeler : Belgeler klasörüne geçer.
cd .. : Bir üst klasöre çıkar.
cd /home/kullanici : Belirtilen dizine gider.
cd ~ : Kullanıcının ana dizinine gider.
cd / : Kök dizine gider.
cd - : Bir önceki dizine geri döner.

Yazılım projelerinde farklı klasörler arasında geçiş yapmak için sık kullanılır.

##pwd – Mevcut Dizin Konumunu Öğrenme
pwd (Print Working Directory), terminalde hangi klasörde bulunduğumuzu gösterir.
Örnek:
pwd

Çıktı:
/home/kullanici/projeler
Bu komut özellikle büyük projelerde yanlış klasörde işlem yapmayı önlemeye yardımcı olur.

##mkdir – Yeni Klasör Oluşturma
mkdir (Make Directory), yeni klasör oluşturmak için kullanılır.
Örnekler:

mkdir proje : Proje isimli klasör oluşturur.
mkdir python git linux : Üç ayrı klasör oluşturur.
mkdir -p proje/src/dosyalar : Gerekli üst klasörlerle birlikte iç içe klasörler oluşturur.

Yazılım projelerinde düzenli bir dosya yapısı oluşturmak için kullanılır.

##touch – Dosya Oluşturma
touch, yeni ve boş bir dosya oluşturmak için kullanılabilir. Var olan dosyanın zaman bilgisini de güncelleyebilir.

Örnek:
touch main.py
Bu komut mevcut dizinde main.py isimli bir dosya oluşturur.

## cp – Dosya ve Klasör Kopyalama
cp (Copy), dosya veya klasörleri kopyalamak için kullanılır.

Örnekler:
cp main.py yedek.py : Dosyayı kopyalar.
cp main.py proje/ : Dosyayı proje klasörüne kopyalar.
cp -r proje yedek_proje : Klasörü içeriğiyle birlikte kopyalar.

## mv-Dosya Taşıma ve Yeniden Adlandırma
mv (Move), dosya veya klasörleri taşımak ve yeniden adlandırmak için kullanılır.

Örnekler:
mv main.py proje/ : Dosyayı proje klasörüne taşır.
mv eski.py yeni.py : Dosyanın adını değiştirir.

## rm – Dosya ve Klasör Silme
rm (Remove), dosya veya klasörleri silmek için kullanılır.

Örnekler:
rm dosya.txt : Dosyayı siler.
rm -r proje : Klasörü ve içeriğini siler.
rmdir bos_klasor : Boş klasörü siler.

Önemli: Linux terminalinde silinen dosyalar her zaman çöp kutusuna gitmez. Özellikle rm -rf komutu çok dikkatli kullanılmalıdır. Yanlış dizinde çalıştırılması önemli dosyaların kaybolmasına neden olabilir.

## cat – Dosya İçeriğini Görüntüleme
cat, metin dosyalarının içeriğini terminalde görüntüler.

Örnek:
cat main.py
Dosyanın içeriğini ekrana yazdırır.

## grep – Metin İçinde Arama Yapma
grep, dosyaların içinde belirli kelimeleri veya metinleri aramak için kullanılır.

Örnekler:
grep "Python" dosya.txt : Dosyada Python kelimesini arar.
grep -i "python" dosya.txt : Büyük-küçük harf ayrımı yapmadan arar.
grep -n "def" main.py : Eşleşen satırların numarasını gösterir.
grep -r "TODO" proje/ : Klasör ve alt klasörlerde arama yapar.

Yazılımcılar büyük projelerde fonksiyonları, değişkenleri, hata mesajlarını ve belirli kod parçalarını bulmak için grep kullanabilir.

## find – Dosya Arama
find, dosya ve klasörleri isim, tür ve diğer özelliklerine göre arar.

Örnekler:
find . -name "main.py" : Bulunulan dizinde main.py dosyasını arar.
find . -type f : Dosyaları listeler.
find . -type d : Klasörleri listeler.

## chmod – Dosya İzinlerini Değiştirme
chmod (Change Mode), dosya ve klasörlerin erişim izinlerini değiştirmek için kullanılır.

Örnek:
chmod +x script.sh
Dosyaya çalıştırma izni ekler.

chmod 755 script.sh
Dosya sahibine okuma, yazma ve çalıştırma; diğer kullanıcılara okuma ve çalıştırma izni verir.

Bu konu ilerleyen bölümlerde ayrıntılı olarak açıklanacaktır.

## top – Çalışan İşlemleri Görüntüleme
top, bilgisayarda çalışan işlemleri gerçek zamanlı olarak gösterir.

Gösterdiği bilgiler:
CPU kullanımı
RAM kullanımı
Çalışan işlemler
İşlem kimlikleri (PID)
İşlemlerin kaynak tüketimleri

Komut:
top
Çıkmak için q tuşuna basılır.
Yazılımcılar bu komutu uygulamaların bilgisayar kaynaklarını ne kadar kullandığını incelemek ve performans sorunlarını araştırmak için kullanabilir.

##Paket Yönetimi (Package Management)
Paket yönetimi, Linux işletim sistemine program yüklemek, güncellemek, kaldırmak ve yazılım bağımlılıklarını yönetmek için kullanılan sistemdir.
Linux'ta programlar genellikle paketler aracılığıyla kurulur.
Bir yazılımın çalışması için başka kütüphanelere veya programlara ihtiyaç duyulabilir. Bunlara bağımlılık (dependency) denir. Paket yöneticileri bu bağımlılıkların kurulmasına da yardımcı olur.

##APT – Debian ve Ubuntu Paket Yöneticisi
APT (Advanced Package Tool), Debian tabanlı Linux dağıtımlarında kullanılır.
Özellikle Ubuntu kullanıcılarının sık karşılaşacağı paket yöneticisidir.

Temel komutlar:
sudo apt update
Paket listelerini günceller. Kurulu programları doğrudan güncellemez.
sudo apt upgrade
Kurulu paketlerin yeni sürümlerini yükler.
sudo apt install git
Git programını yükler.
sudo apt remove git
Git programını kaldırır.
sudo apt purge git
Git programını ve ilgili sistem yapılandırma dosyalarını kaldırır.
sudo apt autoremove

Artık ihtiyaç duyulmayan bağımlılık paketlerini kaldırır.


## Pacman – Arch Linux Paket Yöneticisi
Pacman, Arch Linux ve Arch tabanlı dağıtımlarda kullanılır.

Temel komutlar:
sudo pacman -Syu : Paket veritabanını ve sistemi günceller.
sudo pacman -S git : Git programını yükler.
sudo pacman -R git : Programı kaldırır.
sudo pacman -Ss python : Python ile ilgili paketleri arar.
pacman -Qi git : Kurulu paket hakkında bilgi verir.

##DNF – Fedora Paket Yöneticisi
DNF, Fedora ve bazı RPM tabanlı Linux dağıtımlarında kullanılan paket yöneticisidir.

Temel komutlar:
sudo dnf check-update : Güncelleme kontrolü yapar.
sudo dnf upgrade : Paketleri günceller.
sudo dnf install git : Git programını yükler.
sudo dnf remove git : Programı kaldırır.
dnf search python : Paket araması yapar.
dnf info git : Paket hakkında bilgi verir.

##Linux Dosya ve Dizin Yapısı
Linux'ta dosyalar ve klasörler belirli bir hiyerarşik yapıya sahiptir.
Windows'taki C: veya D: sürücü harflerinden farklı olarak Linux'ta bütün dosya sistemi kök dizin olan / üzerinden başlar.

Önemli dizinler:
 
  DİZİN                      GÖREVİ

 /                  Dosya sisteminin kök dizinidir.

/home               Normal kullanıcıların kişisel dosyalarını içerir.

/root               Yönetici kullanıcının ana dizinidir.

/etc                Sistem ve uygulama yapılandırma dosyalarını içerir.

/bin                Temel kullanıcı komutlarını içerir.

/usr                Kullanıcı alanındaki programları ve kaynakları içerir.

/var                Loglar, önbellekler ve değişken sistem verilerini içerir.

/tmp                Geçici dosyalar için kullanılır.

/dev                Aygıt dosyalarını içerir.

/proc               Çalışan sistem ve işlemler hakkında sanal bilgiler sunar.

/boot               Sistemin açılması için gerekli dosyaları içerir.

/opt                İsteğe bağlı ek yazılımlar için kullanılabilir.

##Linux Dosya İzinleri (File Permissions)
Linux'un en önemli özelliklerinden biri dosya ve klasörler üzerinde ayrıntılı erişim izinleri sunmasıdır.
Bu sistem sayesinde hangi kullanıcının hangi dosyayı okuyabileceği, değiştirebileceği veya çalıştırabileceği belirlenir.

##Temel İzin Türleri
Linux'ta üç temel izin vardır:

 İzin      Sembol              Sayısal Değer              Açıklama

 Read        r                     4                Dosyayı okuma izni

 Write       w                     2                Dosyayı değiştirme izni

Execute      x                     1                Dosyayı çalıştırma izni

##Kullanıcı Grupları
İzinler üç farklı kullanıcı kategorisine uygulanır:

User (u): Dosyanın sahibidir.
Group (g): Dosyanın ait olduğu gruptur.
Others (o): Diğer bütün kullanıcılardır.

Örneğin:
-rwxr-xr--
Bu ifade dosyanın izinlerini gösterir.
Sahibi: Okuma, yazma ve çalıştırma.
Grup: Okuma ve çalıştırma.
Diğerleri: Yalnızca okuma.

## Sayısal İzin Sistemi
Linux'ta izinler sayısal olarak da ifade edilir.

7 = 4 + 2 + 1 = Okuma + Yazma + Çalıştırma
6 = 4 + 2 = Okuma + Yazma
5 = 4 + 1 = Okuma + Çalıştırma
4 = Yalnızca Okuma
0 = Hiçbir izin yok
Örnek:

chmod 755 dosya.sh
Burada:
İlk 7: Dosya sahibi bütün izinlere sahiptir.
İkinci 5: Grup okuma ve çalıştırma iznine sahiptir.
Üçüncü 5: Diğer kullanıcılar okuma ve çalıştırma iznine sahiptir.
chmod 644 dosya.txt

Dosya sahibi okuyup değiştirebilir. Grup ve diğer kullanıcılar yalnızca okuyabilir.

## Chmod Komutu
chmod, dosya izinlerini değiştirmek için kullanılır.

Örnekler:
chmod +x script.sh
Çalıştırma izni ekler.
chmod u+w dosya.txt
Dosya sahibine yazma izni verir.
chmod g-r dosya.txt
Grubun okuma iznini kaldırır.
chmod 700 gizli.txt

Yalnızca dosya sahibine okuma, yazma ve çalıştırma izni verir.


## Chown Komutu
chown, dosya veya klasörün sahibini değiştirmek için kullanılır.

Örnek:
sudo chown kullanici dosya.txt
Dosyanın sahibini belirtilen kullanıcı yapar.
sudo chown kullanici:grup dosya.txt
Dosyanın hem sahibini hem de grubunu değiştirir.




## Dosya İzinleri Neden Önemlidir?
Dosya izinleri özellikle sunucu yönetimi ve yazılım güvenliği açısından önemlidir.

Örneğin:
Bir kullanıcıya yalnızca ihtiyaç duyduğu dosyalara erişim izni verilmelidir.
Gizli yapılandırma dosyaları herkes tarafından okunabilir olmamalıdır.
Uygulamaların çalışması için gereken izinler doğru ayarlanmalıdır.
Gereksiz yönetici yetkisi verilmemelidir.
Güvenlik açısından önemli: Her dosyaya 777 izni vermek doğru değildir. Çünkü bu izin, herkesin dosyayı okuyabilmesine, değiştirebilmesine ve çalıştırabilmesine olanak tanır.

##inux Servis Yönetimi (systemctl)
Servisler, işletim sisteminde arka planda çalışan ve belirli görevleri yerine getiren programlardır.

Örneğin:
Web sunucusu
Veritabanı sunucusu
SSH bağlantı hizmeti
Zaman senkronizasyonu
Ağ hizmetleri

Linux'ta systemd kullanılan sistemlerde servisleri yönetmek için systemctl komutu kullanılır.


##systemctl Komutları

systemctl status servis_adi
Bir servisin durumunu gösterir.

sudo systemctl start servis_adi
Servisi başlatır.

sudo systemctl stop servis_adi
Servisi durdurur.

sudo systemctl restart servis_adi
Servisi yeniden başlatır.

sudo systemctl reload servis_adi
Servinin desteklemesi durumunda yapılandırmayı yeniden yükler.

sudo systemctl enable servis_adi
Servinin sistem açıldığında otomatik başlamasını sağlar.

sudo systemctl disable servis_adi
Otomatik başlatılmasını devre dışı bırakır.

systemctl list-units --type=service
Yüklü ve bilinen servis birimlerini listeler.


## Linux'ta Süreç Yönetimi (Process Management)
Bir program çalıştırıldığında işletim sistemi bu programa bir süreç (process) oluşturur.
Her sürecin kendine ait bir işlem kimliği bulunur. Buna PID (Process ID) denir.

Önemli komutlar:
ps : Çalışan süreçleri gösterir.
ps aux : Sistemdeki süreçler hakkında ayrıntılı bilgi verir.
top : Süreçleri gerçek zamanlı izler.
kill PID : Belirtilen sürece sonlandırma sinyali gönderir.
kill -9 PID : Süreci zorla sonlandırır.
jobs : Mevcut terminal oturumundaki arka plan işlerini listeler.
bg : Bir işi arka planda çalıştırır.
fg : Bir işi ön plana getirir.

## Linux'ta Kullanıcı ve Yönetici Yetkileri
Linux çok kullanıcılı bir işletim sistemi olduğu için her kullanıcının farklı yetkileri bulunabilir.
 
 TEMEL KAVRAMLAR
 Root: Linux sistemindeki en yüksek yetkiye sahip yönetici hesabıdır.
sudo: Normal bir kullanıcının belirli komutları geçici olarak yönetici yetkisiyle çalıştırmasını sağlar.


##Linux'ta Ağ ve İnternet Komutları

KOMUT                                   GÖREVİ
ip addr                        Ağ arayüzlerinin IP bilgilerini gösterir.
 
ip route                       Ağ yönlendirme tablosunu gösterir.

ping google.com                Bir hedefe ağ üzerinden erişimi test eder.

curl https://example.com       Bir URL'ye HTTP isteği gönderir.

wget URL                       İnternetten dosya indirir.

ss -tuln                       Dinleyen TCP/UDP soketlerini gösterir.

hostname                       Bilgisayarın ana bilgisayar adını gösterir.

traceroute google.com          Ağ üzerinden hedefe giden yolu incelemeye yardımcı olur.


##Linux'ta Log Dosyaları ve Hata İnceleme
Log dosyaları, sistemde veya uygulamalarda gerçekleşen olayların kaydedildiği dosyalardır.
Yazılımcılar hata ayıklama (debugging), performans inceleme ve sistem takibi için loglardan yararlanır.

ÖNEMLİ KOMUTLAR:

journalctl
systemd tarafından yönetilen servislerin günlük kayıtlarını görüntüler.

journalctl -u servis_adi
Belirli bir servisin loglarını gösterir.

journalctl -f
Yeni log kayıtlarını canlı olarak takip eder.

tail -f uygulama.log
Bir log dosyasına yeni eklenen satırları anlık olarak gösterir.

Loglar sayesinde:
Uygulamanın neden çöktüğü araştırılabilir.
Bağlantı hataları incelenebilir.
Servislerin çalışma durumu kontrol edilebilir.
Sistem hatalarının kaynağı bulunabilir.

##Shell ve Bash
Shell, kullanıcı ile işletim sistemi arasında komutların çalıştırılmasını sağlayan arayüzdür. Bash ise yaygın kullanılan bir shell türüdür.
Komutları bir dosyada birleştirerek otomatik işlemler yapılmasını sağlayan Bash scriptleri geliştirilebilir.

 Örnek:
 #!/bin/bash
echo "Merhaba Linux"
Bu basit script ekrana Merhaba Linux yazdırır.


## Ortam Değişkenleri (Environment Variables)
Programların çalışırken ihtiyaç duyduğu yapılandırma bilgilerini tutar.

Örnek:
echo $HOME
Kullanıcının ana dizinini gösterir.
export APP_ENV=development
Mevcut shell oturumu için bir ortam değişkeni tanımlar.


##SSH (Secure Shell)
SSH, uzak bilgisayarlara güvenli şekilde bağlanmak için kullanılan protokoldür.

Örnek:
ssh kullanici@sunucu_ip
Uzak sunucuya bağlantı kurmayı dener.
Yazılımcılar sunuculara uzaktan erişmek ve uygulamaları yönetmek için SSH kullanır.

 ##Disk ve Dosya Sistemi Yönetimi
Disk kullanımını ve dosya sistemlerini incelemek önemlidir.

df -h: Disk kullanımını gösterir.
du -sh klasor: Klasörün kapladığı alanı gösterir.
lsblk: Disk ve blok aygıtlarını listeler.
mount: Dosya sistemlerini bağlamak için kullanılır.


##Cron ve Zamanlanmış Görevler
Cron, belirli zamanlarda otomatik komut veya script çalıştırılmasını sağlar.
Örneğin her gece bir veritabanı yedekleme scriptinin çalıştırılması cron ile planlanabilir.


##Sembolik Bağlantılar (Symbolic Links)
Bir dosya veya klasöre başka bir konumdan bağlantı oluşturulmasını sağlar.

Örnek:
ln -s /home/kullanici/proje proje_baglanti
Bu komut sembolik bağlantı oluşturur.


## Dosya Sıkıştırma ve Arşivleme
tar -czf arsiv.tar.gz klasor/: Klasörü sıkıştırarak arşivler.
tar -xzf arsiv.tar.gz: Arşivi çıkarır.
unzip dosya.zip: ZIP dosyasını çıkarır.