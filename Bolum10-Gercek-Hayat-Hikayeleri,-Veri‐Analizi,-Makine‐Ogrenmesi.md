# Veri Gizliliği


Veri gizliliği (veya bilgi gizliliği ya da veri koruma), verilerin erişimi, kullanımı ve toplanması ile veri sahibinin bu veriler üzerindeki yasal haklarını ifade eder. Bu kavram şunları kapsar:


- Özel verilere yetkisiz erişimden korunma  
- Verilerin uygunsuz kullanımına karşı koruma  
- Bireyler veya şirketler hakkında veri toplanırken doğruluk ve eksiksizliğin sağlanması  
- Veri içeriğinin erişilebilirliği ve veri sahibinin bu verilere erişim ve sahiplik hakkı  
- Bu verileri inceleme, güncelleme veya düzeltme hakkı  


Veri gizliliği aynı zamanda, veri gizliliği ihlal edildiğinde ortaya çıkabilecek maliyetleri de kapsar.


### Bu maliyetler şunları içerebilir:
- **Maddi maliyetler:** Düzenleyiciler tarafından verilen para cezaları, davalardaki tazminat ödemeleri veya sözleşme kurallarına uyumsuzluk  
- **Manevi maliyetler:** İtibar kaybı ve müşteri güveninin sarsılması  


Farklı kültürlerin gizliliğe verdikleri değer değişiklik gösterebilse de, gizliliğin temel, içsel ve sosyal bir değer taşıdığı konusunda geniş bir uzlaşı vardır. Dolayısıyla, veri gizliliğinin sağlanması zor ve karmaşık olsa da, yasal standartları, etik ilkeleri ve sosyal ile çevresel kaygıları bir araya getiren kapsamlı bir gizlilik yaklaşımı mümkündür ve gereklidir.


**Kaynak:** [ResearchGate](https://www.researchgate.net/publication/338331380_An_Ethical_Approach_to_Data_Privacy_Protection)










# Veri Kümesi Yanlılığı


Veri kümesi yanlılığı, bir modeli eğitmek için kullanılan verilerin, modelin kullanılacağı gerçek dünya senaryolarını doğru bir şekilde temsil etmediği makine öğreniminde (ML) kritik bir sorundur. Bu tutarsızlık, eğitim sırasında iyi performans gösteren ancak gerçek dünya uygulamalarında kötü performans gösteren modellere yol açabilir. Önyargılı veri kümeleri sonuçları çarpıtarak özellikle sağlık, finans ve ceza adaleti gibi hassas alanlarda yanlış tahminlere ve potansiyel olarak zararlı sonuçlara yol açabilir. Adil, doğru ve güvenilir yapay zeka sistemleri geliştirmek için veri kümesi yanlılığının ele alınması çok önemlidir.


## Veri Seti Yanlılığı Türleri


Çeşitli veri kümesi yanlılığı türleri, makine öğrenimi modellerinin performansını ve adilliğini etkileyebilir. Bazı yaygın türler şunlardır:


- **Örnek Yanlılığı:** Veri kümesi popülasyonun gerçek dağılımını yansıtmadığında ortaya çıkar. Örneğin, öncelikle bir demografik grubun görüntüleri üzerinde eğitilen bir yüz tanıma modeli diğerlerinde düşük performans gösterebilir.
- **Etiket Yanlılığı:** Veri setindeki etiketler yanlış veya tutarsız olduğunda ortaya çıkar. Bu, veri etiketleme sırasında insan hatası veya veri toplama sürecindeki sistematik hatalar nedeniyle meydana gelebilir.
- **Doğrulama Önyargısı:** Veri kümesi önceden var olan inançları veya hipotezleri doğrulayacak şekilde toplandığında veya etiketlendiğinde ortaya çıkar. Bu da söz konusu önyargıları güçlendiren modellere yol açabilir.


## Veri Seti Yanlılığının Gerçek Dünyadan Örnekleri


Veri kümesi önyargısı çeşitli gerçek dünya uygulamalarında ortaya çıkabilir ve genellikle önemli sonuçlar doğurabilir.  
İşte iki somut örnek:


- **Sağlık Hizmeti:** Ağırlıklı olarak belirli bir demografik gruba ait görüntüler üzerinde eğitilen bir tıbbi görüntü analiz modeli, diğer gruplara uygulandığında daha düşük doğruluk sergileyebilir. Bu durum, yeterince temsil edilmeyen popülasyonlar için yanlış teşhise veya gecikmiş tedaviye yol açabilir.
- **İşe Alım:** Geçmiş önyargıları (örneğin cinsiyet veya ırk önyargısı) yansıtan geçmiş işe alım verileri üzerinde eğitilmiş yapay zeka güdümlü bir işe alım aracı, belirli demografik grupları diğerlerine tercih ederek bu önyargıları sürdürebilir. Bu da adil olmayan işe alım uygulamalarına ve işyerinde çeşitliliğin azalmasına neden olabilir.


## Veri Seti Önyargısının Belirlenmesi ve Azaltılması


Veri kümesi yanlılığının belirlenmesi, veri toplama, etiketleme ve ön işleme adımlarının dikkatli bir şekilde incelenmesini gerektirir. Keşifsel veri analizi, istatistiksel testler ve görselleştirme gibi teknikler önyargıların ortaya çıkarılmasına yardımcı olabilir. Veri görselleştirme bu konuda özellikle faydalı olabilir. Tespit edildikten sonra, yanlılığı azaltmak için çeşitli stratejiler uygulanabilir:


- **Veri Büyütme:** Daha fazla temsili örnek ekleyerek veya sentetik veri noktaları oluşturmak için veri artırma gibi teknikler kullanarak veri kümesinin çeşitliliğini artırmak.
- **Yeniden Örnekleme:** Az temsil edilen grupları fazla örnekleyerek veya fazla temsil edilen grupları az örnekleyerek veri kümesini dengelemek.
- **Algoritmik Adalet:** Eğitim sırasında önyargıyı azaltmak için tasarlanmış algoritmaların kullanılması, örneğin adalet kısıtlamalarını uygulayanlar veya düşmanca debiasing teknikleri kullananlar.


**Kaynak:** [Ultralytics](https://ultralytics.com/tr/glossary/dataset-bias)


# Makine Öğreniminde Adalet


Adaletin herkes için farklı tanımları vardır. Herkesin adaleti kendine göre haklıyken adil ve tarafsız kararlar almak her zaman mümkün olmuyor. Pek çok karmaşık problemi çözebilen ve duygusal zekaya sahip olan insan beyni, net kararlar vermede zorluk yaşarken, makine öğrenmesinde bununla karşılaşmak büyük bir sürpriz değil.
Yapay Zeka başarılıdır ancak kötüye kullanılabilir. Makine Öğreniminin büyük ölçüde verilere dayandığından bahsettik. Yapay zekanın kesinlikle objektif olduğunu düşünmek yanıltıcı olacaktır. Algoritma yalnızca insanın öğrettiklerini öğrenmede objektiftir. Veriler insanlar tarafından sağlandığı için taraflı olabilir.


## Adaletsizliğin sebepleri nelerdir?


Makine öğrenmesinde karar verici aslında algoritma değil veridir. Veriler algoritmaya giden yolu işaret eder. Makine öğrenimi sürecinde algoritma öncelikle tren verilerini görür; daha sonra bu verilerden öğrendiği kararlara göre test setindeki satırları çıktı olarak verir. Makine öğrenmesinde nelerin önyargıya neden olabileceğini kısaca açıklayalım. Bu durumları ilerleyen bölümlerde inceleyeceğim.


1- Çarpık örnek (Skewed Sample)
Proje başlangıcında verilerde bir sapma varsa zamanla bu sapmalar birleşebilir ve bundan sonraki gözlemler bu yönde olacaktır. Sapmalardan dolayı oluşturulan modeller ve çıktılar gerçeklikle çelişmektedir. Bu madde için polis kayıtlarında sabıka kayıtlarını sağlayabiliriz. Bölgelere göre polis kayıtlarındaki suç kayıt sayılarına göre şöyle bir projemiz olsun; ekipmanlar, görevli yönlendirmeleri ve bölgelere takibi. Böylece proje başlangıcında suç
eğilimi yüksek olan bölgelere daha fazla yönlendirme yapılacak. Sonuç olarak bu bölgelerde suç kayıtları daha yüksek olacak. Diğer bölgelerde yaşayan kişilerde suç oranları daha yüksek olsa bile polisin daha az ilgi gösterdiği bölgeler olduğu için kayıtlara geçmeyebilir. Bu verilerle oluşturulan modeller ve sonuçlar da pek verimli olmayacaktır.


2- Kusurlu örnekler (Tainted Sample)
Bir makine öğrenimi sistemi, eski verilerde insan önyargısından kaynaklanan mevcut önyargıyı kullanır ve korur. Örneğin işe alım sistemlerinde işe alım yöneticisi, yöneticinin verdiği işe alım kararlarını etiket olarak kullanıyorsa sistem, iş başvurusunda bulunan kişinin adayları seçme kapasitesine bakmaz. Bilgilerinde bu etiketi bulunmayan adayların başvurusu reddedilecektir.
Google çeviri başka bir örnek olabilir. Makine çevirmenlerini test ettiğimizde birçok dil çifti ve diğer profesyonel kelimeler için aynı basmakalıp çevirilerin ortaya çıktığını görüyoruz. Türkçe zamirlerin cinsiyeti yoktur ve böyle bir zamiri İngilizceye çevirirken sistem, eğitim setinin istatistiklerine en uygun cümleyi seçer. Bir metinden istatistiksel bir dil modeli oluşturduğumuzda, Mesleki sözcükler dünyadaki cinsiyet çağrışımlarının gerçek istatistiklerini yansıtır.


3- Sınırlı özellikler (Limited features)
Bazı sütunlar azınlık grupları için daha az bilgilendirici veya daha az güvenilir olabilir. Bir azınlık grubunun etiketinin doğruluğu çoğunluk grubunun etiketinin doğruluğundan daha düşükse, sistem bu gürültüden dolayı azınlık grubunun tahmini için çok daha düşük bir doğruluğa sahip olma eğilimindedir.


4- Örneklem büyüklüğü eşitsizliği (Sample size disparity)
Verilerdeki homojenliğin çok yüksek olması da adaletsizliğin nedeni olabilir. Örneğin Nikon fotoğraf makinelerinde göz kırpmaları otomatik olarak kontrol eden algoritmalar bu konuda güzel bir örnek olabilir. Algoritma, kararlarında Asyalı insanları diğer ırklara göre çok daha yüksek oranda göz kırpıyor olarak işaretler. Bunun nedeni, bir algoritma popülasyonun yalnızca bir kısmından gelen verilerle sunulduğunda sonuçların nasıl olabileceğine dair bir gösterge vermesidir.


KAYNAK: https://mervetatlidil.medium.com/makine-%C3%B6%C4%9Freniminde-adalet-fairness-in-machine-learning-cb805373aa71




# Hello, Markdown!


# Genel Veri Koruma Yönetmeliği, Yani GDPR Nedir?
Günümüzün dijital dünyasında, veri gizliliği ve güvenliği giderek daha fazla önem kazanmaktadır. Özellikle işletmeler için, müşteri verilerini korumak ve uygun bir şekilde işlemek, başarının anahtarı haline gelmiştir. Avrupa Birliği tarafından 2018 yılında yürürlüğe giren Genel Veri Koruma Tüzüğü (GDPR), işletmeler için büyük bir dönüm noktasıdır.
GDPR, Avrupa Birliği (AB) ve Avrupa Ekonomik Alanı (AEA) içindeki tüm bireyler için veri koruma ve gizlilik ile ilgili AB mevzuatı olan Genel Veri Koruma Yönetmeliği anlamına gelir. GDPR, bireylere kişisel verilerinin kontrolünü geri vermeyi ve AB içindeki düzenlemeyi basitleştirmeyi amaçlamaktadır.
GDPR, AB’de bulunan bireylerin kişisel verilerini işleyen tüm kuruluşlara, kuruluşun bulunduğu yere bakılmaksızın uygulanır. Ayrıca, AB dışında bulunan bireylerin kişisel verilerini işleyen kuruluşlara, AB sakinlerine mal veya hizmet sundukları veya AB sakinlerinin davranışlarını izledikleri takdirde uygulanır.


## GDPR Uyumluluğunun Önemi
- GDPR uyumluluğu, işletmeler için bir dizi nedenden dolayı önemlidir:
- Bireylerin mahremiyetini korumak
- Para cezaları ve diğer yaptırımlardan kaçınmak.
- Müşteriler ve ortaklarla güven oluşturmak.
- Veri işleme verimliliğini artırmak.
- Diğer yasalara ve düzenlemelere uyum sağlamak


## GDPR’nin Temel Hükümleri
GDPR, kuruluşların uyması gereken bir dizi temel hüküm içerir:


-Bireylerden kişisel verilerini toplamadan veya işlemeden önce açık rıza almak: Bu, kuruluşların, kişisel verilerini toplamadan veya işlemeden önce bireylerden açık ve bilgilendirilmiş rıza almaları gerektiği anlamına gelir.
-Bireylere kişisel verilerine erişme ve silme haklarını vermek: Bireyler, kuruluşlar tarafından tutulan kişisel verilerine erişme ve artık gerekli olmadığı takdirde silinmesini talep etme hakkına sahiptir.
-Kişisel verilerin işlenmesini gerekli olana sınırlandırmak: Kuruluşların, yalnızca işlendikleri amaç için gerekli olan kişisel verileri toplama ve işleme hakları vardır.
-Kişisel verileri korumak için uygun teknik ve idari güvenlik önlemlerini uygulamak: Kuruluşların, kişisel verileri yetkisiz erişim, kullanım, ifşa, değişiklik veya imhadan korumak için uygun teknik ve idari güvenlik önlemleri uygulama hakları vardır.
-Kişisel veri ihlallerini gecikmeksizin bireylere bildirmek: Kuruluşların, veri ihlali, bireyin hak ve özgürlüklerine yüksek risk oluşturması muhtemel ise, gecikmeksizin bireylere veri ihlallerini bildirmeleri gerekir.


## Peki GDPR Tam Olarak Ne İşe Yarar?


- Bireylerin mahremiyetini korumak: GDPR, bireylere kişisel verilerinin kontrolünü geri verir ve kişisel verilerinin nasıl kullanıldığını bilme haklarını verir. GDPR ile uyumlu olmak, işletmelerin bireylerin mahremiyetini koruyabilmesine ve müşterileriyle güven inşa edebilmesine yardımcı olur.
- Para cezaları ve diğer yaptırımlardan kaçınmak: GDPR, ihlalleri için önemli para cezaları uygular, bu da işletmeler için büyük bir mali risk olabilir. GDPR ile uyumlu olmak, işletmelerin bu para cezalarından ve diğer yaptırımlardan kaçınmasına yardımcı olur.
- Müşteriler ve ortaklarla güven inşa etmek: Müşteriler ve ortaklar, giderek daha fazla veri mahremiyetinden endişe duymaktadır. GDPR ile uyumlu olmak, işletmelerin müşterilerine ve ortaklarına verilerinin korunmasına adanmış olduklarını gösterebilir.
- Veri işleme verimliliğini artırmak: GDPR, işletmelerin kişisel verileri korumak için uygun teknik ve idari güvenlik önlemleri uygulamasını gerektirir. Bu, işletmelerin veri ihlalleri ve diğer olayların riskini azaltarak veri işleme verimliliğini artırmalarına yardımcı olabilir.
- Diğer yasalara ve düzenlemelere uyum sağlamak: GDPR, California Tüketici Gizlilik Yasası (CCPA) ve Brezilya Genel Veri Koruma Yasası (LGPD) gibi dünyanın diğer veri koruma yasalarıyla uyumludur. GDPR ile uyumlu olmak, işletmelerin bu diğer yasalara ve düzenlemelere de uymalarına yardımcı olabilir.


## İşlemlerinizde GDPR uyumluluğunu sağlamak için bazı ek ipuçları:
- Veri koruma sorumlusu (DPO) atayın: GDPR, 250’den fazla çalışanı olan kuruluşlara bir DPO atamayı zorunlu kılar. DPO, kuruluşun GDPR ile uyumlu olmasını sağlamaktan sorumludur.
- Veri koruma etki değerlendirmesi (DPIA) yapın: DPIA, bir veri işleme faaliyetinin bireylerin hak ve özgürlüklerine etkisini değerlendirme sürecidir. GDPR, belirli türde veri işleme faaliyetleri için bir DPIA yapılmasını gerektirir. Veri işleme faaliyetlerinizin kayıtlarını tutun. GDPR, kuruluşların veri işleme faaliyetlerinin kayıtlarını tutmasını gerektirir. Bu kayıtlar, veri işleme amacını, işlenen kişisel veri kategorilerini, kişisel veri alıcılarını ve kişisel verileri korumak için uygulanan güvenlik önlemlerini belgelemelidir.
- Çalışanlarınıza veri koruma konusunda eğitim verin: GDPR ve uyumluluğuna ilişkin çalışanlarınızı eğitmek önemlidir. Bu eğitim, kuruluşun veri işleme faaliyetlerini, bireylerin haklarını ve kişisel verileri korumak için uygulanan güvenlik önlemlerini içermelidir.


## Kişisel Verilerin Korunması Kanunu, KVKK Nedir?
Kişisel Verilerin Korunması Kanunu (KVKK), 2016 yılında Türkiye’de yürürlüğe giren bir kanundur. Bu kanun, kişisel verilerin korunmasını sağlamak ve kişilerin temel hak ve özgürlüklerini korumayı amaçlamaktadır.
KVKK’ ya göre kişisel veri, “kimliği belirli veya belirlenebilir gerçek kişiye ilişkin her türlü bilgidir. Bu kapsamda, kişinin adı, soyadı, adresi, telefon numarası, e-posta adresi, doğum tarihi, fotoğrafı, kimlik numarası, banka hesap bilgileri, sağlık bilgileri, cinsel yönelimi, siyasi görüşü gibi bilgiler kişisel veri olarak kabul edilmektedir.


## Peki KVKK Neden Önemlidir?
- Kişisel veriler, bireylerin kimliklerini, iletişim bilgilerini, finansal bilgilerini ve sağlık bilgilerini içeren bilgilerdir. Bu bilgiler, bireylerin kimliklerinin çalınması, dolandırıcılık yapılması, kara para aklama ve ayrımcılık yapılması gibi risklere maruz kalmalarına neden olabilir.
- KVKK, kişisel verilerin korunmasını ve bireylerin mahremiyetini sağlamaya yönelik önemli adımlardır. Bu yasalara uymak, işletmelerin hukuki risklerden korunmasına, müşterilerinin güvenini kazanmasına ve rekabet avantajı elde etmesine yardımcı olabilir.


## Türkiye’nin KVKK Mevzuatı
- Türkiye, GDPR’ ye dayanan Kişisel Verilerin Korunması Kanunu (KVKK) adlı kendi veri koruma yasasına sahiptir. KVKK, Türkiye’de bulunan bireylerin kişisel verilerini işleyen tüm kuruluşlara, kuruluşun bulunduğu yere bakılmaksızın uygulanır.
- KVKK, GDPR’ nin birçok hükmünü içermektedir, örneğin, bireylerden kişisel verilerini toplamadan veya işlemeden önce açık rıza alma, bireylerin kişisel verilerine erişme ve silme hakkı ve kişisel verileri korumak için teknik ve idari güvenlik önlemleri uygulama yükümlülüğü gibi.
Ancak, KVKK ile GDPR arasında bazı farklılıklar da vardır. Örneğin, KVKK, kuruluşlara veri koruma sorumlusu (DPO) atamayı zorunlu tutmamaktadır. Ek olarak, KVKK, belirli sınırlı durumlarda, örneğin bir sözleşmenin ifası için veya yasal bir yükümlülüğün yerine getirilmesi için gerekli olduğunda, kuruluşlara bireylerin izni olmadan kişisel veri işleme imkanı vermektedir.


## GDPR ve KVKK Arasındaki İlişki


- GDPR ve KVKK, kişisel verilerin korunmasına yönelik temel ilkeleri paylaşmaktadır. Ancak, her iki yasada da bazı farklılıklar bulunmaktadır.
- GDPR, AB’de yaşayan bireylerin kişisel verilerinin korunması için uygulanan bir yasadır. KVKK ise Türkiye’de yaşayan bireylerin kişisel verilerinin korunması için uygulanan bir yasadır.
- GDPR, KVKK’ dan daha kapsamlı bir yasadır. GDPR, kişisel verilerin toplanması, işlenmesi, saklanması ve aktarılması için daha sıkı düzenlemeler getirmektedir.


## KVKK’ nin temel ilkeleri şunlardır:
- Hukuka uygunluk, şeffaflık ve amaçla sınırlılık ilkesi: Kişisel veriler, hukuka uygun olarak ve bireylerin açık rızasını alarak işlenmelidir. Kişisel veriler, yalnızca işlendikleri amacın gerektirdiği ölçüde işlenmelidir.
Doğruluk ve güncellik ilkesi: Kişisel veriler, doğru ve güncel olmalıdır. Kişisel verilerdeki değişiklikler, derhal güncellenmelidir.
- Sınırlılık ilkesi: Kişisel veriler, işlendikleri amaç için gerekli olan ölçüde toplanmalı ve işlenmelidir.
- İlgililik ve ölçülülük ilkesi: Kişisel veriler, işlendikleri amaç için gerekli olan ölçüde alakalı ve sınırlı olmalıdır.
Süre sınırlılığı ilkesi: Kişisel veriler, işlendikleri amacın gerektirdiği süre boyunca saklanmalıdır.
Saklamanın gerekli olması durumunda veri güvenliğinin sağlanması ilkesi: Kişisel veriler, işlendikleri amaç için gerekli olan süre boyunca, uygun güvenlik önlemleri alınarak saklanmalıdır.
- İrtibat kurabilme hakkı ilkesi: Kişiler, kişisel verilerinin işlenmesine ilişkin bilgilendirilme, kişisel verilerinin işlenme amacını öğrenme, kişisel verilerinin işlenme amacını öğrenme, kişisel verilerinin işlenmesini isteme, kişisel verilerinin silinmesini isteme, kişisel verilerinin düzeltilmesini isteme, kişisel verilerinin aktarılmasını isteme, kişisel verilerinin işlenmesine itiraz etme ve kişisel verilerinin aktarılmasına itiraz etme hakkına sahiptir.


KAYNAK: https://www.doxagon.com/blog/gdpr-kvkk/


# Tanı İçin Büyük Tıbbi Veri Analitiği
Büyük tıbbi veri", erken hastalık tespiti ve sağlık risklerinin erken belirtilerini sağlamak amacıyla çok sayıda tıbbi/klinik verinin toplanması ve analiz edilmesi anlamına gelir. Tıbbi veriler, hastalık teşhisinde kullanılan ve tıbbi ilgiye sahip bir veri tabanını içerir. Büyük tıbbi veri analitiği, daha iyi tedavi politikalarının düzenlenmesi veya uygulanması, daha hızlı hastalık tespiti, genişletilmiş kişiselleştirilmiş ilaç tedavisi ve daha iyi sonuçlarla daha ucuz ve daha kapsamlı teşhis imkanı sunarak tıbbi bakımı reforme edebilir, bakıcıları, tıbbi cihaz/yazılım geliştiricilerini ve politika yapıcıları destekleyebilir. Büyük tıbbi veri, özellikle sağlık hizmetleri açısından hacim, çeşitlilik, hız ve doğruluk ile değer gibi özellikleri kapsar.


## Veri Yaşam Döngüsü
Büyük tıbbi veri analitiği için veri yaşam döngüsü şu adımları içerir:
1. Veri Toplama: Sürecin ilk aşaması, çeşitli arşivlerden ve kaynaklardan veri toplamak ve saklamaktır. Veri, yapılandırılmış veya yapılandırılmamış olabilir ve kalite üzerindeki etkisi bu aşamada tahmin edilebilir.
2. Veri Ön İşleme: Bu aşama, verileri temizlemeye ve daha fazla analiz için uygun şekilde sıralamaya yardımcı olur. Verilerin hazırlanması, süreci ilerletmek için önemli bir adımdır.
3. Veri Azaltma ve Dönüştürme: Bu aşama, en az fark edilebilir veri segmentlerini azaltarak veri hattındaki verilerin işlenmesine yardımcı olur. Veri dönüştürme, farklı sayısal ve sıkıştırma hesaplamaları uygulayarak verileri değiştirmeyi amaçlar, ancak sistem herhangi bir veri kaybetmez.
4. Veri Analitiği: Veri Analitiği, çıkarımlar yaparak verileri analiz etmede önemli bir rol oynar. Bu sonuçlar kullanılarak işlem planları iyileştirilebilir ve açık ilişkiler kurulabilir.
5. Veri Çıktısı: İstatistiksel ve bilimsel veriler, verilen bilgi kaynaklarına bağlı olarak sunulur. Üretilen raporlar, kullanıcının görüntülemesi için farklı formatlarda doğru bir şekilde yorumlanır. Çıktı verileri, hedefe ulaşmada yardımcı olan önemli verilerdir.


## Büyük Tıbbi Verinin Sağlık Sistemi Üzerindeki Etkisi
Büyük tıbbi verinin potansiyeli, en uygun veya doğru hasta teşhisi ve sağlık bilişim sisteminde kullanılan verilerin doğruluğu açısından sonuçları değiştirebilmesidir. Büyük miktarda verinin incelenmesi, tıbbi yönetim yapısını güçlü bir şekilde etkileyecektir.


## Sağlık Endüstrisi İçin Dijital Büyük Tıbbi Veri Analitik Uygulamaları
Tıbbi veriler genellikle heterojen ve karmaşık verilerdir, bu nedenle hasta durumu, klinik aktiviteler ve incelemelerle ilgili anlamlı bilgileri çıkarmak zordur. Hadoop ekosistemi olarak bilinen bir dizi yazılım aracı, tıp alanının çok çeşitli verilerle başa çıkmasına yardımcı olabilir. Tıp alanındaki Hadoop ortamının farklı yönleri şunlardır:
- Kanser ve Genomik Tedavi: İnsan DNA'sı üç milyar baz çifti içerir. Hastalıkları anlamak ve onlarla mücadele etmek için tedaviler planlamak adına verilerin adil bir şekilde entegrasyonu hayati önem taşır. MapReduce (Hadoop teknolojisi), bu milyarlarca DNA baz veri setini verimli bir şekilde işler ve hastalığın özgüllüğüne uygun alakalı bir tedavi planı sunar, bu da hastaların hayatını kurtarmak için büyük tıbbi veri analizi yoluyla tedaviye temel oluşturur.
- Hasta Vital Takibi: Hastane personeli çalışmalarını büyük veri teknolojisi ile ilişkilendirir ve Hadoop Dağıtılmış Dosya Sistemi'ndeki (HDFS) Hadoop tabanlı bileşenleri kullanır. Hastaneler, hastaların kalp atışı, nabız ve diğer hayati belirtilerini izleyen ekipmanlarla donatılmıştır. Bir alarm sistemi, personeli herhangi bir sorundan haberdar ederek hastaların sağlığını güvence altına alır.
- Sağlık İstihbaratı: Hastaneler, klinikler ve sağlık kuruluşları, en iyi sonucu elde etmelerine yardımcı olan büyük tıbbi veri analizi ile Hadoop teknolojisini kullanır. Hadoop ekosisteminin Pig, Hive ve MapReduce bileşenleri, sigorta şirketleri için önemli verileri (örneğin, istenen yaş) çıkarmak üzere veri kümelerini işler.
- Dolandırıcılık Önleme ve Tespiti: Hadoop ile kuruluşlar, geçmiş sağlık talepleri, ses kayıtları, ücretler ve demografilerle ilgili veriler aracılığıyla dolandırıcılığı tespit etmek için bir tahmin modeline dayanan uygulamalar kullanır.


## Hastalık Teşhisinde Büyük Tıbbi Veri Analitiği
Büyük tıbbi veri analizinde, devasa karmaşık veri tabanları toplanır, değerlendirilir ve sonuç sunulur. Tıbbi veri analizi, hasta raporları, giyilebilir cihazlar, teletıp hizmetleri, genomik veriler, farmasötik veriler, elektronik sağlık kayıtları (EHR'ler), klinik araştırmalar vb. yoluyla toplanır. Bu bölümde, hastalıkların teşhisinde büyük tıbbi veri analitiğinin önemi vurgulanmaktadır.
- Kalp krizi tahmini: Büyük veri analitik araçları ve veri madenciliği teknikleri, kalp krizi olasılığını erken belirlemede faydalı olabilir. Özellikle veri madenciliği ve makine öğrenimi algoritmaları, kalp krizi olasılığını erken aşamada tanımlayabilen yazılımların geliştirilmesinde kullanılabilir.
- Epilepsi ve epileptik nöbet teşhisi: Derin öğrenme yaklaşımları ve düşük güçlü nöromorfik çipler kullanılarak epileptik nöbetler tahmin edilebilir. EEG verileri, nöbetleri anlamak için önemli bilgiler içerir.
- Parkinson hastalığı teşhisi: Bilgisayar destekli teşhis (CAD) sistemleri, veri ön işleme, özellik çıkarma ve veri sınıflandırma gibi adımlarla nörolojik hastalıkların teşhisinde kullanılabilir. Makine öğrenimi yaklaşımları (adaptive boosting, destek vektör makineleri vb.) Parkinson hastalığını yüksek doğruluk oranlarıyla tahmin edebilir. Mobil uygulamalar aracılığıyla toplanan veriler ve yapay zeka tabanlı platformlar da Parkinson teşhisinde umut verici sonuçlar göstermiştir


## Hastalık teşhisinde kullanılan önemli araçlar ve algoritmalar şunlardır:
- Makine öğrenimi (ML): Büyük ve karmaşık sağlık verilerini özümseme, analiz etme ve değerlendirme konusunda önemli faydalar sağlar. Denetimli, denetimsiz ve takviyeli öğrenme gibi farklı ML kategorileri klinik veri setlerinin analizinde kullanılmaktadır. Özellikle derin sinir ağları, çok etiketli okumalar üretebilir ve farklı hastalık kategorilerini sınıflandırabilir. FDA onaylı ilk ML aracı olan IDx-DR gibi araçlar da klinik sorunların tespitinde kullanılmaktadır.
- Veri madenciliği: Büyük tıbbi veri kümelerindeki gizli örüntüleri, ilişkileri ve bilgileri ortaya çıkarmak için kullanılır. Apache Hadoop gibi açık kaynaklı platformlar, büyük veri kümelerini bilgisayar kümelerinde işlemek ve depolamak için yaygın olarak kullanılmaktadır. Metin madenciliği tabanlı Hadoop sistemleri (PHSHT), hasta raporlarını analiz ederek hastalık kuralları oluşturabilir ve karar almaya yardımcı olabilir.
- Nesnelerin İnterneti (IoT): Sensörlerden ve giyilebilir cihazlardan toplanan büyük tıbbi veriler, gerçek zamanlı izleme yoluyla hastalıkları tahmin etmede veya ani sağlık sorunlarında acil önlemler alınmasına yardımcı olabilir.


## Büyük tıbbi veri analitiğinin hastalık teşhisindeki potansiyeline rağmen bazı zorluklar da bulunmaktadır:
Büyük ve heterojen klinik verilerin işlenmesi ve standart tedavi protokolleriyle ilişkilendirilmesi.
- Karmaşık yapılandırılmamış klinik notların anlaşılması.
- Genomik veri gibi karmaşık verilerin yoğun hesaplama gerektirmesi.
- Davranışsal verilerin yakalanmasındaki zorluklar.
- Tıbbi görüntülerin düşük kalitesi ve klinik notların yorumlanması ihtiyacı.
- Hasta verilerinin gizliliği ve güvenliği ile ilgili yasal hususlar.
- Nadir hastalıkların teşhisinde yeterli veri olmaması.


## Gelecekte, büyük tıbbi veri analitiği:
- Devam eden araştırmalarla dinamik bir döngü oluşturarak hasta odaklı sağlık hizmetlerini ve kişiselleştirilmiş tıbbı geliştirebilir.
- Hastalıkların erken teşhisine ve salgınların/pandemilerin tahmin edilmesine yardımcı olabilir.
- Veri kalitesini, yapısını ve erişilebilirliğini iyileştirebilir.
- Sağlık sonuçlarını iyileştirerek ve kaynak israfını azaltarak bakım kalitesini artırabilir.
- Sağlık politikacılarına yardımcı olacak yaklaşımlar geliştirerek halk sağlığını yönetmek için daha iyi yapılar sağlayabilir.


KAYNAK:https://www.sciencedirect.com/science/article/pii/B9780323919074000133?fr=RR-2&ref=pdf_download&rr=923f9833ee754bdd


