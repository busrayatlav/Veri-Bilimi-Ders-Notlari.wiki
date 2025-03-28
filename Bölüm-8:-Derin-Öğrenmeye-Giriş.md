# Derin Öğrenme
#  1. Makine Öğrenmesi vs Derin Öğrenme
Yapay Sinir Ağları, insan beynindeki sinir hücrelerinin (nöronların) çalışma prensibinden ilham alınarak geliştirilmiş hesaplama modelleridir. Bu ağlar, çok sayıda basit işlem biriminin (nöronların) bir araya gelerek karmaşık yapıları öğrenmesini sağlar.
Her bir nöron, kendisine gelen girdileri alır, bu girdileri ağırlıklarla çarpar, toplar ve bir **aktivasyon fonksiyonu** aracılığıyla çıktı üretir. Bu yapı sayesinde yapay sinir ağları:
- Sınıflandırma
- Regresyon
- Görüntü işleme
- Ses tanıma
gibi birçok farklı görevde yüksek başarı sağlayabilir.
---

## Derin Öğrenme ile Makine Öğrenmesi Arasındaki Farklar

| Özellik               | Makine Öğrenmesi                          | Derin Öğrenme                                     |
|-----------------------|-------------------------------------------|---------------------------------------------------|
| Özellik Çıkarımı      | Özellik mühendisliği ile yapılır       | Model, özellikleri kendisi öğrenir               |
| Performans            | Küçük veri setlerinde başarılı            | Büyük veri setlerinde daha başarılı              |
| Hesaplama Gücü        | Daha az gerektirir                        | GPU gibi yüksek donanıma ihtiyaç duyar           |
| Model Tipi            | Karar ağaçları, SVM, KNN gibi algoritmalar| Yapay sinir ağları, CNN, RNN, Transformer        |

---
# 2. Yapay Sinir Ağlarına (ANN) Giriş

<p>Yapay Sinir Ağları (Artificial Neural Networks – ANN), insan beynindeki biyolojik sinir hücrelerinin (nöronların) çalışma prensibinden esinlenerek oluşturulmuş yapay öğrenme modelleridir.
Amaçları, verilerden örüntüleri öğrenmek ve bu örüntüler aracılığıyla tahmin veya sınıflandırma yapmaktır.</p>


---

ANN Katmanları: Bir yapay sinir ağı genel olarak üç temel katmandan oluşur:

- Girdi Katmanı (Input Layer) : Modelin ilk aldığı veridir. Örneğin: Bir görseldeki pikseller, bir tablodaki sütunlar.
- Gizli Katmanlar (Hidden Layers) : Verilerin işlenip öğrenmenin gerçekleştiği katmanlardır. Birden fazla olabilir (derinlik buradan gelir).
- Çıktı Katmanı (Output Layer) : Sonuç burada üretilir. Örneğin: “evet” mi “hayır” mı? Ya da “kedi” mi “köpek” mi?

---

## ANN Matematiksel Modeli
Her nöron, kendisine gelen girdileri alır, bunları ağırlıklarla çarpar, toplar, bias (önyargı) ekler ve bir aktivasyon fonksiyonuna gönderir:

$$
y = f(w_1x_1 + w_2x_2 + \cdots + w_nx_n + b)
$$


### Bileşenler:
- $$x_1, x_2, \dots, x_n$$: Giriş verileri  
- $$w_1, w_2, \dots, w_n$$: Ağırlıklar  
- $$b$$: Bias (önyargı)  
- $$f$$: Aktivasyon fonksiyonu  
- $$y$$: Nöronun çıktısı  

**Özetle:**  
**Girişler + Ağırlıklar + Bias ➝ Aktivasyon Fonksiyonu ➝ Çıktı**

---

## Parametre Öğrenme Süreci
Bir ANN, veriye göre en doğru tahmini yapabilmek için ağırlıklarını ve bias değerlerini öğrenir.
Bu öğrenme süreci genellikle gradyan inişi (gradient descent) ile yapılır.

### Öğrenme Adımları:
1.  **Başlangıç:** Ağırlıklar rastgele atanır.  
2.  **Tahmin:** Model verilerle çalışarak ilk tahminini yapar.  
3.  **Hata:** Gerçek sonuç ile tahmin arasındaki fark bulunur (Loss Function).  
4.  **Güncelleme:** Ağırlıklar bu hatayı azaltacak şekilde güncellenir.  
5.  **Tekrar:** Bu süreç birçok kez tekrarlanarak model “öğrenir”.
---

#  3. Aktivasyon Fonksiyonları
Aktivasyon fonksiyonları, sinir ağlarında nöronların çıkışlarını belirleyen matematiksel fonksiyonlardır.  

| **Aktivasyon Fonksiyonu** | **Tanım**                                                      | **Kullanım Alanı**                    |
|---------------------------|----------------------------------------------------------------|----------------------------------------|
| **ReLU (Rectified Linear Unit)** | Pozitif değerleri aynen alır, negatifleri sıfıra eşitler.          | Derin sinir ağları, CNN                |
| **Sigmoid**               | Girdiyi 0-1 arasında sıkıştırır, olasılık hesaplamaları için uygundur. | Lojistik regresyon, sınıflandırma      |
| **Tanh (Hyperbolic Tangent)** | Girdiyi -1 ile 1 arasına sıkıştırır.                             | RNN, Derin sinir ağları                |
| **Softmax**               | Çıktıları olasılıklara çevirir (toplamı 1 olur).               | Çok sınıflı sınıflandırma problemleri |
---

### 1. ReLU (Rectified Linear Unit)

<pre>
f(x) = {
   x   eğer x > 0
   0   eğer x ≤ 0
}
</pre>

**Özellikleri**  
- Hızlı ve verimli çalışır.  
- Negatif değerleri sıfıra dönüştürerek ağın negatif yönlü öğrenmesini önler.  
- Derin ağlarda **ölü nöron problemi (Dead Neuron Problem)** yaşanabilir.

<p align="center">
  <img src="https://github.com/csm34/DeepLearning/raw/main/relu.png" alt="ReLU Aktivasyon Fonksiyonu" width="400"/>
</p>

---

### 2. Sigmoid Fonksiyonu

Sigmoid fonksiyonu, **girdi değerlerini (0,1) aralığında sıkıştıran** doğrusal olmayan bir aktivasyon fonksiyonudur.  
Küçük girdilerde gradyan kaybolması (**Vanishing Gradient Problem**) yaşanabilir.  
Büyük negatif girdilerde türev **yaklaşık sıfır olur**, bu da öğrenmeyi yavaşlatır.  
Özellikle **olasılık tahminleri ve lojistik regresyon modellerinde** kullanılır.

$$
f(x) = \frac{1}{1 + e^{-x}}
$$

Bu formül sayesinde:
- **x değeri arttıkça** çıktı **1’e yaklaşır**  
- **x değeri azaldıkça** çıktı **0’a yaklaşır**

<p align="center">
  <img src="https://github.com/csm34/DeepLearning/raw/main/sigmoid.png" alt="Sigmoid Aktivasyon Fonksiyonu" width="400"/>
</p>

---

### 3. Tanh (Hyperbolic Tangent) Fonksiyonu

Tanh fonksiyonu, **sigmoid fonksiyonunun geliştirilmiş bir versiyonudur**.  
Sigmoid gibi doğrusal olmayan bir aktivasyon fonksiyonudur, ancak çıktılarını **(-1,1)** aralığında üretir.  
Bu sayede, **ortalama değeri sıfıra daha yakın olduğundan** sinir ağları daha stabil ve hızlı öğrenebilir.

$$
f(x) = \frac{e^x - e^{-x}}{e^x + e^{-x}}
$$

Bu formül sayesinde:
- **x pozitif olduğunda**, çıktı **1**’e yaklaşır  
- **x negatif olduğunda**, çıktı **-1**’e yaklaşır  
- **x = 0** olduğunda, çıktı **0** olur

<p align="center">
  <img src="https://github.com/csm34/DeepLearning/raw/main/tanh.png" alt="Tanh Aktivasyon Fonksiyonu" width="400"/>
</p>

---

### 4. Softmax Fonksiyonu

Softmax fonksiyonu, **çok sınıflı sınıflandırma problemlerinde** kullanılan bir aktivasyon fonksiyonudur.  
Tüm çıktıların toplamını **1** olacak şekilde normalleştirir ve **olasılık dağılımı oluşturur**.  

- Modelin çıktısını **olasılık** şeklinde sunar  
- En yüksek olasılığa sahip sınıf, modelin tahmini olur  

Örnek:  
Bir resmin kedi mi köpek mi olduğunu tahmin eden bir modelde:  
- **Softmax çıktısı:** 🐱 (Kedi: %70), 🐶 (Köpek: %30)  
- **Sonuç:** "Bu resim kedi olma olasılığı %70'tir."

$$
sigma(x_i) = \frac{e^{x_i}}{\sum_{j} e^{x_j}}
$$


Burada:  
- $$\( x_i \)$$: Modelin belirli bir sınıf için ürettiği aktivasyon değeri
-  $$\( e^{x_i} \)$$: Üstel fonksiyon
-  $\( \sum_{j} e^{x_j} \)$$ : Tüm sınıflara ait üstel toplam

  
---


### 5. Aktivasyon Fonksiyonlarının Karşılaştırması

| Aktivasyon Fonksiyonu | Çıktı Aralığı | Avantajları                                | Dezavantajları                          |
|------------------------|---------------|---------------------------------------------|------------------------------------------|
| **Sigmoid**            | (0,1)         | Basit, ikili sınıflandırmalarda iyi çalışır | Gradyan kaybolması sorunu yaşar         |
| **Tanh**               | (-1,1)        | Daha güçlü aktivasyon sağlar                | Gradyan kaybolması problemi var          |
| **ReLU**               | (0,∞)         | Hızlı, etkili, derin ağlarda popüler        | Negatif değerler için gradyan sıfır olur |
| **Softmax**            | [0,1]          (Toplamı 1) | Çok sınıflı sınıflamalar için ideal         | Sayısal kararsızlık olabilir            |

---

## Hangi Durumda Hangi Fonksiyon Kullanılır?

-  **İkili sınıflandırma problemleri için** → **Sigmoid** uygundur  
-  **Çok sınıflı sınıflandırmalar için** → **Softmax** tercih edilir  
-  **Derin sinir ağlarında gizli katmanlar için** → **ReLU** en yaygın kullanılanıdır  
-  **Tanh**, Sigmoid’den daha avantajlı olabilir, ancak genellikle ReLU kadar etkili değildir

---

# 4. FNN'nin Temel Çalışma Mantığı (Feedforward neural network)

1️**Giriş Katmanı** → Veriler burada alınır.  
2️**Ağırlıkların (Weights) ve Bias'ın Çarpımı** → Giriş değerleri ağırlıklarla çarpılarak toplam hesaplanır.  
3️**Aktivasyon Fonksiyonu** → Hesaplanan toplam, doğrusal olmayan bir aktivasyon fonksiyonundan geçirilir.  
4️**Çıktı Üretimi** → Son katmanda, sınıflandırma ya da regresyon sonucu alınır.  

Matematiksel olarak:  

<p align="center">
  <em>z = W · X + b</em>
</p>


$$
y = f(z)
$$

Burada:  
- **X** → Giriş verisi  
- **W** → Ağırlık matrisi  
- **b** → Bias (sapma değeri)  
- **f(z)** → Aktivasyon fonksiyonu  
- **y** → Modelin çıktısı  

---

## FNN vs. Klasik Makine Öğrenmesi Algoritmaları

| **Özellik**                  | **FNN (İleri Beslemeli Sinir Ağları)** | **Klasik Makine Öğrenmesi Algoritmaları** |
|-----------------------------|----------------------------------------|-------------------------------------------|
| **Öğrenme Yeteneği**        | Karmaşık desenleri öğrenebilir        | Basit veri yapılarına daha uygundur       |
| **Özellik Seçimi**          | Otomatik olarak öğrenir               | Özellik mühendisliği gerektirir           |
| **Gizli Katmanlar**         | Evet, birden fazla olabilir           | Genellikle yoktur                         |
| **Veri Miktarı**            | Büyük veri setleri gerektirir         | Küçük veri setlerinde daha iyi çalışır    |
| **Eğitim Süresi**           | Daha uzun sürebilir                   | Daha hızlı çalışabilir                    |
| **Hata Payı**               | Daha düşük olabilir                   | Daha yüksek olabilir                      |
| **Öğrenme Türü**            | Parametre güncellemeleri ile öğrenir (backpropagation) | İstatistiksel modelleme yapar     |
| **Örnek Algoritmalar**      | FNN, CNN, RNN                         | Lojistik Regresyon, Karar Ağaçları, SVM, KNN |

- **Klasik ML algoritmaları**, **küçük veri setleri** ve **daha az hesaplama gücü gerektiren problemler** için uygundur.  
- **FNN**, **büyük veri setleri** ve **karmaşık örüntüleri öğrenme gerektiren durumlar** için daha etkilidir.

---

## FNN'nin Avantajları ve Dezavantajları

### Avantajlar:
- Karmaşık desenleri ve örüntüleri öğrenebilir.  
- Özellik mühendisliği gerekmez. Veriyi doğrudan modele verebiliriz.  
- Büyük veri setleriyle çalışabilir.  
- Genelleme yeteneği yüksek. Yeni verilerde başarılı tahminler yapabilir.

### Dezavantajlar:
- Aşırı öğrenme (Overfitting): Çok fazla parametre ve katman nedeniyle ezberleme riski vardır.  
- Eğitim süresi uzundur: Klasik algoritmalara kıyasla daha fazla işlem gücü ister.  
- Büyük veri gereksinimi: Küçük veri setlerinde zayıf performans gösterebilir.

---

## Python ile FNN Uygulaması: Basit Bir Model

TensorFlow ve Keras kullanarak **basit bir FNN modeli** oluşturalım:

```python
import tensorflow as tf
from tensorflow import keras
from tensorflow.keras.layers import Dense
from tensorflow.keras.models import Sequential

# Modeli oluştur
model = Sequential([
    Dense(8, activation='relu', input_shape=(4,)),  # Giriş katmanı
    Dense(4, activation='relu'),                    # Gizli katman
    Dense(1, activation='sigmoid')                  # Çıkış katmanı

# Modeli derle
model.compile(optimizer='adam', loss='binary_crossentropy', metrics=['accuracy'])

# Model özetini yazdır
model.summary()
```
 
 
Açıklamalar:
- Dense(8, activation='relu', input_shape=(4,)) → İlk katmanda 8 nöron ve ReLU aktivasyon fonksiyonu kullanıldı.
- Dense(4, activation='relu') → Ara katmanda 4 nöron var.
- Dense(1, activation='sigmoid') → Çıkış katmanında sigmoid aktivasyon fonksiyonu kullanıldı.
- Binary Crossentropy kayıp fonksiyonu (loss='binary_crossentropy') → İkili sınıflandırma için uygundur.
- Adam Optimizasyon Algoritması (optimizer='adam') → Gradyan inişini hızlandırır.


----


## Sinir Ağı Temelleri

### 1️. Ağırlıklar (Weights) ve Bias Kavramı

#### Nöronların Çalışma Mantığı
Yapay sinir ağları, biyolojik sinir hücrelerinden esinlenerek oluşturulmuştur.  
Her nöron, girdi değerlerini işler ve çıkış üretir.

Bir nöronun çıkışı şu şekilde hesaplanır:

$$
z = W_1 x_1 + W_2 x_2 + \dots + W_n x_n + b
$$

$$
y = f(z)
$$

Burada:
- $$\( x_1, x_2, ..., x_n \)$$ → **Giriş özellikleri (features)**  
- $$\( W_1, W_2, ..., W_n \)$$ → **Ağırlıklar (weights)**  
- $$\( b \)$$ → **Bias terimi (önyargı)**  
- $$\( f(z) \)$$ → **Aktivasyon fonksiyonu** (örneğin: ReLU, Sigmoid, Softmax)


#### Ağırlıklar ve Bias’ın Rolü
- **Ağırlıklar (W)**, her bir giriş özelliğinin önem derecesini belirler.  
- **Bias (b)**, ağı daha esnek hale getirerek öğrenme kapasitesini artırır.  
- **Eğitim sürecinde**, hem ağırlıklar hem de bias değerleri güncellenerek modelin performansı geliştirilir.

---

### 2️. Geri Yayılım (Backpropagation) Algoritması

Geri yayılım, yapay sinir ağlarının öğrenmesini sağlayan temel algoritmadır.  
Modelin yaptığı hatayı hesaplayarak ağırlıkları günceller.

#### Backpropagation Adımları

1. **İleri Yayılım (Forward Propagation)**  
   - Giriş verileri ağda katmanlardan geçer.  
   - Ağırlıklar ve bias ile hesaplanan değer, aktivasyon fonksiyonuna verilir ve tahmin üretilir.

2. **Kayıp (Loss) Hesaplama**  
   - Modelin tahmini ile gerçek değer karşılaştırılır.  
   - Bir kayıp fonksiyonu (loss function) ile hata hesaplanır.

3. **Hata Geri Yayılımı (Backpropagation)**  
   - Hata, zincir kuralı (chain rule) ile ağda geriye doğru yayılır.  
   - Her katmandaki ağırlıklar, bu hataya göre güncellenir.

4. **Gradyan İnişi ile Ağırlık Güncelleme**  
   - Gradyan inişi (gradient descent) algoritması ile her ağırlık, hatayı azaltacak şekilde ayarlanır.  
   - Amaç, toplam hatayı (loss) minimuma indirmektir.

---

### Zincir Kuralı ile Türev Hesaplama (Calculus in Backpropagation)

$$
E = (y_{\text{gerçek}} - y_{\text{tahmin}})^2 
$$

$$ 
\frac{\partial E}{\partial W} = \frac{\partial E}{\partial y} \cdot \frac{\partial y}{\partial z} \cdot \frac{\partial z}{\partial W}
$$

Burada:
- $$\( \frac{\partial E}{\partial y} \)$$ → Kayıp fonksiyonunun çıktıya göre türevi  
- $$\( \frac{\partial y}{\partial z} \)$$ → Aktivasyon fonksiyonunun türevi  
- $$\( \frac{\partial z}{\partial W} \)$$ → Girdi ile ağırlığın çarpımına göre türev

---

### Gradyan İnişi (Gradient Descent) ile Ağırlık Güncelleme

Gradyan inişi, hatayı azaltmak için kullanılan optimizasyon algoritmasıdır.

#### Formül:
$$
W_{\text{yeni}} = W_{\text{eski}} - \eta \cdot \frac{\partial E}{\partial W}
$$

Burada:
- $$\( W_{\text{yeni}} \)$$ → Güncellenmiş ağırlık  
- $$\( W_{\text{eski}} \)$$ → Mevcut ağırlık  
- $$\( \eta \)$$ → Öğrenme oranı (learning rate)  
- $$\( \frac{\partial E}{\partial W} \)$$ → Hatanın ağırlığa göre türevi


#### Öğrenme Oranı (Learning Rate) Nedir?
- Çok **küçük** olursa → Model çok yavaş öğrenir.  
- Çok **büyük** olursa → Model minimum değeri kaçırabilir, kararsız hale gelir.

---

## Python ile Basit Backpropagation Örneği

<p align="center">
  <img src="https://github.com/csm34/DeepLearning/raw/main/back.png" alt="Backpropagation" width="400"/>
</p>

```python
import pandas as pd
import numpy as np
import base64

# Sigmoid Function: Q(x) = 1 / (1 + e^(-x))

def sigmoid(x):
    return 1 / (1 + np.exp(-x)) 

sigmoid(3)


# Sigmoid Derivative: Q'(x) = Q(x) * (1 - Q(x))
def sigmoid_derivative(sigmoid_output):
    return sigmoid(sigmoid_output) * (1 - sigmoid(sigmoid_output))


# inputs
x1 = 0.5
x2 = 0.3

# expected output
y_expected = 1

# learning rate
n = 0.1

# weights

w1 = 0.7010
w2 = 0.3009
w3 = 0.4011
w4 = 0.6005
w5 = 0.551
w6 = 0.4595

#Forward Pass
# Neurons and activation function step
def l1f1(x1,x2):
    l1f1_result = x1*w1 + x2*w3 # z1 step
    return sigmoid(l1f1_result) # h1 step, activation func applied

def l1f2(x1,x2):
    l1f2_result = x1*w2 + x2*w4 #z2 step
    return sigmoid(l1f2_result) # h2 step, activation func applied

# Output layer
def of1(h1,h2):
    of1_result = h1*w5 + h2*w6 # z3 step
    return sigmoid(of1_result) # h3 step, activation

h1 = l1f1(x1,x2)
h2 = l1f2(x1,x2)

print("h1: ", round(h1,3))
print("h2: ", round(h2, 3))

output1 = of1(h1, h2)
print("output1: ", round(output1, 3))

#Lost / Cost / Error Function
# Means Squared Error
def mse(y_expected, y_predicted):
    return (y_expected - y_predicted) ** 2 # y is th e expected output, y_hat is the predicted output

# MSE Derivative
def mse_derivative(y_expected, y_predicted):
    return -2 * (y_expected - y_predicted)

first_mse = mse(y_expected, output1)
print("MSE: ", round(first_mse, 3))
print("Expected: ", y_expected, "|", "Predicted: ", round(output1, 3))

#Backward Pass
# Derivative of the loss function with respect to the output layer (y_predicted)
dL_o1 = mse_derivative(y_expected, output1) 
print("dL_o1: ", round(dL_o1, 3))

dw5 = dL_o1 * do1_z3 * h1
dw6 = dL_o1 * do1_z3 * h2
print("dw5: ", round(dw5, 3))
print("dw6: ", round(dw6, 3))

# Gradients for hidden layer
dh1_z1 = sigmoid_derivative(h1)
dh2_z2 = sigmoid_derivative(h2)

#  Backpropagation to hidden layer
dL_h1 = dL_o1 * do1_z3 * w5
dL_h2 = dL_o1 * do1_z3 * w6

# Gradients for input layer weights
dw1 = dL_h1 * dh1_z1 * x1
dw2 = dL_h2 * dh2_z2 * x1
dw3 = dL_h1 * dh1_z1 * x2
dw4 = dL_h2 * dh2_z2 * x2

print("dw1: ", round(dw1, 3))
print("dw2: ", round(dw2, 3))
print("dw3: ", round(dw3, 3))
print("dw4: ", round(dw4, 3))

#Update weights
w1_new = w1 - n * dw1
w2_new = w2 - n * dw2
w3_new = w3 - n * dw3
w4_new = w4 - n * dw4
w5_new = w5 - n * dw5
w6_new = w6 - n * dw6

print("\nUpdated Weights:")
print("w1: ", round(w1_new, 4))
print("w2: ", round(w2_new, 4))
print("w3: ", round(w3_new, 4))
print("w4: ", round(w4_new, 4))
print("w5: ", round(w5_new, 4))
print("w6: ", round(w6_new, 4))

# Re-run forward propagation with updated weights
def l1f1_new(x1, x2):
    l1f1_result = x1*w1_new + x2*w3_new
    return sigmoid(l1f1_result)

def l1f2_new(x1, x2):
    l1f2_result = x1*w2_new + x2*w4_new
    return sigmoid(l1f2_result)

def of1_new(h1, h2):
    of1_result = h1*w5_new + h2*w6_new
    return sigmoid(of1_result)

h1_new = l1f1_new(x1, x2)
h2_new = l1f2_new(x1, x2)
output1_new = of1_new(h1_new, h2_new)

print("\nAfter Weight Update:")
print("h1: ", round(h1_new, 3))
print("h2: ", round(h2_new, 3))
print("output1: ", round(output1_new, 3))


# Recalculate MSE
new_mse = mse(y_expected, output1_new)
print("New MSE: ", round(new_mse, 3))
```
----

## TensorFlow, PyTorch ve Keras  

**TensorFlow**: Google tarafından geliştirilmiş, ölçeklenebilir yapısıyla büyük projelerde tercih edilen bir kütüphane.  
**PyTorch**: Facebook tarafından geliştirilen, esnek ve dinamik hesaplama grafikleriyle popüler olan bir framework.  
**Keras**: Kullanımı kolay, yüksek seviyeli bir API; TensorFlow ile bütünleşik çalışır.  

Bu kütüphaneler, derin öğrenme model geliştirme sürecini kolaylaştırır ve hızlandırır.

---

## **TensorFlow**  
**TensorFlow ile İlk Model Oluşturma**  
```python
import tensorflow as tf
model = tf.keras.Sequential([
    tf.keras.layers.Dense(32, activation='relu', input_shape=(10,)),  
    tf.keras.layers.Dense(1, activation='sigmoid')])
model.compile(optimizer='adam', loss='binary_crossentropy', metrics=['accuracy'])
model.summary()
```

## **2. PyTorch**  
**PyTorch ile Model Oluşturma**  

```python
import torch
import torch.nn as nn
import torch.optim as optim
class Model(nn.Module):
    def __init__(self):
        super(Model, self).__init__()
        self.fc1 = nn.Linear(10, 32)
        self.relu = nn.ReLU()
        self.fc2 = nn.Linear(32, 1)
        self.sigmoid = nn.Sigmoid()
    
    def forward(self, x):
        x = self.relu(self.fc1(x))
        x = self.sigmoid(self.fc2(x))
        return x
model = Model()
print(model)
```

PyTorch, araştırmalarda ve akademik çalışmalarda çok tercih edilen bir framework'tür.

---

## 3. Keras 
**Keras ile Model**  
```python
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense
model = Sequential([
    Dense(32, activation='relu', input_shape=(10,)),  # Giriş katmanı
    Dense(1, activation='sigmoid')  # Çıkış katmanı
])
model.compile(optimizer='adam', loss='binary_crossentropy', metrics=['accuracy'])
model.summary()
```
----
## **Keras vs. TensorFlow vs. PyTorch Karşılaştırması**  

| **Özellik**        | **Keras**                | **TensorFlow**           | **PyTorch**             |
|--------------------|-------------------------|-------------------------|-------------------------|
| **Geliştirici**    | Google (TF API)         | Google                 | Meta (Facebook)        |
| **Kolay Kullanım** | Çok Kolay            | Orta                 | Orta                 |
| **Modülerlik**     | Yüksek               |  Orta                 |  Yüksek               |
| **Performans**     |  Orta                 |  Yüksek               |  Yüksek               |
| **Araştırmalar İçin Uygunluk** |  Orta   | Orta                 |  Çok Uygun            |
| **Topluluk & Destek** |  TensorFlow desteği ile büyük |  Büyük | Büyük |

---

##  **Keras mı, TensorFlow mu, PyTorch mu?**  
Başlangıç seviyesindeysek: **Keras** önerilir. Kolay kullanımı ve yüksek seviyeli API’si ile hızlı öğrenme sağlar.  
Endüstriyel uygulamalar için: **TensorFlow** kullanılır. Büyük ölçekli projeler için daha verimli ve dağıtılmış eğitime uygundur.  
Araştırma ve akademik çalışmalar için: **PyTorch** tercih edilir. Daha dinamik ve esnek bir yapı sunar.  


---


# Derin Öğrenme (DL)  
Sinir ağları ve çok katmanlı yapılar kullanarak büyük veriyle karmaşık problemlerin çözülmesi.  

## Derin Öğrenme Algoritmaları ve Kullanım Alanları  

### 1. Yapay Sinir Ağları (Artificial Neural Networks - ANN)  
- **Kullanım Alanı:** Temel sınıflandırma ve regresyon problemleri  
- **Örnek:** Bankacılıkta kredi notu tahmini, satış tahmini  
- **Amaç:** Basit yapay sinir katmanlarıyla doğrusal ve doğrusal olmayan problemleri çözmek  

---

### 2. Evrişimli Sinir Ağları (Convolutional Neural Networks - CNN)  
CNN'ler özellikle görüntü işleme problemlerinde yaygın olarak kullanılır. Verilerin bölgesel özelliklerini çıkarmak için katmanlar arası *convolution* işlemi uygulanır.  
- **Kullanım Alanı:** Görüntü işleme, nesne tespiti  
- **Örnek:** Yüz tanıma, otonom araçlarda engel algılama, tıbbi görüntü analizi (X-ray taramaları)  
- **Amaç:** Görsellerdeki mekansal ve zamansal bağıntıları öğrenmek  
- **CNN’in Özelliği:** Görüntülerde pikseller arasındaki ilişkileri otomatik öğrenir ve farklı katmanlar kullanarak daha yüksek seviyede özellikler çıkarır.  
**CNN Bileşenleri:**  
- *Evrişim işlemi ve özellik haritaları:* Görüntülerden belirli özellikleri çıkarır.  
- *Pooling katmanları:* Modelin hesaplama yükünü azaltır.  
- *Klasik CNN mimarileri:* LeNet, AlexNet, VGG gibi modeller yaygın olarak kullanılır.  

---

### 3. Tekrarlayan Sinir Ağları (Recurrent Neural Networks - RNN)  
RNN'ler ardışık veri işleme ve zaman serileri tahmini gibi problemlerde kullanılır.  
- **Kullanım Alanı:** Sıralı verilerde (zaman serisi analizi, metin ve konuşma verisi)  
- **Örnek:** Doğal dil işleme (metin çevirisi), ses tanıma, hava durumu tahmini  
- **Amaç:** Zamanla değişen verilerden bağıntıları öğrenmek  
- **RNN’in Özelliği:** Bellek mekanizması sayesinde geçmiş bilgileri hatırlayabilir.  
**Özel RNN Türleri:**  
- *Bidirectional RNNs:* Giriş verilerini hem ileri hem de geri yönlerde işleyerek daha kapsamlı analiz yapar.  
- *Sequence Modeling:* Sıralı verileri kullanarak tahminleme yapar.  

---

### 4. Uzun Kısa Süreli Bellek (Long Short-Term Memory - LSTM)  
- **Kullanım Alanı:** Uzun sekanslı verilerde daha etkili bellek yönetimi  
- **Örnek:** Konuşma tanıma, metin oluşturma, hisse senedi tahmini  
- **Amaç:** Uzun süreli bağımlılıkları öğrenmek ve zamanla ilişkili verilerde daha başarılı tahminler yapmak  
- **LSTM’in Özelliği:** Bellek hücreleri sayesinde bilgileri uzun süre saklayabilir.  
**LSTM ile ilişkili model:**  
- *GRU (Gated Recurrent Unit):* LSTM’e benzer ancak daha sade bir yapıya sahiptir, daha hızlı çalışır.  

---

### 5. Destekleyici Sinir Ağları (Generative Adversarial Networks - GANs)  
- **Kullanım Alanı:** Yeni veri üretimi (*data augmentation*)  
- **Örnek:** Sahte görüntü üretimi (*deepfake*), yeni ürün tasarımı, müzik veya metin oluşturma  
- **Amaç:** Gerçekçi veri örnekleri üretmek (örneğin sahte resimler, müzikler, videolar)  
- **GAN’ların Özelliği:** *Generator* ve *discriminator* ağları arasında rekabet oluşturarak yüksek kaliteli veri üretir.  

---

### 6. Otoenkoderler (Autoencoders)  
- **Kullanım Alanı:** Boyut indirgeme, veri sıkıştırma, gürültü azaltma  
- **Örnek:** Görüntü sıkıştırma, ses filtreleme, özellik çıkarımı  
- **Amaç:** Girdiyi sıkıştırılmış bir biçimde kodlamak ve yeniden oluşturmak  
- **Otoenkoderlerin Özelliği:** Anomali tespiti gibi alanlarda kullanılır.  

---

### 7. Transformer Modelleri  
- **Kullanım Alanı:** Doğal dil işleme ve sekans verisi işleme  
- **Örnek:** ChatGPT, dil çeviri sistemleri, metin tamamlama  
- **Amaç:** Sıralı veriler üzerinde daha hızlı ve etkili öğrenme sağlamak  
- **Transformer’in Özelliği:** Paralel işlem yaparak büyük veri setlerinde daha iyi performans gösterir.  
**Transformer Bileşenleri:**  
- *Attention Mechanism:* Veriler arasındaki ilişkileri daha iyi anlamak için kullanılır.  
- *Few-shot & Zero-shot Learning:* Az veriyle veya hiç örnek olmadan tahmin yapabilme yeteneği sağlar.  

---

## Algoritmaların Kullanım Amaçlarına Göre Örnekler  
| **Algoritma**  | **Kullanım Amacı**           | **Örnek Proje**                              |
|---------------|------------------------------|----------------------------------------------|
| **CNN**       | Görsel veri sınıflandırma    | Otonom araçlarda nesne algılama             |
| **RNN**       | Zaman serisi analizi         | Hisse senedi fiyat tahmini                  |
| **LSTM**      | Uzun sekans analizi          | Konuşma tanıma ve metin oluşturma           |
| **GAN**       | Veri üretimi                 | Sanat eserleri oluşturma, deepfake videolar |
| **Otoenkoder**| Veri sıkıştırma ve anomali tespiti | Gürültülü görüntülerin filtrelenmesi  |
| **Transformer** | Doğal dil işleme           | Çeviri sistemleri, metin tahmini (GPT modelleri) |

---

# Öğrenme Algoritmalarına Göre Yapay Sinir Ağları
Yapay sinir ağları öğrenme ile ilgili algoritmalara göre üç başlıkta gruplandırılır:

## 1. Danışmanlı Öğrenme  
Öğrenme aşamasında sisteme giren verilerin nasıl çıktı vereceği bilgisi en başta öğretilir. Buna göre çıktı vermesi beklenir. Yapay sinir ağı istenilen çıktıyı vermezse hata payı hesaplanır ve sistemin ağırlık değeri buna göre güncellenir.

## 2. Danışmansız Öğrenme  
Öğrenme aşamasında sadece örnek girdiler tanımlanır. Sistemin kendi kurallarını oluşturması beklenir.


## 3. Destekleyici Öğrenme  
Öğrenme aşamasında sistemin her verdiği çıktıya dışarıdan iyi-kötü gibi iki değere göre değerlendirme yapılır. Sistemin en uygun çıktıyı bulmasına destek verilir.

---

# Öğrenme Zamanına Göre Yapay Sinir Ağları
Yapay sinir ağları öğrenme zamanına göre iki başlıkta gruplandırılır:

## 1. Statik Öğrenme  
Yapay sinir ağı modeli kullanılmadan önce eğitilir. Öğrenme süreci tamamlandıktan sonra kullanıma açılır. Kullanım esnasında çalışma sistemine müdahale edilmez.

## 2. Dinamik Öğrenme  
Yapay sinir ağı modeli kullanım esnasında da öğrenme sürecinin devam ettiği modellerdir.

---

# Neural Networks: Yapay Zekanın Beyni
Neural Networks (Sinir Ağları), yapay zeka ve makine öğrenmesinin temel yapı taşlarından biridir. İnsan beyninin işleyişinden ilham alınarak tasarlanan bu yapılar, karmaşık problemlerin çözümünde ve veri işleme süreçlerinde kullanılır. Özellikle günümüzün yapay zeka devriminde, sinir ağları, **derin öğrenme (Deep Learning)**, **üretici yapay zeka (Generative AI)** ve diğer birçok modelin temelini oluşturur.
Neural networks, insan beynindeki sinir hücrelerinden esinlenerek tasarlanmış bir yapıdır. İnsan beyninde milyarlarca **nöron**, birbirleriyle **sinapslar** aracılığıyla etkileşimde bulunur ve bilgi iletir. Benzer şekilde, bir yapay sinir ağı da bir dizi **"yapay nöron"** veya **"katman"** aracılığıyla bilgiyi işler.
Bu ağlar, veri girdilerini alır, bu verileri işler ve sonunda bir çıktı üretir. **Neural networks**, öğrenme sürecinde **ağırlıklar ve bağlanma kuvvetlerini optimize ederek** girdilere dayalı sonuçlar üretir. Bu ağlar özellikle **büyük veri setleri** ile eğitildiğinde, karmaşık ilişkileri ve örüntüleri öğrenme yeteneğine sahiptir.

---

# Neural Networks Nasıl Çalışır?
Sinir ağları, **katmanlar** halinde organize edilir. Bu katmanlar üç ana başlık altında incelenir:

### 1. Giriş Katmanı (Input Layer)  
Bu katman, modele giren verileri alır. Örneğin, bir resim sınıflandırma probleminde resmin piksel değerleri bu katman tarafından alınır.

### 2. Gizli Katmanlar (Hidden Layers)  
Giriş katmanından alınan veriler, bir veya daha fazla **gizli katmandan** geçer. Bu katmanlar, verileri işleyip modelin öğrenmesi gereken özellikleri çıkarır. Daha derin sinir ağlarında (**Deep Neural Networks**), birçok gizli katman bulunur.

### 3. Çıkış Katmanı (Output Layer)  
Gizli katmanlardan gelen bilgiler, **çıkış katmanında** işlenir ve son karar burada verilir. Örneğin, bir görüntü tanıma sistemi bir resmin **"kedi"** veya **"köpek"** olduğunu çıkış katmanında belirler.
Sinir ağları, **backpropagation** yöntemi ile öğrenir. Yani, modelin ürettiği hatalar **geri besleme** yoluyla ağırlıklara iletilir ve bu ağırlıklar güncellenir. Böylece model, zamanla daha doğru sonuçlar üretmeyi öğrenir.

---

# Derin Öğrenmenin Uygulama Alanları

### 1. Bilgisayarlı Görü (Computer Vision)
- **Görüntü Sınıflandırma ve Nesne Tespiti:**  
  - Görüntü sınıflandırma, bir görüntüye **tek bir etiket** atama işlemidir.  
  - Nesne tespiti ise, bir görüntüdeki **birden fazla nesneyi** belirler ve her birinin konumu ile sınıfını çıkartır.
- **Semantic Segmentation (Anlamsal Segmentasyon):**  
  - Her piksele belirli bir **sınıf etiketi** atayan bir tekniktir.  
  - Görüntülerdeki nesneleri daha ayrıntılı analiz etmek için kullanılır.

---

### 2. Doğal Dil İşleme (Natural Language Processing - NLP)
- **Metin Sınıflandırma ve Duygu Analizi:**  
  - Metinlerin belirli **kategorilere** ayrılmasıdır.  
  - Örneğin, e-postaların spam olup olmadığını belirlemek veya müşteri yorumlarındaki **duygu tonunu** (olumlu, olumsuz, tarafsız) analiz etmek için kullanılır.
- **Dil Modelleri ve Makine Çevirisi:**  
  - **Dil modelleri**, belirli bir dildeki metinleri analiz eder ve dilin kurallarını öğrenir.  
  - **Makine çevirisi**, bir dili diğerine otomatik olarak çevirmek için kullanılan yapay zeka sistemleridir (Örn: Google Translate).

---

### 3. Ses ve Konuşma İşleme (Speech Processing)
- **Konuşma Tanıma (Speech Recognition) Temel Prensipleri:**  
  - **Ses Özelliklerinin Belirlenmesi:** Ses sinyallerinin analiz edilmesi ve özelliklerin çıkarılması.  
  - **Olasılıkların Tahmini:** Konuşma dilindeki kelime dizilerini anlama ve standart yazılı hale getirme.  
  - **Makine Öğrenimi Kullanımı:** Ses verilerini işleyerek doğru metne dönüştürme.
- **Ses Sentezi (Speech Synthesis) Kavramları:**  
  - Yapay yollarla ses üretme sürecidir.  
  - **Metinden Konuşmaya (TTS - Text-to-Speech)** sistemleri ile metinler sesli olarak okunabilir.  
  - Farklı ses türleri arasında **sinüs, üçgen ve kare dalgaları** yer alır.

---

# Derin Öğrenmede Uygulamalar

## Görüntü Tanıma ve Sınıflandırma
Görüntü tanıma, bir nesneyi, kişiyi veya sahneyi tanımlamak için kullanılan derin öğrenme tekniğidir. **CNN (Convolutional Neural Networks)** modelleri bu alanda en yaygın kullanılan yapılardır.
### Örnek Kullanım Alanları:
- **Yüz tanıma sistemleri** (FaceID, güvenlik sistemleri)
- **Medikal görüntüleme** (X-ray, MRI analizleri)
- **Otonom araçlarda nesne tespiti**

---

## Ses ve Konuşma İşleme
Ses işleme, ses sinyallerinin analiz edilerek konuşma veya müzik gibi anlamlı verilere dönüştürülmesini içerir. **RNN, LSTM ve Transformer** tabanlı modeller bu alanda yaygın olarak kullanılır.
### Örnek Kullanım Alanları:
- **Sesli asistanlar** (Siri, Google Assistant, Alexa)
- **Otomatik altyazı oluşturma sistemleri**
- **Duygu analizi** (konuşma tonuna dayalı duygu tespiti)

---

## Doğal Dil İşleme (NLP)
**NLP**, makinelerin insan dilini anlaması, üretmesi ve yorumlamasını sağlar. **Transformer modelleri** (*BERT, GPT, T5*) bu alanda devrim yaratmıştır.
### Örnek Kullanım Alanları:
- **Chatbot ve sanal asistanlar**
- **Otomatik metin özetleme ve çeviri sistemleri**
- **Spam filtreleme ve duygu analizi**

---

## Otonom Araçlar ve Yapay Zeka
Otonom araçlar, çevrelerini algılamak ve kararlar almak için derin öğrenme tekniklerinden yararlanır. **CNN, LIDAR verilerini işlerken, RNN ve Reinforcement Learning sürüş kararlarını optimize etmek için kullanılır.**
### Örnek Kullanım Alanları:
- **Tesla, Waymo gibi otonom araç projeleri**
- **Akıllı trafik yönetimi**
- **Robotik teslimat sistemleri**

---

# Model Değerlendirme ve Geliştirme

## Model Performans Ölçütleri (Precision, Recall, F1-Score)
Bir derin öğrenme modelinin başarısını ölçmek için kullanılan metrikler:
- **Precision (Kesinlik)**: Doğru pozitif tahminlerin, toplam pozitif tahminlere oranı.
- **Recall (Duyarlılık)**: Modelin, gerçek pozitif örnekleri ne kadar doğru yakaladığını gösterir.
- **F1-Score**: Precision ve Recall’ın dengeli bir ölçümüdür:  
  $$ F1 = 2 \times \frac{Precision \times Recall}{Precision + Recall} $$

---

## Hiperparametre Optimizasyonu
Hiperparametreler, model eğitimi sırasında ayarlanması gereken parametrelerdir. En iyi değerleri belirlemek için:
- **Grid Search**: Önceden belirlenen parametre kombinasyonlarını sistematik olarak dener.
- **Random Search**: Parametreleri rastgele seçerek test eder.
- **Bayesian Optimization**: Önceki testlerden öğrenerek daha iyi parametreler arar.

---

## Modelin Bulut veya Mobil Ortamlara Dağıtımı
Modeli son kullanıcıya ulaştırmak için çeşitli yöntemler kullanılır:
### **Bulut Tabanlı Dağıtım**
- **TensorFlow Serving, TorchServe** ile API tabanlı servisler oluşturulabilir.
- **AWS, Google Cloud ve Azure** gibi platformlar model barındırmak için kullanılır.
### **Mobil Ortamlara Dağıtım**
- **TensorFlow Lite ve ONNX** gibi framework'ler ile mobil cihazlara uygun hafif modeller oluşturulur.
- **Model optimizasyonu ve kuantizasyon teknikleri** ile performans artırılır.