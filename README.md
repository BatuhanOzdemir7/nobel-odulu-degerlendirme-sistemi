
# Nobel Ödülü Değerlendirme Sistemi

**Veri Tabanı Yönetim Sistemleri Dersi Projesi**

Bu proje, bir Nobel Ödülü adaylığının kuruluş tarafından önerilmesinden uzmanların oylarıyla komite kararının kesinleşmesine kadar olan süreci modelleyen bir uygulamadır. PostgreSQL şeması, rol bazlı portallar ve canlı ER diyagramı aynı akış üzerinde ilişkisel modelleme, veri bütünlüğü ve işlem yönetimini gösterir.

Veritabanı PostgreSQL 16 üzerinde geliştirilmiştir. Uygulama katmanı Spring Boot 3.5 ve Angular 21 kullanılarak geliştirilmiş olup şema ve başlangıç kayıtları Flyway ile yönetilmektedir.

## Yalnızca Veritabanını Açma

Docker çalışırken proje kökünde bir PostgreSQL servisi başlatın ve veritabanı SQL dosyasını yükleyin. `nobel-vtys-db` projesi ilk kullanımında yeni bir veritabanı birimi oluşturur ve SQL dosyası boş şemaya bir kez yüklenir.

```bash
docker compose -p nobel-vtys-db up -d --wait postgres
docker compose -p nobel-vtys-db cp docs/teslim/nobel-postgresql.sql postgres:/tmp/nobel-postgresql.sql
docker compose -p nobel-vtys-db exec -T postgres psql -U nobel_username -d nobel_db -v ON_ERROR_STOP=1 -1 -f /tmp/nobel-postgresql.sql
docker compose -p nobel-vtys-db port postgres 5432
```

| PostgreSQL Bağlantısı | Değer |
| --- | --- |
| Host | `127.0.0.1` |
| Port | Son komutun çıktısındaki port numarası |
| Veritabanı | `nobel_db` |
| Kullanıcı adı | `nobel_username` |
| Yerel demo şifresi | `nobel_password` |
| Şema | `public` |

IntelliJ IDEA'da **Database → + → Data Source → PostgreSQL** yolunu açın ve yukarıdaki bağlantı bilgilerini girin. Gerekirse JDBC sürücüsünü indirin, ardından **Test Connection** ile bağlantıyı doğrulayın. `public` şemasında tablolara çift tıklayabilir veya **Diagrams → Show Diagram** seçeneğiyle tablo ilişkilerini görüntüleyebilirsiniz.

Grafik istemci kurmadan SQL konsolunu açmak için aşağıdaki komutu kullanabilirsiniz:

```bash
docker compose -p nobel-vtys-db exec postgres psql -U nobel_username -d nobel_db

```

Docker dışında mevcut bir PostgreSQL kurulumunda ise aynı dosyayı boş bir veritabanına şu komutla yükleyebilirsiniz:

```bash
psql -U nobel_username -d nobel_db -v ON_ERROR_STOP=1 -1 -f docs/teslim/nobel-postgresql.sql

```

## Tüm Uygulamayı Açma

Docker Desktop veya Docker Engine ve Docker Compose açıkken proje kök klasöründe aşağıdaki komutları çalıştırın:

```bash
docker compose -p nobel-vtys-sunum up -d --build --wait
docker compose -p nobel-vtys-sunum ps

```

| Sayfa | Adres |
| --- | --- |
| Giriş ve demo hesapları | [localhost:4200/login](http://localhost:4200/login) |
| Canlı ER diyagramı ve karakter sahnesi | [localhost:4200/live-stage](http://localhost:4200/live-stage) |
| Dinamik senaryolar | [localhost:4200/dinamik-senaryolar](http://localhost:4200/dinamik-senaryolar) |

İlk kurulumda gerekli imajlar indirilir ve uygulama derlenir. Java, Maven ve Node.js konteynerler içerisinde yer alır. Flyway, uygulamanın veritabanına şemayı, örnek kayıtları ve portalların ihtiyaç duyduğu tabloları otomatik olarak yükler. Giriş sayfasındaki demo profillerinden birini seçerek ilgili rol portalını doğrudan açabilirsiniz (demo girişi için arayüzü `localhost` üzerinden açın).

Uygulamanın veritabanına IntelliJ IDEA üzerinden bağlanmak için portu `docker compose -p nobel-vtys-sunum port postgres 5432` komutuyla öğrenip yukarıdaki bağlantı bilgilerini kullanabilirsiniz. Servisleri `docker compose -p nobel-vtys-sunum stop` komutuyla durdurabilirsiniz; veriler yeniden başlatmalarda korunur.

## Neler Yapılabilir?

| Rol | İşlemler |
| --- | --- |
| **Yönetici** | Kategorileri, ödülleri, adayları, kuruluşları, uzmanları ve komiteleri yönetir. Aday portalının gizlilik ayarını belirler. |
| **Kuruluş** | Kayıtlı bir kişiyi seçerek veya yeni bir aday oluşturarak ödül için aday gösterir. Kendi adaylıklarını takip eder. |
| **Uzman** | Üyesi olduğu komitede, komitenin kategorisindeki adaylar için ölçüt seçip oy verir. Komitedeki oyları ve kararı görür. |
| **Aday** | Kendi adaylıklarını, değerlendirme aşamalarını ve gizlilik ayarının izin verdiği sonuçları görür. |

* **Canlı Sahne:** Uygulama üzerindeki veritabanı işlemlerini Server-Sent Events (SSE) üzerinden gerçek zamanlı izler. İlgili ER düğümleri vurgulanır, işlem özeti gösterilir ve karakter animasyonu oynatılır.
* **Dinamik Senaryolar:** Fizik, tıp ve kimya kategorileri için örnek adaylık süreçlerini canlandırır. Örneğin CERN bir adayı gösterir, üç uzman sırayla oy verir ve komite sonucu açıklanır. Her çalıştırmada oylar yeniden üretilir; bu senaryolar veritabanına kalıcı kayıt yazmadan tarayıcı üzerinde çalışır.

## ER Modeli, Tablolar ve Örnek Kayıtlar

| Tablo | Görevi ve İlk Kurulumdaki Örnek Kayıtlar | Satır |
| --- | --- | --- |
| `kategori` | Fizik, Kimya, Tıp, Edebiyat, Barış ve Ekonomi Bilimleri | 6 |
| `odul` | Kategoriye bağlı ödüller (ör. Nobel Fizik Ödülü) | 9 |
| `kurulus` | Aday gösteren kurumlar (CERN, Kuzey Sağlık Enstitüsü ve Uluslararası Kimya Akademisi dâhil) | 6 |
| `aday` | Adayın adı, doğum tarihi, uyruğu ve çalışma alanı (Selin Arslan, Ece Aydın ve Arda Yalçın dâhil) | 7 |
| `degerlendirme_komitesi` | Fizik, Tıp, Barış ve Kimya kategorilerinin komiteleri | 4 |
| `uzman` | Uzman profilleri (Prof. Leyla Aksoy, Prof. Jonas Berg ve Prof. Nil Aksoy dâhil) | 12 |
| `komite_uyesi` | Komite ve uzman arasındaki üyelik ilişkisi (örnek kurulumda her komitenin üç üyesi bulunur) | 12 |
| `aday_gosterme` | Kuruluş, aday ve ödülü adaylık tarihi ve saatiyle ilişkilendirir | 6 |
| `uzman_oyu` | Komite üyesinin adaya verdiği oy, ölçüt ve oy zamanı | 9 |
| `degerlendirme` | Üç ön değerlendirme ve üç kesinleşmiş komite kararı | 6 |

Temel veritabanı şeması bu 10 ana tablodan oluşur. Tam uygulama ayrıca kimlik doğrulama, sistem yapılandırması ve şema sürüm takibi için `kullanici`, `sistem_ayari` ve `flyway_schema_history` tablolarını kullanır.

| Kategori | Kuruluş | Aday | Örnek Karar |
| --- | --- | --- | --- |
| Fizik | CERN | Selin Arslan | `KABUL` · 2 kabul, 1 ret |
| Tıp | Kuzey Sağlık Enstitüsü | Ece Aydın | `RED` · 1 kabul, 2 ret |
| Kimya | Uluslararası Kimya Akademisi | Arda Yalçın | `KABUL` · 3 kabul |

Bu kayıtlar başlangıç verisi olarak hazırdır. **Dinamik Senaryolar** sekmesi aynı örnekleri tarayıcıda oynatır ve her oynatmada yeni oylar üretir. Uygulama portallarından yapılan işlemler doğrudan PostgreSQL'e kaydedilir ve ödül kararları `degerlendirme.sonuc` alanında tutulur.

* `aday_gosterme` tablosu kuruluş, aday ve ödülü tek bir adaylık kaydında birleştirir; `komite_uyesi` tablosu ise komitelerle uzmanlar arasındaki çoka-çok ilişkiyi kurar.
* PostgreSQL'in ertelenebilir kısıt tetikleyicileri (*deferrable constraint triggers*), işlem tamamlanırken her komitede **en az üç uzman** bulunmasını denetler.
* `uzman_oyu` tablosundaki yabancı anahtar kısıtı, oy veren uzmanın ilgili komitenin üyesi olmasını zorunlu kılar. Benzersizlik kısıtı ise aynı uzmanın aynı komitede aynı adaya ikinci kez oy vermesini engeller.
* Komitenin tüm üyeleri oy verdiğinde karar otomatik olarak kesinleşir; ayrıca en az üç oy varsa karar elle de kesinleştirilebilir. `degerlendirme` tablosundaki `kesinlesmis` alanı ön değerlendirmeleri nihai kararlardan ayırır.
* Flyway `V1`–`V7` geçişleriyle şema ve başlangıç verileri yönetilir (`V7` örnek sunum kayıtlarını ekler). Hibernate, başlangıçta Java varlıklarının veritabanı şemasıyla uyumunu doğrular.

## Canlı Demo Akışı

1. **Canlı Sahne** (`/live-stage`) sayfasını bir tarayıcı sekmesinde açık bırakın.
2. Başka bir sekmede **CERN** demo profiliyle giriş yapıp Nobel Fizik Ödülü için yeni bir aday gösterin. Canlı sahnede adaylık olayını ve ER diyagramı vurgusunu izleyin.
3. **Prof. Leyla Aksoy**, **Prof. Murat Erdem** ve **Dr. Elif Arslan** profilleriyle sırayla giriş yapıp aynı adaya bir ölçüt seçerek oy verin. Her oy ER diyagramını tetikler ve üçüncü oyla birlikte nihai karar otomatik olarak oluşur.
4. İlgili adayın profiliyle giriş yapıp adaylık durumunu ve değerlendirme sonucunu kontrol edin. Akışı hazır verilerle incelemek için **Dinamik Senaryolar** sekmesinden bir senaryo seçebilirsiniz.

## Yerel Geliştirme

`4200` portu kullanımdaysa `NOBEL_APP_PORT` ortam değişkenini boş bir porta ayarlayabilirsiniz. Örneğin PowerShell'de aşağıdaki komutlarla uygulamayı [localhost:14200](http://localhost:14200) üzerinden başlatabilirsiniz:

```powershell
$env:NOBEL_APP_PORT = '14200'
docker compose -p nobel-vtys-sunum up -d --build --wait

```

Hazır imajlar GitHub Container Registry üzerinde yayımlandığında `docker compose -p nobel-vtys-sunum up -d --wait` komutuyla yerel derleme yapmadan başlatabilirsiniz. Başlangıç kayıtlarını takip etmek için `docker compose -p nobel-vtys-sunum logs -f backend` komutunu kullanabilirsiniz.

Önceden `nobel_user` kullanıcısıyla oluşturulmuş bir Docker veritabanını aynı proje adıyla kullanmak için `NOBEL_DB_USERNAME=nobel_user` ayarını verebilirsiniz. Sunum projesi yeni bir birimde varsayılan `nobel_username` hesabıyla kurulur.

### Java ve Angular’ı Yerelde Geliştirme

Bu yöntem Java 21, Maven 3.9.x, Node.js 24 ve npm gerektirir. Proje kökünde `docker compose up -d postgres` komutunu çalıştırın ve `docker compose port postgres 5432` çıktısındaki portu kullanarak API terminalinde `DB_URL` değişkenini tanımlayın (örneğin port `55443` ise PowerShell'de `$env:DB_URL = 'jdbc:postgresql://127.0.0.1:55443/nobel_db'`).

```bash
cd backend
mvn spring-boot:run "-Dspring-boot.run.arguments=--server.address=127.0.0.1 --nobel.security.local-demo-login=true"

```

Proje kökünden ayrı bir terminal açarak önyüzü başlatın:

```bash
cd frontend
npm ci
npm start

```

Bu kurulumda arayüz `http://localhost:4200`, API ise `http://localhost:8080` adresinde çalışır.

## Testler

| Klasör | Komut | Kapsam |
| --- | --- | --- |
| `backend/` | `mvn verify` | Birim ve entegrasyon testleri (Testcontainers geçici bir PostgreSQL örneği başlatır; Docker açık olmalıdır) |
| `frontend/` | `npm test` | Angular ve Vitest testleri |
| `frontend/` | `npm run build` | Üretim derlemesi (`frontend/dist/` altında oluşturulur) |

## Depo Yapısı

| Konum | İçerik |
| --- | --- |
| [`backend/`](https://www.google.com/search?q=backend) | REST API, güvenlik, iş kuralları, Flyway geçişleri ve PostgreSQL testleri |
| [`frontend/`](https://www.google.com/search?q=frontend) | Rol portalları, SVG ER diyagramı, canlı sahne ve dinamik senaryolar |

```

```
