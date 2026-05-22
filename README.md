# 🚦 RADAR HUD V.2 PRO

Türkiye genelindeki iller arası radar ve hız koridorlarını gerçek zamanlı olarak takip eden, donanımsal GPS entegrasyonuna sahip sürücü asistanı.

## 🚀 Proje Hakkında

RADAR HUD V.2 PRO, uzun yolculuklarda sürücü güvenliğini artırmak ve sürpriz cezaların önüne geçmek amacıyla geliştirilmiştir. Uygulama, İçişleri Bakanlığı'nın açık verilerini anlık olarak işler ve cihazın donanımsal GPS sensörüyle eşleştirerek dinamik bir uyarı sistemi sunar. 

Karanlık tema (Dark Mode) ve neon detaylara sahip HUD (Head-Up Display) tasarımı sayesinde, gece sürüşlerinde telefonu araçların konsoluna sabitlediğinizde göz yormayan, son derece profesyonel ve premium bir görünüm sağlar.

## ✨ Temel Özellikler

* **📡 Gerçek Zamanlı GPS Takibi:** `watchPosition` kullanılarak kullanıcının anlık konumu saniye saniye takip edilir.
* **🇹🇷 Türkiye Geneli Global Tarama:** Belirli bir şehre bağlı kalmaksızın, arka planda tüm Türkiye haritasını tarayarak yaklaşılan radarları anında tespit eder.
* **⚠️ Gelişmiş Hız Koridoru Algoritması:** Noktasal radarların yanı sıra, "Hız Koridorları" için Başlangıç, Koridor İçi ve Bitiş olmak üzere 3 aşamalı özel takip ve uyarı sistemi içerir.
* **🎯 Dinamik Mesafe Hesaplama:** Haversine formülü kullanılarak kullanıcının radara olan kuş uçuşu mesafesi milimetrik olarak hesaplanır.
* **🚨 Görsel ve Sesli Alarm:** Hedefe 1000 metreden fazla yaklaşıldığında ekran uyarısı ve sesli bildirim devreye girer.
* **🔄 Otonom Veri Güncellemesi:** Her 30 dakikada bir veri kaynağını arka planda otomatik olarak güncelleyerek sistemi taze tutar.
* **💸 Tamamen Ücretsiz Altyapı:** Google Maps API gibi ücretli veya limitli servisler yerine, Geocoding işlemleri için açık kaynaklı Nominatim API kullanılmıştır.

