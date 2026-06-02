#  ClubHub - Üniversite Kulüp Yönetim Sistemi (Spring Boot REST API)

Bu proje benim öğrenci kulüpleri için hazırladığım, üniversitedeki öğrenci kulüplerini ve bu kulüplerin başkanlarını-kullanıcılarını yöneten bir uygulamadır. 

##  Projedeki Klasör Yapısı 
Kodların birbirine girmemesi ve aradığımı rahat bulabilmek için projeyi şu paketlere böldüm:
- config: Spring Security ayarlarını yaptığım, rollerin yetkilerini ve şifrelerin nasıl gizleneceğini belirlediğim yer.
- controller: Postman'den gelen HTTP isteklerini (GET, POST) ilk karşılayan ve duruma göre yeşil `200 OK` veya `201 Created` gibi kodlar dönen yapımız.
- dto: Postman'den gelen verileri doğrudan veritabanı modeline basmamak için araya koyduğum süzgeç nesneleri. Sunucu taraflı doğrulamaları (`@NotBlank` vb.) burada yaptım.
- entity: Veritabanındaki `users` ve `clubs` tablolarımı temsil eden sınıflar. Proje kuralı gereği aralarında @OneToOne  ilişki kurdum (Her kulübün 1 lideri olur mantığıyla).
- exception: Projede bir hata çıktığında uygulamanın çökmesini engelleyen ve Postman'e düzgün hata mesajı fırlatan `@RestControllerAdvice` tabanlı merkezi nöbetçi sınıfım.
- repository: Veritabanı işlerini yürüten kısım. SQL yazmamak için Spring Data JPA'in `Derived Query`  mantığını kullandım.
- service: Projenin asıl beyni. Controller'dan gelen verileri işlediğim, kontrolleri yaptığım iş mantığı katmanı.

##  Güvenlik ve Rol Yetkileri (Spring Security)
Sistemde güvenlik için HTTP Basic Auth kullandım ve kullanıcıları iki role ayırdım:
1. **Admin Kullanıcısı:** Kullanıcı Adı: `yavuz` | Şifre: `123456` | Rolü: `ADMIN`
2. **Öğrenci Kullanıcısı:** Kullanıcı Adı: `ogrenci` | Şifre: `123456` | Rolü: `USER`

**Yetki Kuralları:**
- Yeni kullanıcı kaydı (`POST /api/users/register`) herkese açık, şifre sormuyor.
- Yeni bir kulüp açma yetkisini (`POST /api/clubs`) sadece **ADMIN** rolüne verdim. Yetkisiz biri denerse sistem `403 Forbidden` hatası veriyor.
- Kulüpleri listeleme ve arama işlerini (`GET /api/clubs/**`) ise **hem ADMIN hem USER** rollerine açık bıraktım.

##  Projeyi Bilgisayarda Çalıştırma ve Test Etme
1. Projeyi bilgisayarınıza indirip IntelliJ IDEA ile açtıktan sonra Maven bağımlılıklarının yüklenmesini bekleyin.
2. `ClubHubV1Application` sınıfından projeyi çalıştırın.
3. API testleri için Postman kullanabilirsiniz. İstek atarken `Authorization` sekmesinden `Basic Auth` seçip yukarıdaki kullanıcı bilgilerini girmeniz gerekir.
4. Veritabanını canlı görmek isterseniz, proje çalışırken tarayıcıdan `http://localhost:8080/h2-console` adresine gidip JDBC URL kısmına `jdbc:h2:mem:clubhubdb` yazarak `sa` kullanıcısıyla bağlanabilirsiniz.
