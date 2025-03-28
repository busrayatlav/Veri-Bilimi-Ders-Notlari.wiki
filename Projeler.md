# 1. 🛣️ Traffic Detection and Optimization Project – Berlin

Bu proje, Berlin şehri için trafik tespiti ve rota optimizasyonu sağlamayı amaçlamaktadır. Trafik yoğunluğu, hava durumu, toplu taşıma ve yol çalışmaları gibi farklı veri kaynakları entegre edilerek gelişmiş tahmin modelleri ve optimizasyon algoritmaları geliştirilmiştir.

---

## 📦 Veri Kaynakları

| Veri Türü | Kaynak | Açıklama |
|----------|--------|----------|
| **Trafik Verisi** | [Berlin Traffic Detection API](https://api.viz.berlin.de/daten/verkehrsdetektion) | Berlin Belediyesi trafik yoğunluk verileri |
| **Hava Durumu** | [Open-Meteo](https://open-meteo.com/), [WeatherAPI](https://www.weatherapi.com/), [OpenWeatherMap](https://openweathermap.org/) | Gerçek zamanlı ve geçmiş hava durumu verileri |
| **Toplu Taşıma** | [BVG GTFS Verisi](https://daten.berlin.de/datensaetze/vbb-fahrplandaten-via-gtfs) | BVG üzerinden otobüs, metro ve tramvay verileri |
| **Yol Çalışmaları** | [Roadwork Data API](https://api.viz.berlin.de/daten/verkehrsdetektion) | Yol kapanmaları ve bakım çalışmaları verileri |

---

## 🧠 Kullanılan Yöntemler ve Modüller

- **Veri İşleme ve Temizleme**: `data_processing.py`
- **Modelleme**: `modeling.py`
  - Linear Regression
  - Random Forest
  - Gradient Boosting (XGBoost, CatBoost)
  - K-Means Clustering
  - Neural Networks
- **Görselleştirme**: `visualization.py`
- **Rota Optimizasyonu**: OpenRouteService + OSMnx entegrasyonu

---

## 🔁 Veri Entegrasyonu

Aşağıdaki veriler entegre edilerek modeller oluşturulmuştur:
- Trafik yoğunluğu
- Hava koşulları (sıcaklık, yağış vs.)
- Hafta içi/sonu ve resmi tatil bilgileri
- Yol çalışmaları ve trafiği etkileyen olaylar
- Toplu taşıma zamanlamaları ve güzergahları

---

## 📊 Örnek Görselleştirmeler

Görselleri ayrıntılı görmek için ana [README dosyasına](https://github.com/busrayatlav/traffic_detection) göz atabilirsiniz.

- **Trafik Kümeleme (K-Means)**
- **Berlin Yol Ağı ve Optimum Rotalar**
- **Model Başarı Karşılaştırmaları (MSE, R²)**

---

## 🚀 Kurulum ve Kullanım

```bash
git clone https://github.com/busrayatlav/traffic_detection.git
cd traffic_detection
pip install -r requirements.txt
streamlit run app.py
```

---

## 📄 Lisans

MIT Lisansı ile lisanslanmıştır.

---

## 🙏 Teşekkürler

Bu projenin gerçekleştirilmesini sağlayan Berlin Belediyesi, Open-Meteo, BVG ve OpenRouteService platformlarına teşekkür ederiz.

---
