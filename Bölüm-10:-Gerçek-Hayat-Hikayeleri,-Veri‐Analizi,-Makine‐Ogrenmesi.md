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

