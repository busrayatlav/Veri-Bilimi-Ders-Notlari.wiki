Günümüz dijital çağında, saniyeler içinde üretilen veri miktarı, geleneksel veri işleme yöntemlerinin sınırlarını aşmıştır. Artık yalnızca veriyi toplamak değil, bu veriyi anlamlı hale getirmek, analiz etmek ve stratejik kararlar üretmek daha büyük önem taşımaktadır. Bu noktada devreye "Büyük Veri (Big Data)", "Veri Gölü (Data Lake)", "SQL ve NoSQL Veri Tabanları", "Apache Hadoop ve Spark" gibi kavramlar ve teknolojiler girmektedir. Ayrıca, bu sistemlerin birbirine entegre şekilde çalışmasını sağlayan "veri pipeline (veri hattı)" süreçleri de veri mühendisliği mimarisinin temel yapı taşlarından biri haline gelmiştir.


***


# Büyük Veri (Big Data) Nedir?


![Büyük Veri Kaynakları](https://www.sap.com/dam/application/shared/graphics/what-is-big-data-sources.svg)

Büyük veri ya da İngilizce karşılığıyla "Big Data", geleneksel veritabanı sistemlerinin depolama, yönetim ve analiz kapasitesini aşan büyük hacimli, yüksek hızda ve çeşitli formatlarda üretilen verilerdir. Bu veriler sadece boyutları nedeniyle değil; aynı zamanda çeşitliliği, üretim hızı, doğruluk gereksinimi ve analizle ortaya çıkan değeri nedeniyle "büyük" olarak tanımlanır.

Büyük veri, bilgisayarlarımız, mobil cihazlarımız, sensörler, trafik kameraları, uydu sistemleri ve sosyal medya gibi birçok farklı kaynaktan sürekli olarak akar. Bu veriler analiz edilerek işletmelerin daha dayanıklı ve rekabetçi hale gelmesi, verimliliğin artması ve stratejik kararların daha doğru verilmesi sağlanır. 

Örneğin:
- **Netflix**, kullanıcı davranışlarını analiz ederek kişiselleştirilmiş öneriler sunar ve izleyici trendlerine göre içerik üretir.
- **Amazon**, alışveriş geçmişi ve gezinme verilerini kullanarak kullanıcıya özel kampanyalar oluşturur.
- **Akıllı şehirler**, trafik yoğunluğunu analiz edip sinyalizasyon sistemlerini optimize eder.

---

## Büyük Verinin Özellikleri: 5V Kuralı

![Büyük Veri Özellikleri](https://www.sap.com/dam/application/shared/graphics/what-is-big-data-5vs.svg)

Büyük verinin ayırt edici özellikleri "5V" olarak bilinir: Çeşitlilik (Variety), Hacim (Volume), Hız (Velocity), Doğruluk (Veracity) ve Değer (Value). Bu özellikler, büyük verinin karmaşıklığını, potansiyelini ve yönetilme zorluklarını açıklar.

### 1. Çeşitlilik (Variety)
Büyük veri farklı kaynaklardan ve farklı formatlarda gelir. Yapılandırılmış veriler (örneğin veritabanı tabloları), yarı yapılandırılmış veriler (örneğin JSON dosyaları), yapılandırılmamış veriler (örneğin sosyal medya gönderileri, videolar, e-postalar) bu çeşitliliğin örnekleridir.

**Örnek:** Akıllı şehir sistemlerinde; trafik kameralarından alınan video, hava sensörlerinden gelen sıcaklık verisi ve sosyal medya şikayetleri aynı analiz sürecinde birlikte kullanılabilir.

### 2. Hacim (Volume)
Büyük verinin temel özelliği yüksek miktarda veri içermesidir. Günde milyarlarca sosyal medya paylaşımı, terabaytlarca e-posta trafiği ve sayısız sensör verisi bu hacmi oluşturur.

**Örnek:** Facebook her gün yaklaşık 4 petabayt veri üretmektedir.

### 3. Hız (Velocity)
Veriler sürekli olarak ve çok yüksek hızda üretilir. Bu veri akışlarının hızlı şekilde analiz edilmesi gerekir. Gerçek zamanlı veri işleme sistemleri bu ihtiyaca cevap verir.

**Örnek:** Bir kredi kartı sahtekarlık izleme sistemi, işlem yapılmadan önce analiz yapmalı ve sahte işlemleri anında durdurmalıdır.

### 4. Doğruluk (Veracity)
Büyük veri analizlerinde doğruluk kritik önem taşır. Hatalı ya da eksik veriler yanıltıcı sonuçlara neden olabilir. Bu nedenle veri temizliği ve güvenilirlik kontrolü zorunludur.

**Örnek:** Bir trafik analiz sisteminde bozuk hız sensörü, yoğunluk haritasını yanıltabilir. Bu yüzden bu tür verilerin ayıklanması gerekir.

### 5. Değer (Value)
Veri, analiz edilip anlamlı bilgiye dönüştürülmediği sürece değer taşımaz. Büyük verinin amacı, bu verilerden stratejik içgörüler ve karar destekleri üretmektir.

**Örnek:** E-ticaret siteleri, kullanıcı verilerinden elde ettikleri analizlerle kampanyalarını daha etkili planlar.

---

## Büyük Veri Nasıl Çalışır?

![Büyük Veri İşleyişi](https://www.sap.com/dam/application/shared/graphics/what-is-big-data-how-works.svg)

Büyük veri işleme süreci aşağıdaki aşamalardan oluşur:

### 1. Toplama
Veriler; sosyal medya, mobil cihazlar, IoT sensörleri, API'ler gibi kaynaklardan gerçek zamanlı veya toplu olarak toplanır.

**Örnek:** Bir akıllı tarım sisteminde sensörler sıcaklık, nem ve güneş ışığı verilerini sürekli iletir.

### 2. Depolama
Toplanan veriler Hadoop, Amazon S3 veya Azure Data Lake gibi ölçeklenebilir ve dayanıklı sistemlerde saklanır.

### 3. İşleme ve Analiz Etme
Ham veriler işlenerek filtrelenir, dönüştürülür ve analiz edilir. Makine öğrenmesi algoritmaları ve yapay zeka teknikleriyle daha ileri düzey içgörüler üretilir.

**Örnek:** Bir lojistik firması, teslimat rotalarını optimize etmek için konum ve trafik verilerini analiz eder.

### 4. Kullanma ve Görselleştirme
Analiz sonuçları; Tableau, Power BI, Grafana gibi araçlarla görselleştirilir. Bu sayede yöneticiler ve karar vericiler verilere dayalı aksiyonlar alabilir.

---

## Büyük Veri Çözümleri Sunan Şirketler

- **Amazon Web Services (AWS)** – EC2, S3 ve Redshift hizmetleriyle büyük veri çözümleri sunar.
- **Google Cloud** – BigQuery ve Google Cloud Storage gibi hizmetlerle analiz ve saklama çözümleri sağlar.
- **Microsoft HDInsight** – Azure üzerinde Hadoop ve Spark tabanlı büyük veri işleme sunar.
- **IBM Big Data Platform & Watson** – İş zekası ve AI destekli büyük veri çözümleri sunar.
- **Cloudera CDH** – Kurumsal düzeyde Hadoop dağıtımı sunar.
- **Hortonworks** – Açık kaynaklı büyük veri çözümleri sağlar.
- **Infobright, MapR, Pivotal** – Spesifik büyük veri uygulamaları için platformlar.

---

## Büyük Veri Kullanım Senaryoları

### 1. Ürün Geliştirme
Müşteri davranışlarını analiz ederek ihtiyaçlara uygun yeni ürünler geliştirilebilir.

**Örnek:** Netflix, izlenme verilerinden yola çıkarak yeni dizilerin konularını belirleyebilir.

### 2. Tahmine Dayalı Bakım
Makine sensörlerinden gelen veriler analiz edilerek ekipman arızaları tahmin edilebilir.

**Örnek:** Uçak motoru sıcaklık ve titreşim verileri incelenerek bakım zamanı öngörülebilir.

### 3. Müşteri Deneyimi
Kullanıcı davranışları, çağrı merkezi kayıtları ve sosyal medya verileri analiz edilerek kişiselleştirilmiş deneyim sağlanabilir.

**Örnek:** E-ticaret siteleri, ziyaretçilerin gezinme verilerine göre ana sayfada gösterilen ürünleri özelleştirir.

### 4. Dolandırıcılık ve Uyumluluk
Finansal işlemler gerçek zamanlı analiz edilerek anormal aktiviteler tespit edilebilir.

**Örnek:** Banka sistemleri, olağandışı saatlerde yapılan yüksek tutarlı işlemleri otomatik olarak engelleyebilir.

### 5. Makine Öğrenimi
Büyük veri, makine öğrenmesi algoritmalarının eğitilmesi için kritik rol oynar.

**Örnek:** Otonom araçlar, milyonlarca kilometrelik sürüş verisiyle eğitilir.

### 6. Operasyonel Verimlilik
İş süreçleri analiz edilerek darboğazlar belirlenebilir ve performans artırılabilir.

**Örnek:** Bir üretim hattında makine çalışma süreleri izlenerek bakım ve duruşlar optimize edilir.

### 7. İnovasyon
Büyük veriden elde edilen içgörülerle yeni hizmet ve çözümler geliştirilebilir.

**Örnek:** Sağlık alanında genom verilerinin analiziyle kişiye özel tedavi yöntemleri tasarlanabilir.


# Veri Gölü (Data Lake)

Veri Gölü, yapılandırılmış, yarı yapılandırılmış ve yapılandırılmamış verilerin ham haliyle depolandığı esnek ve ölçeklenebilir bir depolama sistemidir. Geleneksel veritabanı sistemlerinden farklı olarak, veri gölleri "schema-on-read" yaklaşımıyla çalışır; yani veriler depolanırken belirli bir şemaya uymak zorunda değildir, bunun yerine veri erişimi sırasında şema uygulanır. Bu yaklaşım, özellikle büyük veri analitiği, makine öğrenimi ve gelişmiş analitik gerektiren senaryolar için uygundur.

## Veri Gölünün Temel Özellikleri
- **Veri Çeşitliliği:** Metin, görsel, video, sensör çıktısı gibi farklı türdeki veriler tek bir ortamda depolanabilir.
- **Ham Veri Depolama:** Veriler, dönüştürülmeden olduğu gibi tutulur. Bu sayede analistler veriyi istedikleri şekilde dönüştürüp analiz edebilir.
- **Esneklik:** Veri gölleri, yapıları gereği farklı veri biçimlerine kolaylıkla uyum sağlar.
- **Analitik Odaklılık:** Veri gölleri, büyük veri madenciliği, tahmine dayalı modelleme ve yapay zeka gibi uygulamalarda tercih edilir.

---

## Veri Gölü ve Veri Ambarı Arasındaki Farklar

![Veri Gölü ve Veri Ambarı Farkları](https://www.gtech.com.tr/wp-content/uploads/2021/11/datalke-1.jpg)

| Kategori | Veri Gölü | Veri Ambarı |
|----------|-----------|-------------|
| **Veri Türleri** | Yapılandırılmış, yarı yapılandırılmış, yapılandırılmamış | Yalnızca yapılandırılmış |
| **Veri İşleme** | Veriler işlenmeden depolanır | Veriler ETL süreciyle dönüştürülerek yüklenir |
| **Şema Yapısı** | Schema-on-read | Schema-on-write |
| **Kullanım Amacı** | Veri bilimciler, analistler için ileri analiz | Raporlama ve iş zekası uygulamaları |
| **Depolama Maliyeti** | Göreceli olarak ucuz | Daha pahalı |
| **Çeviklik ve Esneklik** | Esnek, yeniden yapılandırılabilir | Daha sabit, yeniden yapılandırılması zordur |
| **Kullanıcı Profili** | Teknik kullanıcılar (data scientist, ML engineer) | Operasyonel ve iş kullanıcıları |

---

## Kullanım Alanları

### Veri Ambarı Kullanım Alanları:
- **İş Zekası ve Raporlama:** Satış, stok, performans analizleri gibi operasyonel raporlar oluşturulur.
- **Finansal Analiz:** Kar-zarar, nakit akışı, mali tablolar gibi hesaplamalarda kullanılır.
- **Pazarlama ve Satış:** Segmentasyon ve kampanya analizleri yapılır.

### Veri Gölü Kullanım Alanları:
- **Makine Öğrenimi:** Eğitim ve test veri kümeleri doğrudan veri gölünden alınarak modelleme yapılabilir.
- **IoT Verisi:** Sensörlerden gelen büyük hacimli veriler anlık olarak depolanabilir.
- **Metin ve Görüntü Analizi:** E-postalar, belgeler, videolar gibi yapılandırılmamış veriler analiz için tutulabilir.
- **Çok Kaynaklı Veri Analizi:** Sosyal medya, CRM, ERP gibi sistemlerden gelen heterojen veri kümeleri birlikte işlenebilir.

---

## Teknolojik Platformlar

### Veri Ambarı için Popüler Teknolojiler
- **Amazon Redshift:** AWS üzerinde çalışan ölçeklenebilir veri ambarı çözümüdür.
- **Google BigQuery:** GCP üzerinde yüksek hızlı SQL sorguları için optimize edilmiş bir servistir.
- **Microsoft Azure Synapse Analytics:** Veri ambarı ve veri gölü özelliklerini birleştiren hibrit çözüm sunar.
- **Snowflake:** Bağımsız, bulut tabanlı modern veri ambarıdır, çoklu bulut ortamlarını destekler.

### Veri Gölü için Popüler Teknolojiler
- **Amazon S3:** Veri gölü oluşturmak için yaygın olarak kullanılan obje depolama çözümüdür.
- **Apache Hadoop:** Büyük verinin dağıtık sistemlerde saklanması ve işlenmesini sağlar.
- **Microsoft Azure Data Lake Storage:** Azure platformu üzerinde büyük ölçekli verileri tutmak ve analiz etmek için tasarlanmıştır.
- **Google Cloud Storage:** Google Cloud'un nesne tabanlı veri gölü altyapısıdır.

---

**Örnek:**
Bir e-ticaret şirketi, veri ambarında geçmiş satışları analiz ederken; müşteri yorumları, gezinme verileri ve ürün görselleri gibi yapılandırılmamış verileri veri gölünde saklayabilir ve bu verileri kullanarak doğal dil işleme veya görsel tanıma algoritmalarıyla daha kapsamlı müşteri içgörüleri elde edebilir.


# SQL ve NoSQL Veri Tabanları

![Veri Tabanları Görseli](https://miro.medium.com/v2/resize:fit:1400/1*P44ZCJa6_nYa4qNuM2o4lQ.png)

## 1. SQL Nedir?

SQL (Structured Query Language - Yapılandırılmış Sorgu Dili), ilişkisel veritabanlarında veri yönetimini sağlayan ve kullanıcıların verilerle etkileşime girmesini kolaylaştıran güçlü bir programlama dilidir. Veriler, sütun ve satırlardan oluşan tablolarda düzenlenir. Bu yapılar, özellikle veriler arasındaki ilişkilerin net bir şekilde tanımlandığı, belirli veri türlerinin ve ilişkilerinin bulunduğu senaryolarda kullanılır. Örneğin, "yabancı anahtarlar" sayesinde tablolar arasında ilişkiler kurularak müşteri-sipariş veya çalışan-departman gibi bağlantılar sağlanabilir.

### SQL Veritabanlarının Özellikleri

- **Dikey Ölçeklenebilirlik:** Performansı artırmak için sunucuya daha fazla kaynak (RAM, SSD) eklenebilir.
- **Tablo Yapısı:** Veriler tablo biçiminde düzenlenir. Her satır bir kaydı, her sütun bu kaydın niteliğini belirtir.
- **ACID Uyumluluğu:** Verilerin tutarlılığını, bütünlüğünü ve güvenliğini sağlar.
- **CRUD İşlemleri:** Create, Read, Update, Delete işlemlerini destekler.
- **Karmaşık Sorgular ve Fonksiyonlar:** SQL, prosedürler ve tetikleyicilerle gelişmiş veri manipülasyonları yapılmasını sağlar.

#### Örnek: Çalışan Veritabanı

```sql
CREATE TABLE Calisanlar (
    CalisanID INT PRIMARY KEY,
    Ad VARCHAR(50),
    Soyad VARCHAR(50),
    DepartmanID INT,
    FOREIGN KEY (DepartmanID) REFERENCES Departmanlar(DepartmanID)
);
```

Bu örnek, çalışanlar ve departmanlar arasındaki ilişkiyi gösterir.

## 2. NoSQL Nedir?

NoSQL (Not Only SQL), yapılandırılmamış ve yarı yapılandırılmış verileri depolamak için kullanılan, geleneksel SQL veritabanlarının dışında kalan veri tabanı türlerini kapsar. Büyük hacimli ve hızlı değişen verilerle başa çıkmak için daha esnek, ölçeklenebilir ve hızlı çözümler sunar.

### NoSQL Veritabanlarının Özellikleri

- **Yatay Ölçeklenebilirlik:** Veriler birden fazla sunucuya dağıtılarak yönetilir.
- **Esnek Veri Yapıları:** Anahtar-değer çiftleri, belgeler (JSON), sütun bazlı veya grafik veritabanı yapıları desteklenir.
- **Yüksek Performans:** Gerçek zamanlı uygulamalarda hızlı veri erişimi sağlar.
- **Şema Zorunluluğu Yoktur:** Veri şeması dinamik olarak belirlenebilir.

#### NoSQL Veri Modelleri

- **Anahtar-Değer Mağazaları:** Redis, DynamoDB
- **Belge Tabanlı Veritabanları:** MongoDB, CouchDB
- **Sütun Bazlı Veritabanları:** Cassandra, HBase
- **Grafik Veritabanları:** Neo4j

#### Örnek: MongoDB Belgesi

```json
{
    "_id": 1,
    "ad": "Ahmet",
    "soyad": "Kaya",
    "adres": {
        "sehir": "İstanbul",
        "ilce": "Kadıköy"
    },
    "hobi": ["yüzme", "satranç"]
}
```

Bu yapı, klasik SQL tablosunda tutulması zor olabilecek esnek bir belge modelidir.

## 3. SQL ve NoSQL Karşılaştırması

| Özellik                  | SQL                                  | NoSQL                                |
|--------------------------|---------------------------------------|---------------------------------------|
| **Veri Yapısı**         | Satır-sütun tablosu                  | Esnek (JSON, anahtar-değer, grafik)  |
| **Şema**                | Sabit (önceden tanımlanmış)          | Şemasız veya dinamik                 |
| **Ölçeklenebilirlik**   | Dikey                                | Yatay                                |
| **ACID Uyumu**          | Yüksek                               | Genellikle zayıf (bazıları destekler)|
| **Veri Tutarlılığı**    | Tutarlı                              | Genellikle sonradan tutarlılık       |
| **Sorgu Dili**          | SQL                                  | Özel API veya sorgu dilleri          |
| **Performans**          | Orta-Yüksek                          | Yüksek (özellikle büyük verilerde)   |
| **Uygulama Alanı**      | Finans, ERP, CRM                     | Sosyal medya, IoT, içerik yönetimi   |

## 4. Hangi Durumda Hangisi Kullanılmalı?

### SQL Kullanım Senaryoları

- Finansal sistemler (banka işlemleri, muhasebe yazılımları)
- ERP ve CRM gibi kurumsal uygulamalar
- Yüksek veri tutarlılığı gerektiren uygulamalar

### NoSQL Kullanım Senaryoları

- Gerçek zamanlı veri akışı olan sosyal medya platformları
- IoT cihazlarından gelen veri analizi
- E-ticaret ürün kataloğu, kullanıcı davranış analizi
- Büyük veri analitiği ve makine öğrenmesi sistemleri

## 5. SQL Veritabanı Örnekleri

### MySQL

- Açık kaynaklı ve popüler.
- Web geliştirme için idealdir.
- NoSQL API desteği (Memcached), çoğaltma ve sharding desteği bulunur.

### MS SQL Server Express

- Microsoft destekli, ücretsiz sürüm.
- Küçük ve orta ölçekli uygulamalar için uygundur.
- Felaket kurtarma ve bulut yedekleme özellikleri sunar.

### Oracle Express

- Geliştiriciler için ücretsiz.
- Kurumsal sistemlere geçiş için kolay yükseltme sağlar.

## 6. NoSQL Veritabanı Örnekleri

### MongoDB

- JSON benzeri belge yapısı sunar.
- Yatay ölçeklenebilir.
- Hızlı ve esnek.

### CouchDB

- HTTP/REST arayüzüyle çalışır.
- Şemasızdır, veri çoğaltma kolaydır.
- Offline senkronizasyon destekler.

### Redis

- Anahtar-değer veri modeli.
- Bellek içi çalışarak son derece hızlıdır.
- Genellikle önbellek ve sıralama işlemleri için kullanılır.

---

Her iki veritabanı türü de modern yazılım mimarisinde önemli yer tutar. Doğru sistem, uygulamanızın veri yapısına, tutarlılık ihtiyacına ve ölçeklenebilirlik gereksinimine bağlı olarak seçilmelidir.



# Apache Spark, Hadoop İle Büyük Veri İşleme
![Hadoop vs Spark](https://media.licdn.com/dms/image/v2/D4E12AQEKTmJP4N-MdQ/article-cover_image-shrink_720_1280/article-cover_image-shrink_720_1280/0/1688373251616?e=2147483647&v=beta&t=FBaaCdHzOfmEsoupwhDWBe18KAL43dBPiRAtaaIu7lo)

## Hadoop
Apache Hadoop, büyük veri işleme için kullanılan açık kaynaklı bir yazılım çerçevesidir. Büyük veri kümelerinin paralel olarak işlenmesini ve depolanmasını sağlar. Veri, birden fazla düğümde (node) işlenerek çok büyük veri setlerinin yönetilmesini kolaylaştırır.

### Hadoop’un Kullanımı ve Temel Bileşenleri
1. **Hadoop Common:** Tüm Hadoop bileşenleri için temel kitaplıklar sağlar.
2. **HDFS (Hadoop Distributed File System):** Büyük veri kümeleri, küçük bloklara bölünerek dağıtık şekilde depolanır.  
   ![HDFS](https://miro.medium.com/v2/resize:fit:750/format:webp/1*dDqXet_lMQF2K8uQTo5ZGQ.png)
3. **YARN (Yet Another Resource Negotiator):** Kümelerdeki kaynakları yönetir ve işleri uygun düğümlere yönlendirir.
4. **MapReduce:** "Map" ve "Reduce" adımlarıyla verileri paralel olarak işler.  
   ![MapReduce](https://miro.medium.com/v2/resize:fit:828/format:webp/1*DnBElnjJOO2j-oVSpbyeaA.png)

### Hadoop Küme Yapısı ve Özellikleri
![Hadoop Cluster](https://miro.medium.com/v2/resize:fit:828/format:webp/1*lt7qpMze1GkSNy-AxunDag.png)

- **Küme Yapısı:** Veriler paralel işlenir.
- **Dayanıklılık:** Verilerin kopyaları saklanır, sistem arızalarına karşı dayanıklıdır.
- **Ekonomik:** Düşük maliyetli donanımlarda çalışabilir.

### Hadoop Kullanım Senaryoları
- Büyük veri işleme
- Gerçek zamanlılık gerekmeyen analizler
- Lojistik verilerin gece boyunca işlenmesi

## Apache Spark
Apache Spark, Hadoop’un sınırlamalarını aşmak için geliştirilmiş, bellek içi veri işleme yapan büyük veri analiz platformudur.

### Spark’ın Temel Özellikleri
- **Hız:** Verileri bellekte işler.
- **Gerçek Zamanlılık:** Akış verilerini işleyebilir.
- **Çoklu Dil Desteği:** Java, Scala, Python ve R destekler.

### Spark Bileşenleri
![Spark Architecture](https://miro.medium.com/v2/resize:fit:828/format:webp/0*-_JMTBiJQCaQLvhH.png)

1. **RDD (Resilient Distributed Dataset):** Spark’ın temel veri yapısıdır.  
   ![RDD](https://miro.medium.com/v2/resize:fit:828/format:webp/1*4ROsOlx2WbSYkW6K3c8QLA.png)
2. **DAG:** İşlemler adım adım DAG yapısında yürütülür.
3. **Spark SQL:** SQL tabanlı sorgular için kullanılır.
4. **Spark Streaming:** Gerçek zamanlı veri akışı için.
5. **GraphX:** Grafik verileri için analiz modülü.
6. **MLlib:** Makine öğrenmesi algoritmalarını içerir.

### Spark Kullanım Alanları
- Makine öğrenmesi (örneğin: sahtecilik tespiti)
- Gerçek zamanlı web trafik analizi
- Büyük sosyal ağ grafiklerinin analizi

## Hadoop ve Spark Arasındaki Farklar
![Hadoop vs Spark](https://phoenixnap.com/kb/wp-content/uploads/2021/04/hadoop-spark-data-processing.png)

| Özellik | Hadoop | Spark |
|--------|--------|-------|
| İşlem Modeli | Disk tabanlı MapReduce | Bellek içi RDD |
| Hız | Daha yavaş | Çok hızlı |
| Gerçek Zamanlılık | Yok | Var |
| Arıza Toleransı | Yüksek | Orta-yüksek |
| Maliyet | Düşük | Bellek gereksinimi yüksek |

## MapReduce ve Spark Çalışma Prensipleri

### MapReduce
- **Splitting > Mapping > Shuffle > Reduce > Merge**

### Spark
- **RDD’ler** üzerinden çalışır
- **Lazy Evaluation** prensibi ile işlem yapar

## Hadoop ve Spark Kullanım Senaryoları

### Hadoop
- Web sunucu loglarının gecelik işlenmesi
- Veri gölü üzerinden ETL süreçleri

### Spark
- Gerçek zamanlı finansal işlem analizi
- Makine öğrenmesi eğitimi
- IoT sensörlerinden gelen akış verisi analizi

## Büyük Veri Ekosistemi Araçları
![Ekosistem](https://miro.medium.com/v2/resize:fit:828/format:webp/0*kZfGNpvmPYx_28dd.png)

- **Zookeeper:** Koordinasyon sağlar
- **Hive:** SQL benzeri sorgulama
- **Kafka:** Gerçek zamanlı veri akışı
- **MLlib:** Spark’ın makine öğrenmesi kütüphanesi
- **PySpark:** Python üzerinden Spark kullanımı
- **HBase:** Hadoop için NoSQL veritabanı
- **Oozie:** Hadoop iş akış yönetimi



# Veri Pipeline Süreçleri

## 1. Data Pipeline Tanımı ve Temel İşlemler
![Data Pipeline Görseli](https://media.geeksforgeeks.org/wp-content/uploads/20240923183059/data-pipeline-Overview.webp)

Data Pipeline, verilerin bir kaynaktan alınarak işlenmesi, dönüştürülmesi, depolanması ve analiz edilmesi için kurulan veri akış sistemidir. Bu sistem, veri mühendisliği projelerinde temel yapı taşıdır.

### Temel İşlemler:
- **Veri Temizleme ve Düzenleme**: Eksik, hatalı veya çelişkili verilerin düzeltilmesi. Örneğin, müşteri veri setindeki eksik doğum tarihlerini doldurmak.
- **Veri Zenginleştirme**: Harici veri kaynaklarından alınan bilgilerle veri setinin bilgi değerini artırmak. Örneğin, konum bilgisi olan veriye hava durumu eklemek.
- **Veri Analizi ve Ön İşleme**: Veri dağılımlarını görmek, aykırı değerleri tespit etmek ve dönüştürmek.
- **Gerçek Zamanlı İşleme**: Özellikle sensör verilerinde olduğu gibi, verinin üretildiği anda analiz edilmesi ve işlenmesi.

## 2. Data Pipeline Türleri

### 1. Batch Data Pipeline:
- **Özellik**: Veriler, belirli zaman aralıklarında toplanıp topluca işlenir.
- **Kullanım Örneği**: Gecelik satış verilerinin raporlanması.

### 2. Real-Time Data Pipeline:
- **Özellik**: Veriler anlık olarak işlenir.
- **Kullanım Örneği**: Banka işlemlerinde dolandırıcılık tespiti.

### 3. Data Integration Pipeline:
- **Özellik**: Farklı kaynaklardaki verileri entegre eder.
- **Kullanım Örneği**: Bir e-ticaret platformunun hem web hem mobil uygulama verilerini ortak bir havuza aktarması.

## 3. Data Pipeline'ın Önemi ve Mimarisi

Pipeline mimarisi, veri akışının uçtan uca otomatize edilmesini sağlar.

### Temel Bileşenler:
- **Veri Kaynakları**: IoT cihazları, log dosyaları, sosyal medya API’leri.
- **Veri Alım**: Apache NiFi, Kafka.
- **Veri İşleme**: Spark, Flink.
- **Veri Depolama**: Amazon S3, Google BigQuery.
- **Veri Tüketimi**: Tableau, Power BI, ML modelleri.

Pipeline mimarisi sayesinde sistem hatalara karşı daha dayanıklı, veri akışı daha izlenebilir hale gelir.

## 4. ETL ve Data Pipeline Arasındaki Farklar

![ETL vs Pipeline](https://miro.medium.com/v2/resize:fit:828/format:webp/0*WrHOdo9aY6U42JFf.jpg)

| Özellik            | ETL                                   | Data Pipeline                           |
|--------------------|----------------------------------------|------------------------------------------|
| İşlem Türü         | Genellikle batch                      | Batch + Streaming                        |
| Veri Türü          | Yapılandırılmış                        | Her tür veri (JSON, XML, metin, vb.)     |
| Kullanım Alanı     | Raporlama                              | Gerçek zamanlı analiz, ML, IoT           |
| Araç Örnekleri     | Talend, Informatica                   | Apache Kafka, Apache Airflow             |

## 5. Makine Öğrenmesi ve Veri Bilimi Süreçlerinde Pipeline Kullanımı

ML projelerinde pipeline kullanımı, veri hazırlama ve model eğitimini tek bir yapı içine alır. Böylece tekrarlanabilir ve sürdürülebilir çözümler sunulur.

### Adım Adım ML Pipeline:
1. **Veri Temizleme** – Null değerlerin düşürülmesi, outlier kontrolü.
2. **Özellik Dönüştürme** – Kategorik değişkenlerin sayısallaştırılması.
3. **Model Eğitimi** – Karar ağacı, regresyon, vb.
4. **Model Değerlendirme** – RMSE, Accuracy gibi metriklerle ölçüm.
5. **Model Güncelleme** – Yeni veriyle yeniden eğitme.

### Örnek: Spark MLlib
- Pipeline API ile `VectorAssembler`, `StandardScaler`, `RandomForestClassifier` gibi bileşenler sıralı şekilde çalıştırılır.

## 6. Veri Hattı (Pipeline) Uygulamaları

### Popüler Araçlar:
- **Apache Airflow**: Zamanlanabilir, izlenebilir iş akışları tanımlar.
- **Kedro**: ML odaklı pipeline geliştirme çerçevesi.
- **Dagster**: Gelişmiş tip desteği ve veri kontrolü sağlar.

### Yapılar:
- **Transformer**: Veriyi dönüştüren bileşen (örneğin, one-hot encoder).
- **Estimator**: Öğrenen bileşen (örneğin, regresyon modeli).

Veri çerçevesi (DataFrame) kullanımı sayesinde işlemler vektörel olarak paralel yürütülür.

---

Pipeline sistemleri; ölçeklenebilirlik, izlenebilirlik ve sürdürülebilirlik açısından modern veri projelerinde vazgeçilmezdir.


***


Büyük veri sistemleri artık yalnızca teknoloji devlerinin değil, her ölçekteki kurumun stratejik başarısı için kritik bir role sahiptir. Yapılandırılmış ve yapılandırılmamış verilerin bir arada değerlendirildiği hibrit yapılarda; doğru veri tabanı seçimi, esnek ve ölçeklenebilir veri gölü sistemleri, yüksek performanslı dağıtık işlem motorları ve modüler pipeline mimarileri başarıyı doğrudan etkileyen unsurlar haline gelmiştir.

Bu yazıda ele alınan kavramlar; veri mühendisliği, makine öğrenmesi ve iş zekâsı gibi farklı disiplinlerin birbiriyle nasıl entegre çalıştığını göstermektedir. Gelişen teknolojilerle birlikte bu sistemler daha erişilebilir hale gelirken, şirketlerin karar alma süreçlerinde veriye dayalı yaklaşımlara yönelmesi kaçınılmaz bir gereklilik haline gelmiştir. 

Büyük veriyi sadece toplamak değil, anlamlandırmak ve doğru araçlarla yönlendirmek artık veri çağının temel başarım kriteridir.
