

1. 🎯 PROJE AMACI:
Bu projenin temel amacı, dört farklı kurumsal yerel ağı (LAN) bir Router omurgası (WAN) üzerinden birbirine bağlamak ve bu ağlar arasında güvenilir, tam yönlendirilmiş iletişim sağlamaktır. Proje, bir kurumsal ağ ortamında dinamik yönlendirme (RIPv2) ve tutarlı IP adresleme yeteneklerini sergilemektedir.

Tam Bağlantı: 
Kurulum, ağdaki her bir cihazın, coğrafi olarak ayrı Router'lar ve Switch'ler arkasında olmasına rağmen, diğer tüm cihazlarla iletişim kurabilmesini sağlar.

Dinamik Yönlendirme:
Routerlar, ağ topolojisindeki değişikliklere otomatik olarak adapte olabilen RIPv2 protokolü ile yapılandırılmıştır.

Tutarlı Adresleme:
Tüm LAN ve WAN bağlantılarında basit ve yönetilebilir C Sınıfı IP adresleme sistemi benimsenmiştir.


2. 🗺️ AĞ TOPOLOJİSİ VE TEMEL BİLEŞENLER:
Proje, dört Router'ın kapalı bir halka (ring) topolojisi oluşturduğu bir Geniş Alan Ağı (WAN) yapısını simüle etmektedir.

Router Omurgası(WAN) --> 2811 Router Serisi & Serial Bağlantılar --> LAN lar arası trafiği yönlendirme.

LAN Ağları --> 2960 Switch'ler --> Her üniversite içindeki PC'ler arası yerel iletişimi yönetme.

Yönlendirme Protokolü --> RIPv2(Routing Information Protocol v2) --> Routerlararası yol bilgisini otomatik paylaşma.


3. 🌐 UYGULANAN IP ADRESLEME PLANI:
Projenin tutarlı çalışması için tüm LAN ve WAN bağlantılarında 255.255.255.0 (/24) Alt Ağ Maskesi kullanılmıştır.

ÜNİVERSİTE              LAN NET ID                 ROUTER LAN IP (GATEWAY)           PC IP ARALIĞI     

OSTİM_UNI               192.168.1.0                     192.168.1.1                 192.168.1.2 - 192.168.1.5

ANKARA_UNI              192.168.2.0                     192.168.2.1                 192.168.2.2 - 192.168.2.5

HACETTEPE_UNI           192.168.3.0                     192.168.3.1                 192.168.3.2 - 192.168.3.5

GAZI_UNI                192.168.4.0                     192.168.4.1                 192.168.4.2 - 192.168.4.5


4. 💻 ROUTER YAPILANDIRMA VE DOĞRULAMA

ÖRNEK YÖNLENDİRME KOMUTLARI (RIPv2)
Her Router, doğrudan bağlı olduğu tüm LAN ve WAN ağlarını RIPv2 protokolüne ilan etmiştir.

// OSTİM Router (Örnek)
configure terminal
router rip
version 2
network 192.168.1.0  // Kendi LAN Ağı
network 192.168.10.0 // Bağlı WAN Ağı 1
network 192.168.40.0 // Bağlı WAN Ağı 2
end
write memory


Tüm yapılandırmaların başarıyla tamamlandığı, OSTİM PC'den 192.168.1.2 GAZİ PC'ye 192.168.4.2 atılan ping testi ile doğrulanmıştır.

Sonuç: Reply from 192.168.4.2 (Başarılı). 

Bu, dört farklı ağ üzerinden eksiksiz yönlendirme yapıldığını kanıtlar.