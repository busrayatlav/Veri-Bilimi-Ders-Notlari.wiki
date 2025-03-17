Kitabın bu bölümünde veri biliminin temellerini oluşturan istatistiki kavramlara ve regresyon modellerine değinilecektir.

## Bunları Biliyor Muydunuz ?
📌 Doğum Günü Paradoksu: 23 kişilik bir grupta aynı doğum gününe sahip olma olasılığı %50'den fazladır!

📌 Ortalama vs. Ortanca: Çarpık dağılımlarda ortanca daha güvenilir bir ölçüttür, uç değerlerden etkilenmez.

📌 Küçük Sayılar Yanılgısı: Küçük örneklerde sonuçlar yanıltıcı olabilir, büyük veri daha güvenilirdir.

📌 Sahte Korelasyonlar: İki değişkenin birlikte değişmesi neden-sonuç ilişkisi olduğu anlamına gelmez!

📌 Bayes Teoremi: Pozitif test sonucu her zaman yüksek olasılıkla hasta olduğunuz anlamına gelmez.

📌 Normal Dağılım Efsanesi: Gelir dağılımı gibi bazı veriler normal değil, ağır kuyrukludur!

## 5.1. İstatistiksel Kavramlar

İstatistik, verilerin toplanması, işlenmesi, analiz edilmesi ve elde edilen sonuçların yorumlanması için yöntemler içeren ve geliştiren bir bilim dalıdır.

Diğer bir deyişle , istatistik bir süreç tanımlamaktadır. Bu süreç olarak istatistik, bir veri seti üzerinde yapılan aşamalı işlemleri ifade etmektedir.

Temelde bir probleme çözüm üretme süreci ve çok yönlü etkinlik olan bilimsel araştırmalarda, araştırmacı, bir takım amaçlı gözlemlere bağlı olarak veriler elde etmekte ve bu verileri kullanarak olası çözüm önerilerini test etmektedir.

Hipotez olarak bilinen bu olası çözüm önerilerinin test edilmesinde kullanılan yöntem ve teknikler, istatistik ya da istatistiksel yöntem olarak ifade edilmektedir.

## 5.1.1. Gözlem 

Gözlem, belli bir özellik hakkında bilgi ya da veri toplamak için yürütülen amaçlı ve iyi tanımlı bir eylemdir.

## 5.1.2. Evren ve Örneklem 

Evren, gözlemlenmesi amaçlanan belli bir özelliğe gözlem birimlerinin tamamını içeren en geniş gözlem kümesi olarak tanımlanır. Evren ana kitle veya popülasyon olarak da tanımlanabilir.

Örneklem, belli bir özelliğin gözlemlendiği evrenin bir alt kümesi olarak tanımlanmaktadır.

### Figür 1: Evren ve Örneklem

![fig](https://github.com/user-attachments/assets/85b2f92d-b4f1-4a0e-9fa0-0d7e7595f7d1)

Yukarıdaki şekilde de görüldüğü gibi evren örneklemi içine almaktadır.

## 5.1.3. Parametre ve İstatistik 

Parametre, evrenden doğrudan elde edilen sayısal değerler ya da kestirimlerdir. Evren değer olarak da ifade edilir. 

İstatistik ise örneklemden elde edilen sayısal değerler ya da kestirimlerdir. Örneklem değer olarak da ifade edilir.

## 5.1.4. İstatistiksel Model 

İstatistiksel model, veriler arasındaki bir ilişki ya da bir matematiksel eşitliktir. Veriye ve ölçümlere dayanarak bir model oluşturulmasıdır. 

Örneğin, boyu fazla olan insanların ağırlıklarının da fazla olduğu gözlemleniyorsa, insanların boy ve ağırlıkları arasındaki ilişki hakkında bir model oluşturulabilir.  Burada model, "insanların boyu ve ağırlıkları arasında pozitif bir ilişki vardır." olarak değerlendirilebilir.  Bu ilişkiyi bir matematiksel ifade şeklinde de belirtebiliriz.
 
Örneğin; a ve b adında 2 katsayı kullanılarak, ağırlık = a x boy + b, şeklinde bir eşitlik oluşturabilir ve bunun için en ideal a ve b değerlerini bulunabilir. Burada ise model direct olarak bu eşitlik olur.

Bir model oluşturduktan sonra o modeli tahminlerde bulunmak için kullanabiliriz. Örneğin, boy ve ağırlık ilişkili modeli kullanarak bir bireyin diğer bir kişiden  daha uzun olması genelde kişilerin boy ve kilosuna göre daha kilolu veya daha zayıf ve kısa gibi yorumlar ileri sürülebilir. Ya da boy ve ağırlık ile ilgili bir matematiksel eşitlik olan modeli kullanarak boyu bilinen bir insanın kilosu tahmin edilebilir.

## 5.1.5. Histogram 

Histogram, bir veri kümesinin frekans dağılımını gösteren grafiktir. Yani bir veri kümesinde belirli aralıklarda kaçar tane verinin bulunduğunu görmemizi sağlar. Aşağıda bir histogram grafiği gösterilmiştir:

### Figür 2: Histogram Grafiği 

![Picture1](https://github.com/user-attachments/assets/080c1663-f5c0-42e1-8cab-8ab5daaeeb30)

Kaynak : https://kunduz.com/tr/konular/istatistiksel-arastirma-sureci/histogram/histogram-nedir/

Bu grafiğe göre x ekseninde kitap sayısını y ekseninde ise kişi sayısını görebilir ve belirli çıkarımlarda bulunulunabilir. Örneğin Okuduğu kitap sayısı 6 ile 11 arasında olan kişi sayısı sekizdir.
## 5.1.6. Değişken ve Sabit 

Durumundan duruma, konumdan konuma, bireyden bireye, zamandan zamana değişmeyen özelliklere “sabit”,diğer tarafta değişen ya da farklılaşan özelliklere “değişken” denmektedir.

Örneğin cinsiyet, yaş, ağırlık, eğitim durumu gibi özellikler bireyden bireye farklılık gösterebilen özelliklerdir. Bu ve benzeri özellikler, amaçlanan bir gözlemde değişken olarak tanımlanır.

## 5.1.6.1. Değişken Türleri
## 5.1.6.1.1. Nitel Değişken – Nicel Değişken 

Kimi değişkenler, sembollerle ya da sözcüklerle ifade edilir. Bu değişkenlere nitel (qualitative) değişkenler denir. Bazız değişkenler ise sayılarla ifade edilir. Bu değişkenlere ise nicel (quantitative) değişkenler denmektedir.

Örnek olarak; cinsiyetin kadın ve erkek olarak değerler alması, okuryazar olma durumu ; okuryazar veya okuryazar değil olarak değerlendirilmesi nitel ve kategorili değişkenler olarak değerlendirilmektedir. Yaş, ağırlık, sıcaklık, aylık gelir gibi sayısal ifadeler alan değişkenler ise nicel değişkenlerdir.

## 5.1.6.1.2. Sürekli Değişken – Süreksiz Değişken

Matematikte süreklilik, iki sayının ortasında her zaman bir üçüncü sayının bulunması durumunu ifade eder. Örneğin; doğal sayılar ve tam sayılar kümeleri, sürekli sayılar değildir. Rasyonel sayılar kümesi ise süreklidir. Cinsiyet, eğitim düzeyi, doğum yeri gibi değişkenler süreklidir. Genellikle nitel değişkenler kesikli, nicel değişkenler ise sürekli değişkenlerdir.

## 5.1.6.1.3. Bağımlı Değişken – Bağımsız Değişken 

İlişkili iki değişkenden biri diğeri aracılığı ile betimlenecek ya da açıklanacak ise açıklanan değişken bağımlı  değişken (dependent variable), bu değişkenle ilişkilendirilen diğer değişken ise bağımsız değişken (independent variable olarak adlandırılmaktadır.
Bir örnekle açıklayacak olursak bir sınıftaki öğrrencilerin yazılı notlarının dağılımı ele alındığında elimizde sadece bir değişken olmaktadır, o da yazılı notlarıdır. 

Fakat bir sınıftaki öğrenci notlarının cinsiyetlere göre dağılımı dikkate alındığında iki değişken ele alınmaktadır. 1. Değişken not, 2. Değişken ise cinsiyet. Notların kendi içerisindeki dağılımı değil, cinsiyete göre dağılımı betimlenecektir. Yani söz konusu ili değişken birbiri ile ilişkilendirilecektir.

Bu durumda ilgilenilen esas değişken olarak not değişkeni bağımlı değişken, notların ilişkilendirildiği cinsiyet değişkeni ise bağımsız değişken olarak sınıflandırılır.

## 5.2. İstatistiksel Dağılımlar

İstatistiksel dağılım, bir verideki ölçülerin nasıl dağıldığını gösterir. Histogram istatistiksel dağılım gösterme yöntemlerinden biridir.Belirli aralıktaki ölçülerin veri üzerinde sayıca dağılımını gösterir. İstatiksel dağılım çeşitlerinden bazıları aşağıdaki gibidir:

## 5.2.1. Normal Dağılım 

Normal dağılım, en çok karşılaşılan dağılım türüdür. Merkezinden yanlara simetrik bir şekilde yayılan bir dağılım türüdür. 3###

### Figür 3: Normal Dağılım Grafiği

![image](https://github.com/user-attachments/assets/6a48ec10-6639-4688-8572-4d55519ea6a4)

Kaynak : https://zinzinzibidi.com/veri_bilimi_ve_veri_analizi/istatistik/normal_dagilim

İnsanlar üzerinde yapılan araştırmalarda boy uzunluğu, zekâ seviyesi gibi değerlerin simetrik bir dağılım sergilediği gözlemlenmiş, normal dağılım bu gündelik bilgilerden türetilmiştir. Örneğin; birçok insanın zekâ seviyesi 85 ve 115 IQ arasında değişmektedir. Dağılım grafiğini oluşturduğumuzda görseldeki gibi bir grafik elde ederiz. 

## 5.2.2. Tekdüze Dağılım

Her aralığa yaklaşık aynı sayıda verinin düştüğü dağılıma tekdüze dağılım denir.

Matematiksel olarak rastgele üretilen sayıların belirli bir düzen içerisinde olması durumudur. Dağılım grafiği aşağıdaki şekilde beklenir:

### Figür 4 : Tekdüze Dağılım Grafiği

![image](https://github.com/user-attachments/assets/4dc767a6-afca-4052-ab7c-764bd8c59bc8)

Kaynak: https://bilgisayarkavramlari.com/2008/12/05/uniform-dagilim-uniform-distribution-yeknesak-tekduze-biteviye/

Yukarıdaki şekilde bir uniform dağılımın grafiği verilmiştir. Buna göre dağılımda yer alan sayı aralığı a ve b sayıları arasında yer almaktadır.

## 5.3. Merkezi Eğilim ve Dağılım Ölçüleri  

Merkezi eğilim ölçüleri bir değişkenin bütün farklı değişkenlerin çevresinde toplandığı merkezi bir değeri gösterir. Dağılım ölçüleri ise değişkenin aldığı değerlerin birbirinden ne kadar farklı olduğunun ölçüsüdür. En sık kullanılan merkezi eğilim ölçüleri; aritmetik ortalama, tepe değer, ortanca, çeyrekler ve geometrik ortalamadır. En sık kullanılan dağılım ölçüleri ise; değişim genişliği, çeyrek sapma, varyans, standard sapma, standart hata ve değişim katsayısıdır. 

## 5.3.1. Merkezi Eğilim Ölçüleri

## 5.3.1.1. Aritmetik Ortalama 

Aritmetik ortalama en çok kullanılan merkezi eğilim ölçüsüdür. Birimlerin belirli bir değişken bakımından aldıkları değerlerin toplamının birim sayısına bölümü olarak tanımlanır. 

Aritmetik ortalama hem kitle hem de örneklem için hesaplanır.

μ:Kitleye ilişkin aritmetik ortalama
x ̅ ∶Örnekleme ilişkin aritmetik ortalama 

## 5.3.1.1.1. Aritmetik Ortalamanın Özellikleri 

- Bir veri seti için sadece bir aritmetik ortalama vardır. 
- Nicel verilere uygulanabilir.
- Birim değerinde meydana gelen değişim çok küçük olsa bile aritmetik ortalamayı etkiler.
-  Aritmetik ortalama ile birim değerleri arasındaki farkların toplamı sıfırdır.

![image](https://github.com/user-attachments/assets/ce936a02-7064-4804-87b7-4a8380e47f88)

Aritmetik ortalama ile birim değerleri arasındaki farkların kareleri toplamı minimum bir değerdir.

Aritmetik ortalama aşağıdaki formül ile hesaplanmaktadır. 

Formül : 

![image](https://github.com/user-attachments/assets/25e58fcd-7528-4d04-a30e-060a4712e0d8)

Aritmetik ortalama gelir analizi, borsa analizleri gibi alanlarda kullanılabilmektedir.

Bir örnekle aritmetik ortalamayı açıklamak gerekirse:

Örnek:  1’den 120’ye kadar olan sayıların aritmetik ortalamasını bulunuz. 

Çözüm: 

![image](https://github.com/user-attachments/assets/79dbff56-fe11-432b-881f-e8929c217267)

## 5.3.1.1.2. Python Kodu İle Aritmetik Ortalama Hesaplama

```
import numpy as np 
data =[10, 20, 30, 40, 50] 
mean = np.mean(data)
print ("Aritmetik Ortalama:", mean)

```

## 5.3.1.2. Tepe Değer (Mod)

Bir veri grubunda en çok tekrarlanan değere tepe değer(mod) denir. Tepe değerin hesaplanmasında birimlerin küçükten büyüğe sıralanması gerekmese de işlemin kolaylığı açısından tepe değerin daha rahat bulunmasını sağlar.

## 5.3.1.2.1. Tepe Değerin Özellikleri

- Denek sayısı az olduğunda tepe değer güvenilir bir ölçü değildir. 
- Bazı örneklemlerde bir tepe değer yerine iki ya da daha çok tepe değer olabilir. Bu durumda ya tepe değerini hesaplamaktan vazgeçilir ya da frekans tablosu tek tepe değerli bir dağılım olacak şekilde yeniden düzenlenir.
- Tepe değer hesaplanırken birimlerin tümü işleme katılmadığı için uç değerlerden etkilenmez.
- Nicel ve nitel verilerin her iki türü içinde uygundur.
- Eğrisi J, ters J ve U şeklinde olan veriler için tepe değer kullanılmaz.

Perakende sektörü ve talep aanalizi mod kavramına örnek olarak gösterilebilmektedir.

Tepe değeri bir örnekle inceleyelim.

Örnek : Bir grup öğrencinin ağırlıklarına ilişkin veriler sırasıyla şöyledir.
56, 57, 57, 58, 69, 69, 69, 80, 81, 82. Öğrencilerin ağırlıklarına ilişkin tepe değeri hesaplayınız. 

Çözüm : 

Yukarıdaki veri grubunda en çok tekrarlanan değer 69 olduğundan TD = 69’dur.

### 5.3.1.2.2. Python Kodu İle Mod Hesaplama 

```
from scipy import stats
mode = stats.mode(data)
print ("Mod:",mode.mode[0])

```
## 5.3.1.3. Ortanca (Medyan)

Bir veri grubundaki değerlerin küçükten büyüğe sıralandığında tam ortaya düşen değer ortanca değerdir. 

Kitledeki birimlerin sayısı çok fazla ise verilerin özetlenmesinde merkezi eğilim ölçüsü olarak ortanca kullanılabilir.

Konut fiyatları ve maaş analizleri bu kavram için örnek olarak gösterilebilmektedir.

Örnek : Bir bulaşıcı hastalığın kuluçka dönemi gün olarak aşağıdaki gibi gözlenmiştir.

5, 6, 5, 3, 7, 9, 6, 4, 8. Ortanca değeri bulunuz.

Çözüm :

Veri sayısı n = 9 tek olduğu için veriler sıralandığında ortaya düşen değer ortanca olacaktır.

![image](https://github.com/user-attachments/assets/6a1d3c1b-8276-43ec-ad3f-4c2cf9957466)

## 5.3.1.3.1. Python Kodu İle Medyan Hesaplama 

```
median = np.median (data)
print("Medyan:", median)

```
## 5.3.1.4. Aritmetik Ortalama, Tepe Değer ve Ortanca Arasındaki İlişki 

Aritmetik ortalama, ortanca ve tepe değer arasındaki ilişki; verilerin dağılımının çarpıklığı hakkında bilgi verir.

### Figür 5: Aritmetik Ortalama, Tepe Değer ve Ortanca

![image](https://github.com/user-attachments/assets/d470c810-cda2-4180-9891-fa5e61ff08b6)

## 5.3.1.5. Çeyreklikler 

Küçükten büyüğe doğru sıralanmış verileri dört eşit parçaya bölen değerlere çeyrek değerler denir. Birinci çeyreklik (Q1), veriler küçükten büyüğe sıralandığında verilerin %25’ini sağında %75’ini solunda bırakan değerlerdir. İkinci çeyreklik ortancaya denk gelmektedir. Üçüncü çeyrek değer(Q3), veriler küçükten büyüğe sıralandığında verilerin %75’ini sağında, %25’ini solunda bırakan değerdir. Yani sıralı verilerde, ortancadan küçük olan değerin ortancası birinci çeyrek değer, ortancadan büyük olan verilerin ortancası üçüncü çeyrek değerdir.

Bunu bir örnek ile açıklayalım.

Örnek : İlaçla tedavi edilen 8 hastanın iyileşme süreleri gün olarak aşağıda verilmiştir. Çeyrek değerleri hesaplayınız.

  	30, 20, 24, 40, 65, 70,10,62

Çözüm :

![image](https://github.com/user-attachments/assets/ef97db2c-d23f-446a-a8da-7ec2a80bb4b2)

## 5.3.1.6. Geometrik Ortalama 

Geometrik ortalama, gözlem sonuçları bir önceki gözlem sonuçlarına bağlı olarak değişiyorsa ve bu değişimin hızının belirlenmesi gerekiyorsa kullanılmaktadır.

Formül

![image](https://github.com/user-attachments/assets/473ae117-c977-4ed5-baf7-47757e810257)

## 5.3.1.6.1. Geometrik Ortalama Özellikleri 

-	Herhangi bir veri sıfır veya negatif değerli ise geometrik ortalama hesaplanamaz.
-	Uç değerlerden aritmetik ortalama kadar etkilenmez.
-	Aritmetik ortalamadan küçüktür.
-	Gözlem sonuçlarının geometrik ortalamaya oranlarının çarpımları 1’dir.

Geometrik ortalamayı bir örnek ile açıklayalım.

Örnek : Aşağıdaki verilerin geometrik ortalamasını hesaplayınız.

4,6,5,8,7

Çözüm :

![image](https://github.com/user-attachments/assets/a63eddb8-13b3-4192-b9ce-4c1ac633a926)

## 5.3.2. Merkezi Dağılım Ölçüleri

## 5.3.2.1. Değişim Genişliği

Bir veri grubunda en büyük değer ile en küçük değer arasındaki farka değişim genişliği denir. R ile gösterilmektedir.

Formül :

R = En Büyük Değer – En Küçük Değer

Örnek : Aşağıdaki veriler için değişim genişliğini hesaplayınız.

30, 12, 15, 22, 40, 55, 20, 58, 25, 60, 23, 72

Çözüm : 

R = 72-12=60

## 5.3.2.2. Çeyrek Sapma 

Ortalama yerine ortanca kullanıldığında ya da veri setinde aşırı uç değerler bulunduğunda değişim genişliği yerine çeyrek sapma kullanılmaktadır.

Formül:

![image](https://github.com/user-attachments/assets/b7fc45de-aa6e-4d30-a60b-747de5bc75ae)

Çeyrek sapmayı bir örnek ile açıklayalım.

Örnek : İlaçla tedavi edilen 8 hastanın iyileşme süreleri gün olarak aşağıda verilmiştir. Çeyrek sapma değerini hesaplayınız.

30, 20, 24, 40, 65, 70, 10, 62

Çözüm : 

![image](https://github.com/user-attachments/assets/71e7f4fd-dc23-406d-9d6d-dd1e7d47698f)

## 5.3.2.3. Varyans ve Standard Sapma 

Varyans, birim değerlerinin ortalamadan sapmalarının kareler toplamının birim sayısına bölünmesi ile elde edilir.

Varyans gözlem sonuçlarının aritmetik ortalamadan ne ölçüde farklı olabileceğini ortaya koyan bir dağılım ölçüsüdür. 

Kitle varyansı ![image](https://github.com/user-attachments/assets/629cad79-5715-4898-b8ec-10507d55a191), örneklem varyansı ![image](https://github.com/user-attachments/assets/9f228fed-1492-4d60-9fab-a2ff34c8fcb1) ile ifade edilmektedir.

Standart sapma varyansın kareköküdür. Kitle standart sapması, örneklem standart sapması s ile gösterilir.

![image](https://github.com/user-attachments/assets/4e400f58-aa06-4c63-aa0e-7971dbd8d5d6)

Bunu bir örnekle açıklayalım. 

Örnek : 10, 15, 22, 26, 31, 40 verilerinin varyans ve standart sapması nedir?

Çözüm : 

![image](https://github.com/user-attachments/assets/e5bd0ee1-2768-4549-867a-90485296b15e)

## 5.3.2.3.1. Varyans ve Standart Sapmanın Python Kodu İle Hesaplanması

```
variance = np.var(data, ddof=1) # ddof=1, örneklem varyansı için 
std_dev = np.std(data, ddof=1)
print("Varyans:", variance)
print("Standart Sapma:", std_dev)

```
## 5.3.2.4. Standart Hata

Örneklem ortalamalarının oluşturduğu dağılımın standart sapması örneklem ortalamalarından her birinin standart hatası sayılır.

Formül :

![image](https://github.com/user-attachments/assets/9147f451-7b29-4228-9940-ecc43fdaef80)

Örnek : Yukarıda verilen örneğin standart hatasınınbulunuz. 

Çözüm :

![image](https://github.com/user-attachments/assets/078e3318-db82-485c-9d4f-9a847923da3f)

## 5.3.2.5. Değişim Katsayısı 

Sadece, kitle varyansına bakılarak iki kitleden birinin diğerine göre daha homojen birimlerden oluştuğu söylenemez. Bunu söyleyebilmek için iki varyansın da aynı ölçekte olması gerekir. Örneğin birinci değişken uzunluk birimi, ikinci değişken ağırlık birimi ile ölçülmüş ise karşılaştırma yapılamayacağı açıktır. Bu gibi durumlarda değişim katsayısı olarak tanımlanan ve standart sapmanın ortalamaya bölümü olarak hesaplanan değişkenlik ölçüsü kullanılır.

Formül :

![image](https://github.com/user-attachments/assets/4db68c08-1552-4b32-8abc-439d9f294d3b)

Bunu bir örnekle açıklayalım.

Örnek : İlaçla tedavi edilen 7 hastanın ve ameliyatla tedavi edilen 9 hastanın iyileşme süreleri aşağıda gün olarak verilmiştir. İyileşme süresi bakımından ilaçla tedavi edilenler mi yoksa ameliyatla tedavi edilenler mi daha homojendir?

| İlaçla (xi):       | 10 | 20 | 22 | 34 | 18 | 22 | 34 |    |
|---------------------|----|----|----|----|----|----|----|----|
| Ameliyatla (yi):   | 30 | 40 | 50 | 52 | 40 | 52 | 48 | 34 | 32 |



Çözüm : 

![image](https://github.com/user-attachments/assets/a19bc230-cf33-4c6c-85ca-2238ff05e2f0)

## 5.3.2.6. Çarpıklık (Skewness) ve Basıklık (Kurtosis)

Çarpıklık, dağılımın simetrik olup olmadığını gösterir.

Basıklık, dağılımın sivri ya da yayvan olup olmadığını ifade eder.

Dağılımın simetrisini ve uç değerlerini ölçer.

## 5.3.2.6.1. Python İle Çarpıklık Hesaplaması

```
from scipy.stats import skew, kurtosis
skewness = skew(data)
kurt = kurtosis (data)
print("Çarpıklık:", skewness)
print("Basıklık", kurt)

```

## 5.3.2.7. IQR (Interquartile Range) ve Boxplot Yorumu

Aykırı değerleri belirlemekte kullanılır.

## 5.3.2.7.1. Python İle IQR Hesaplaması

```

q1 = np.percentile(data, 25)
q3 = np.percentile(data, 75)
iqr = q3 - q1
print("IQR:", iqr)

```
## 5.4. Olasılık, Bayes Teoremi  

## 5.4.1. Olasılık

Olasılık, bir olayın sonucunda ortaya çıkabilecek sonuçların ihtimallerini gösteren bir ölçüdür. "p" sembolü ile gösterilir.

Örnek Uzay (S), Olasılık Fonksiyonu P(A) gibi temel kavramlar içerir.

Olasılık, 0 ile 1 arasında olur. Bir sonucun olasılığı 0 ise görülmesi imkansız, 1 ise görülmesi kesindir. 

Örnek; bir madeni para havaya atıldığında 2 sonuç ortaya çıkabilir, yazı ya da tura. Eğer para normal bir para ise yazı çıkma olasılığı 0.5 yani %50, tura çıkma olasılığı da 0.5 yani %50'dir. Hem yazı hem de tura gelme olasılığı 0 yani %0'dır çünkü sonuç ya yazı ya da tura olabilir. 

Olasılık, p(sonuç) olarak gösterilir. 

Örneğin; para atıldığında yazı gelme olasılığı "p(yazı)" şeklinde gösterilmektedir.

## 5.4.1.1. Olasılık Teorisine Örnek Python Kodu

```
from math import factorial

def kombinasyon(n, r):
    return factorial(n) // (factorial(r)*factorial(n-r))

def permütasyon(n, r):
    return factorial(n) // (factorial(n-r)

print ("Kombinasyon(5,2):", kombinasyon(5,2))
print("Permütasyon(5,2):", permutasyon(5,2))

```

## 5.4.1.2. Koşullu Olasılık

Koşullu olasılık, bir koşulun gerçekleştiği bilindikten sonra başka bir koşulun gerçekleşme olasılığıdır.

Örneğin, 6 yüzlü bir zar atıldığında her bir sayının gelme olasılığı 1/6'dır. Çünkü gelebilecek sayılar 6 tanedir (1, 2, 3, 4, 5, 6) ve her bir sayının gelme olasılığı eşittir.Diyelim ki zarın bir gelme olasılığı, p(1) = 1/6 ya da zarın iki gelme olasılığı p(2) = 1/6.

Koşullu olasılık p(sonuç|koşul) olarak gösterilir. Örneğin, gelen sayının çift olduğu bilindiğinde 2 gelme olasılığı yani p(2|çift) = 1/3'tür.

![image](https://github.com/user-attachments/assets/3640e82e-e6dd-4441-af0a-77eecad55cf1)

## 5.4.1.3. Permütasyon ve Kombinasyon

Permütasyon da sıra önemlidir.

Formül:

![image](https://github.com/user-attachments/assets/cd65365e-11a8-4eaf-a6f0-2301b8df6a41)

Kombinasyonda sıra önemli değildir.

Formül :

![image](https://github.com/user-attachments/assets/bdb037be-e8aa-439e-ac39-3bcbb31dc423)

## 5.4.2. Bayes Teoremi

Bayes Teoremi, koşullu olasılıklarla türetilmiş bir ifadedir. Kendisi bilinmeyen ancak tersi bilinen bir koşullu olasılıktan kendisine ulaşmamızı sağlar.Ön bilgiye dayanarak olasılığı günceller.

Formül :

![image](https://github.com/user-attachments/assets/7c85319b-0827-44b4-b5fa-1280edd197a5)

Bayes Teoremi, bir olayın olasılığını geçmişteki bilgiler veya başka olayların sonuçlarına dayanarak hesaplamamıza yarayan bir yöntemdir. Kısaca, yeni bir bilgi geldiğinde, o bilgiye dayanarak bir olayın ne kadar olası olduğunu güncellemek için kullanılır.

Bayes, şu soruyu cevaplamaya yardımcı olur: "Bir şeyin doğru olma olasılığı, elimdeki yeni bilgilere göre nasıl değişir?"

## 5.4.2.1. Python Kodu İle Bayes Teoremi Hesaplama 

```

def bayes_teoremi(prior, likelihood, marginal):
    return (likelihood * prior) / marginal

posterior = bayes_teoremi(0.5, 0.8, 0.6)
print("Bayes Olasılığı:", posterior)

```
## 5.4.2.2. Öncel ve Artçıl Olasılıklar:

•	Öncel olasılık: İlk tahminler.
•	Artçıl olasılık: Yeni bilgilerle güncellenmiş tahminler.

## 5.4.2.3. Gerçek Dünya Uygulamaları:

•	Hastalık teşhisinde kullanılır.
•	Spam e-posta tespitinde uygulanır.

## 5.5. Hipotez 

Hipotez, bir araştırmadan önce yapılan tahmin, ileri sürülen iddiadır. 

Örneğin, bir madeni para atıldığında %50 ihtimalle tura ve %50 ihtimalle yazı gelip gelmediğinin araştırılması isteniyorsa hipotez "madeni para atıldığında %50 ihtimalle tura ve %50 ihtimalle yazı gelir." olabilir. Ve bu hipotezin tersi, yani "madeni para atıldığında %50 ihtimalle tura ve %50 ihtimalle yazı gelmez." ifadesi de bir hipotezdir.

## 5.5.1 Hipotez Testleri  

Hipotez testi; yapılan tahminin yani hipotezin doğru olup olmadığının test edilmesidir. Bir hipotez testinde iki tane birbirine zıt olan hipotez bulunur. Bu hipotezlerden biri reddedilirse diğeri doğru kabul edilir.

## 5.5.1.1. Sıfır Hipotezi ve Alternatif Hipotez

Sıfır hipotezi (null hipotez), test edilen iki grubun arasındaki farkın önemli olmadığını savunur.

Örneğin, A sınıfı ve B sınıfı adında iki sınıf olduğunu düşünelim. Bu sınıflardaki öğrencilerin not ortalamalarının farklı olup olmadığını test etmek isteyelim. Bu durumda sıfır hipotezi "A sınıfının ve B sınıfının not ortalamalarının arasında bir fark yoktur." olur. Alternatif hipotez ise sıfır hipotezinin tersidir. Yani bu durumda alternatif hipotez, "A sınıfının ve B sınıfının not ortalamalarının arasında fark vardır." olur.

A sınıfının ortalaması 60, B sınıfının ortalaması 80 ise arada fark olduğu açıktır. Bu yüzden sıfır hipotezi reddedilir ve alternatif hipotez kabul edilir. Ancak A sınıfının ortalaması 77, B sınıfının ortalaması 78 ise arada pek fark yoktur ve bu fark şansa bağlı olarak kabul edilir. Bu sıfır hipotezi reddedilemez ve kabul edilir.

## 5.5.1.2. Hipotez Testi Sınamalarında Dikkat Edilmesi Gereken Değerler 

## 5.5.1.2.1. Parametrik ve Parametrik Olmayan Testler

### Tablo 1: Kullanılan Test Teknikleri

| Test          | Tanım                                              | Kullanım Alanı         |
|-----------------|---------------------------------------------------|------------------------|
| **T-Testi**  | İki grup arasındaki ortalama farklarını karşılaştırır.   | Reklam Dönüşüm Oranları  |
| **ANOVA** | Üç veya daha fazla grup arasındaki farkları analiz eder. | Tıbbi Araştırmalar   |
| **Mann-Whitney U Test**  | İki bağımsız grup için medyan farklarını inceler.   | Küçük veri setlerinde analiz.  |

## 5.5.1.2.2. Örnek Python Kodu

```
import scipy.stats as stats

group1 = [23, 45, 56, 67, 89]
group2 = [12, 43, 55, 70, 80]

stat, p = stats.ttest_ind(group1, group2)
print("p-değeri:", p)

```

## 5.5.1.2.3. Parametrik Testler 

## 5.5.1.2.3.1. Tek Örneklem T-Test

Bir grup ortalamasının belirli bir değere eşit olup olmadığını test eder.

## 5.5.1.2.3.2. Bağımsız İki Örneklem T-Test

İki grubun ortalamalarını karşılaştırır.

## 5.5.1.2.3.3. T-Testin Python Koduyla Hesaplanması

```
from scipy.stats import ttest_1samp

data = [10, 20, 30, 40, 50]

t_stat, p_value = ttest_1samp(data,25)

print ("t-istatistiği:",t_stat)
print("p_değeri:", p_value)

```

## 5.5.1.2.4. p-Değeri

P-değeri, 0 ile 1 arasında olan ve bir hipotezin güvenilir ve doğru olup olmadığını ölçmemize yardım eden bir sayıdır. Hesapladığımız p-değeri ne kadar küçük çıkarsa iki grup arasında fark olduğunu o kadar güvenli bir şekilde söyleyebilir ve sıfır hipotezini reddedebiliriz.

Örneğin, A ve B sınıfının not ortalamalarını karşılaştırdığımız hipotezlerimizi hatırlayalım. Sıfır hipotezi, ortalamaları arasında fark yoktur yani birbirlerine çok yakınlardır diyordu. Alternatif hipotez ise fark vardır diyordu.

Bu hipotezlerin hangisinin doğru olduğunu bulmak için öncelikle bir p-değeri sınırı belirlenir. Genellikle bu sınır 0.05 yani %5 olarak belirlenir. 

Hesaplanan p-değeri bu sayıdan küçük çıkarsa ancak o zaman sıfır hipotezi reddedilebilir. Sonra, ortalamalar hesaplanır. Bundan sonra p-değeri hesaplanır ve sıfır hipotezinin reddedilip edilemeyeceğine bakılır. P-değeri sınır sayıdan küçük ise sıfır hipotezi reddedilir ve bu gruplar arasında fark vardır denilir. Ancak p-değeri sınır sayıdan büyük ise sıfır hipotezi reddedilemez ve bu gruplar arasında fark yoktur, benzerlerdir denilir.

## 5.5.1.2.5. Kovaryans

Kovaryans, iki veri kümesinin birbiriyle olan ilişkisini anlamamıza yarayan bir ölçümdür.
 
Kovaryans hesaplamadan önce iki veri kümesinin de ortalaması hesaplanır. Kovaryans, iki veri kümesindeki her bir verinin ortalamaları ile olan farklarının çarpımının toplanması ve bu sayının toplam veri sayısına bölünmesi ile hesaplanır. 

Formül :

![image](https://github.com/user-attachments/assets/880a0ae3-c80f-4ef5-8e8b-2caf91ad00b4)

Bu da bize aralarındaki ilişki ile ilgili bilgi verir. Kovaryans negatif ise ilişkinin de negatif , pozitif ise ilişkinin de pozitif , sıfıra yakın ise bir ilişkinin olmadığını söyler.

## 5.5.1.2.6. Korelasyon 

Korelasyon da kovaryans gibi iki veri kümesinin birbiriyle olan ilişkisini gösteren bir ölçümdür. Ancak korelasyon, kovaryans gibi sadece ilişkinin pozitif mi negatif mi olduğunu göstermez, ilişkinin ne kadar güçlü olduğunu da gösterir. Korelasyon her zaman -1 ve 1 sayıları arasında olduğu için ilişkinin ne kadar güçlü olduğunu kolayca anlayabiliriz ve farklı ilişkileri karşılaştırabiliriz. 

Korelasyon 1'e veya -1'e ne kadar yakınsa o kadar güçlüdür, 0'a yaklaştığında ise zayıflar. Korelasyon pozitifse ilişki pozitif, negatifse ilişki negatiftir. 

Korelasyon, iki veri kümesinin kovaryansının, varyanslarının çarpımına bölümüdür. r sembolü ile gösterilir. Formül olarak aşağıda gösterilmiştir:

Formül : 

![image](https://github.com/user-attachments/assets/e766d12d-61fc-4439-829d-e843d5e1a3a1)

## 5.6.  Regresyon Modelleri ve Tahminleme 

Regresyon geçmiş dataya bakıp, tarihsel tahminlerde bulunup yorumlama ve sayısal tahminleme yapar.

Veri bilimi de regresyona örnek olarak gösterilebilmektedir. Veriye düzgün çizgiler çizdirebilmek veri biliminin tanımıdır.

Algoritmaları :
•	Lineer Regresyon
•	Lasso/Ridge Regresyon
•	Polinomsal Regresyon

## 5.6.1. Regresyon Metrikleri: 

Ortalama Mutlak Hata (MAE): Tahmin edilen ve gerçek değerler arasındaki mutlak farkların ortalaması. 

Ortalama Karesel Hata (MSE): Tahmin edilen ve gerçek değerler arasındaki karesel farkların ortalaması. 

Ortalama Karesel Hatanın Kökü (RMSE): MAE'den daha büyük hatalara duyarlı olan ortalama karesel hatanın kareköküdür. 

R-kare: Bağımlı değişkendeki varyansın bağımsız değişkenlerden tahmin edilebilen oranıdır ve 0 ile 1 arasında değişir.

Regresyon Örnekleri :
•	Bir evin fiyatını tahmin etmek.
•	Hisse senedi fiyatlarını tahmin etmek.

## 5.6.2. Doğrusal Regresyon (Linear Regression)  
Lineer regresyon bir yapay zeka modelidir.

Lineer regresyonda 2 boyutlu bir uzayda 2 noktalı bir çizgi mevcuttur. Çizgi 2 boyutlu düzlemi/uzayı bölmektedir. Bu çizgi elde edilen gözlemler sayesinde çizilir ve her gözlem birer nokta ile gösterilir. Çizginin üzerinde veya çizgiye en yakın gözlem en doğru gözlem olmakla birlikte, gözlemlerin çizgiye olan uzaklıkları ise hata terimini(residual) ortaya koymaktadır.

Lineer regresyona ne soruyoruz, bize ne veriyor?

Herhangi bir şeyin her iki yönünü de bilmezsek tek perspektiften bakarsak dümdüz tek boyutlu bir doğrudur.

Bir veya daha fazla bağımsız değişken (özellik) ile bir bağımlı değişken (tahmin edilmek istenen değer) arasındaki doğrusal ilişkiyi modellemektedir.

Bir bağımsız değişken ile bir bağımlı değişken arasındaki ilişkiyi modellendirir.


### Tablo 2 : Yöntem ve Model Kullanımı 

| Kavram           | Tanım                                              | Kullanım Alanı         |
|-----------------|---------------------------------------------------|------------------------|
| **OLS Yöntemi**  | En küçük kareler yöntemiyle hata minimizasyonu.   | Finansal tahminleme    |
| **Doğrusal Model** | Bağımsız ve bağımlı değişken arasındaki ilişkiyi açıklar. | Konut fiyat tahmini    |


Hataların karelerinin toplamını minimize eder. Model Varsayımları ve Diagnostik Testler

Lineerlik, bağımsızlık, normal dağılım varsayımları test edilir.

Bir makine öğrenmesi modeli, matematiksel formülden ve o formülde ki parametrelerden oluşur.

Formül:

y = a + bx

𝑌 : Tahmin edilen değer (bağımlı değişken). 

𝑎 : 𝑌 eksenini kestiği nokta, yani 𝑋=0 olduğunda 𝑌 ’nin aldığı değer.

𝑏 : Doğrunun eğimi, yani 𝑋 ’teki bir birimlik değişikliğin 𝑌 ’yi ne kadar değiştirdiğini gösterir. 

𝑋 : Bağımsız değişken.

Lineer regresyonda verinin mantıklı bir dağılım gösterdiğini varsayarsak, çizginin değişimini doğru hesaplarsak, y'yi doğru tahmin edebiliriz.

## 5.6.2.1. Lineer Regresyonun Kilit Noktaları

1.	Bağımsız ve Bağımlı Değişkenler: Lineer regresyon, bir bağımlı değişkenin bir veya daha fazla bağımsız değişkenle olan ilişkisinin modellenmesini amaçlar.
2.	Modelin Eğitilmesi: Modelin doğru sonuçlar verebilmesi için, doğru eğitim verisiyle eğitilmesi gerekir. Bu süreçte hata terimleri (residuals) minimize edilir.
3.	Katsayılar: Modeldeki katsayılar (coefficients), bağımsız değişkenlerin etkisini gösterir.
4.	R² (R-Kare) Değeri: Modelin başarısını ölçmek için kullanılan bir değerdir. 0 ile 1 arasında bir değere sahip olup, modelin veriye ne kadar uyduğunu gösterir.
5.	Mean Squared Error (MSE): Modelin ne kadar iyi performans gösterdiğini ölçmek için kullanılan bir hata fonksiyonudur.

## 5.6.2.2. Doğrusal Regresyonun Python Koduyla Hesaplanması

```
from sklearn.linear_model import LinearRegression
import numpy as np 

x = np.array([1, 2, 3, 4, 5]).reshape(-1, 1)
y = np.array([2, 4, 6, 8, 10])

model = LinearRegression()
model.fit(X, y)
print("Katsayı:", model.coef_)
print("Sabit Terim:", model.intercept_)

```

## 5.6.3. Çoklu Regresyon 
 
Birden fazla bağımsız değişkenin etkisini modellemek için kullanılır.

Örnek: Ev fiyatı tahmini yaparken, alan, oda sayısı, yaş gibi birden fazla faktör göz önünde bulundurulur.

## 5.6.3.1. Çoklu Regresyon Denklem Yapısı

Formül :

![image](https://github.com/user-attachments/assets/b36643ae-ff3e-4385-b912-604ab294c21b)

## 5.6.3.2. Değişken Seçimi

Forward, Backward, LASSO, Ridge yöntemleri kullanılır. 

## 5.6.3.3. Multicollinearity Problemi

VIF (Variance Inflation Factor) ile ölçülür.

## 5.6.4. Polinom Regresyon 

Bir bağımlı ve birden fazla bağımsız değişken arasında polinomal bir artış söz konusu ise bu algoritmayı kullanırız.

Polinom Regresyon Formülü: Y = a + bX + cX²

## 5.6.5. Karar Ağacı Regresyonu

Karar Ağaçları Algoritmaları hem sınıflandırma da hem de regresyonda kullanılır. Regresyon için kullanılan algoritmayı şöyle açıklayabiliriz; Bağımsız değişkenleri bilgi kazancına göre aralıklara ayırır. Tahmin esnasında bu aralıktan bir değer sorulduğunda cevap olarak bu aralıktaki (eğitim esnasında öğrendiği) ortalamayı verir. Belli aralıklarda istenilen değerler için aynı sonuçları ürettiğinden kesikli bir modeldir.

## 5.6.6.  Ridge Regresyon (L2 Regülasyonlu)

Aşırı öğrenmeyi (overfitting) önlemek için L2 regülasyonu eklenir.

Regresyon katsayılarının büyüklüklerini sınırlandırarak daha genel bir model oluşturur.

Girdi değişkenleri arasında çoklu doğrusallık ve aşırı uyumun varlığı, modelde yüksek varyansa ve düşük performansa yol açabilir. Lasso Regresyonu ve Ridge Regresyonu gibi düzenleme teknikleri burada devreye girer. Bu yöntemler, doğrusal regresyon modeline bir ceza terimi ekleyerek aşırı uyumu önlemeye ve model doğruluğunu artırmaya yardımcı olur. .Lasso Regresyonu; doğrusal regresyon modeline bir L1 cezası ekleyen doğrusal bir regresyon yöntemidir. L1 ceza terimi, katsayıların mutlak değerlerinin bir düzenleme parametresiyle (lambda) çarpılmasıyla elde edilen toplamdır. Bu düzenleme parametresi, ceza teriminin büyüklüğünü ve dolayısıyla katsayıların büzülmesini kontrol etmeye yardımcı olur. .Ridge Regresyonu; doğrusal regresyon modeline bir L2 cezası ekleyen başka bir doğrusal regresyon yöntemidir. L2 ceza terimi, katsayıların kare değerlerinin toplamının bir düzenleme parametresiyle (lambda) çarpılmasıyla oluşur. Lasso Regresyonuna benzer şekilde, düzenleme parametresi ceza teriminin büyüklüğünü ve katsayıların küçülmesini kontrol etmeyi sağlar.

Lasso Regresyonu'nun aksine, Ridge Regresyonu hiçbir katsayıyı sıfıra ayarlamadığı için özellik seçimi yapmaz. Bunun yerine, daha az önemli özelliklerin katsayılarını sıfıra doğru küçültür, böylece aşırı uyumu önler ve modelin karmaşıklığını azaltır. Ridge Regresyonu, özellikle girdi değişkenleri arasındaki çoklu doğrusallık ile uğraşırken faydalıdır, çünkü ilişkili değişkenlerin etkisini model boyunca eşit şekilde dağıtabilir. Ancak, özellik seçimi kritik olduğunda Ridge Regresyonu en iyi seçenek olmayabilir, çünkü modelden hiçbir özelliği ortadan kaldırmaz.

## 5.6.6.1. Amaç Fonksiyonu:

![image](https://github.com/user-attachments/assets/013528ec-6d3d-44c6-a133-07ac0484d56a)

## 5.6.7. Logaritmik ve Üssel Büyüme Modelleri  

Lineer regresyonda veriler sonsuza gidebilmeli eğer veriler sonsuza gitmezse logaritmik regresyondur.

Log(x) dönüşümü, varyansı azaltmak için kullanılır. 

## 5.6.8. Üssel Büyüme ve Azalış Modelleri: 

Formül: 
![image](https://github.com/user-attachments/assets/73f82737-f6eb-4606-8f5e-b3a97c7a6c2f)

## 5.6.8.1. Gerçek Dünya Uygulamaları:

Finans, biyoloji, ekonomi gibi alanlarda kullanılır.

## 5.6.9. Lojistik Regresyon  

Lojistik regresyonun, lineer regresyon ile arasındaki en büyük farkı iki sınıfı birbirinden ayıracak çizgiyi nasıl uyguladığıdır (fit). Lineer regresyon, optimum çizgiyi çizmek için “En Küçük Kareler Yöntemi” (Least Squares) kullanırken, lojistik regresyon “Maksimum Olabilirlik” (Maximum Likelihood) kullanır.

Bir sınıflandırma algoritmasıdır. Verilerin belirli bir sınıfa ait olup olmadığını tahmin eder.

Bu denetlenen öğrenme algoritması, sorulara "evet/hayır" yanıtları gibi kategorik yanıt değişkenleri için tahminlerde bulunur. Spam sınıflandırma ve üretim hattında kalite kontrolü gibi uygulamalar için kullanılabilir.

Lojistik regresyon, sınıflandırma yapmak için Sigmoid (Lojistik) Fonksiyonu kullanır. Sigmoid fonksiyonu “S” şeklinde bir eğridir.

Formül : 

![image](https://github.com/user-attachments/assets/1c9f5e23-4d33-49ad-b86e-4d7cb72d500d)

•	P(y=1): Bir olayın meydana gelme olasılığı
•	e: Euler sayısı (yaklaşık 2.718)
•	z: Lineer regresyondan gelen değer

Örnek: 

Web sitesi ziyaretçinizin alışveriş sepetindeki ödeme düğmesine tıklayıp tıklamayacağını tahmin etmek istediğinizi varsayalım. Lojistik regresyon analizi, web sitesinde harcanan zaman ve sepetteki ürün sayısı gibi geçmiş ziyaretçi davranışlarına bakar. Geçmişte, ziyaretçiler sitede beş dakikadan fazla zaman geçirdiyse ve sepete üçten fazla ürün eklediyse ödeme düğmesine tıkladıklarını belirler. Lojistik regresyon işlevi bu bilgiyi kullanarak daha sonra yeni bir web sitesi ziyaretçisinin davranışını tahmin edebilir.

## 5.6.9.1. Lojistik Regresyonun Temelleri:

•	Sigmoid fonksiyonu kullanarak 0 ve 1 arasında değerler tahmin eder. 

Formül :

![image](https://github.com/user-attachments/assets/f547d490-c3d8-4056-a624-64ff4a7c2b49)

Odds Oranı ve Log-Odds Yorumu:

•	Bir olayın gerçekleşme ihtimali oranı olarak hesaplanır. 

ROC Eğrisi ve AUC Değerlendirmesi:

•	Modelin sınıflandırma başarısını ölçmek için kullanılır.

Lojistik regresyon, sınıflandırma problemlerinde kullanılır.

| **Kavram**  | **Tanım**   | Kullanım Alanı   |
|-------------|-------------|------------------|
| **Odds Oranı** |Olayın olasılığı hesaplanır.  | Müşteri terk analizi.|
| **ROC Eğrisi** |Model başarısını ölçer.  | Hastalık teşhisi.|

## 5.6.9.2. Lojistik Regresyonun Python Kodu İle Hesaplanması

```
from sklearn.linear_model import LogisticRegression
import numpy as np

x = np.array([[2], [3], [5], [7], [9]])
y = np.array([0, 0, 1, 1, 1])

model = LogisticRegression()
model.fit(X, y)

print("Tahmin:", model.predict([[4]]))

```

## 5.7. Değerlendirme Soruları 

1. İstatistik nedir ve temel aşamaları nelerdir?
2. Parametre ve istatistik arasındaki fark nedir?
3. Bağımlı değişken ve bağımsız değişken nasıl tanımlanır?
4. Koşullu olasılık nedir? Günlük hayattan bir örnek veriniz.
5. Normal dağılımın temel özellikleri nelerdir?
6. Pareto (80/20) kuralı hangi durumlarda gözlemlenir?
7. Aritmetik ortalama, ortanca ve mod arasındaki farkları açıklayınız.
8. Bir veri setinde uç değerler en çok hangi merkezi eğilim ölçüsünü etkiler?
9. İki değişken arasında korelasyon olması, neden-sonuç ilişkisi olduğu anlamına gelir mi? Neden?
10. Doğrusal regresyon modelinde bağımsız değişkenlerin katsayıları nasıl yorumlanır?

## 5.8. Kaynakça 

https://zinzinzibidi.com/veri_bilimi_ve_veri_analizi/istatistik/normal_dagilim

https://kunduz.com/tr/konular/istatistiksel-arastirma-sureci/histogram/histogram-nedir/

https://acikders.ankara.edu.tr/pluginfile.php/92904/mod_resource/content/0/ders2.pdf#:~:text=En%20s%C4%B1k%20kullan%C4%B1lan%20merkezi%20e%C4%9Filim,standart%20hata%20ve%20de%C4%9Fi%C5%9Fim%20katsay%C4%B1s%C4%B1d%C4%B1r.&text=Aritmetik%20ortalama%2C%20en%20%C3%A7ok%20kullan%C4%B1lan%20merkezi%20e%C4%9Filim%20%C3%B6l%C3%A7%C3%BCs%C3%BCd%C3%BCr.

