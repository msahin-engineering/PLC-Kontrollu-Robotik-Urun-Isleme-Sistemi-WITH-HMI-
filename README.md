
# 🤖 PLC Kontrollü Robotik Ürün İşleme Sistemi | Siemens S7-1200 & HMI

![Siemens](https://img.shields.io/badge/Siemens-S7--1200-009999)
![TIA Portal](https://img.shields.io/badge/TIA_Portal-V15-blue)
![Factory IO](https://img.shields.io/badge/Factory_IO-Simulation-orange)
![PLC](https://img.shields.io/badge/Programming-LAD-green)
![HMI](https://img.shields.io/badge/HMI-SIMATIC-blue)

## 📌 Proje Hakkında

Bu proje, Siemens S7-1200 PLC, TIA Portal, SIMATIC HMI ve Factory I/O kullanılarak geliştirilmiş robot destekli otomatik ürün işleme sistemi simülasyonudur.

Sistemde konveyörler aracılığıyla taşınan ürünler sensörlerle algılanmakta, robot kol yardımıyla CNC işleme merkezine aktarılmakta ve işleme sürecinin ardından çıkış konveyörüne yönlendirilmektedir.

Üretim süreci PLC üzerinden kontrol edilmekte, operatör işlemleri ve sistem durumları HMI ekranından takip edilmektedir.

Projenin temel amacı; endüstriyel otomasyon sistemlerinde PLC programlama, sensör kontrolü, konveyör otomasyonu, robotik malzeme taşıma ve HMI entegrasyonu konularında uygulamalı deneyim kazanmaktır.

---

## 🛠️ Kullanılan Teknolojiler

| Teknoloji | Kullanım Amacı |
|-----------|----------------|
| Siemens S7-1200 | PLC kontrol sistemi |
| TIA Portal V15 | PLC ve HMI programlama |
| LAD (Ladder Diagram) | PLC kontrol algoritması |
| Factory I/O | 3D üretim hattı simülasyonu |
| S7-PLCSIM | Sanal PLC simülasyonu |
| SIMATIC HMI | Operatör kontrol ve izleme |
| Endüstriyel Sensörler | Ürün algılama ve konum kontrolü |
| Robot Kol | Ürün taşıma ve yerleştirme |
| CNC İşleme Merkezi | Simüle edilmiş ürün işleme |

---

## ⚙️ Sistemin Çalışma Prensibi

### 1. Sistemin Başlatılması
- Operatör, HMI ekranından sistemin çalışma süresini saniye cinsinden belirler.
- START butonuna basıldığında PLC sistemi aktif hale getirir.
- Girilen çalışma süresi PLC içerisinde zaman verisine dönüştürülür.
- Belirlenen süre dolduğunda sistem otomatik olarak durdurulur.

### 2. Ürünlerin Konveyörle Taşınması
- Ürünler giriş konveyörü üzerinden taşınır.
- Sensörler ürünlerin konumunu algılar.
- Sensör bilgileri PLC tarafından değerlendirilir.
- Konveyörlerin çalışma ve durma durumları otomatik olarak kontrol edilir.

### 3. Robotik Ürün İşleme
- Ürün, robot kolun alma konumuna ulaştırılır.
- Robot kol ürünü alarak CNC işleme merkezine yerleştirir.
- İşleme merkezi simülasyonunda ürün işleme süreci gerçekleştirilir.
- Robot kol işlenen ürünü çıkış konveyörüne aktarır.

### 4. Ürün Sayma
- İşlenen ürünler çıkış sensörüyle algılanır.
- Pozitif kenar algılama yöntemi kullanılır.
- PLC içerisindeki sayaç değeri her ürün için bir artırılır.
- Toplam ürün sayısı HMI ekranında gösterilir.
- RESET butonu ile ürün sayacı sıfırlanabilir.

### 5. HMI Üzerinden Kontrol
- Sistemi başlatma
- Sistemi durdurma
- Çalışma süresi belirleme
- İşlenen ürün sayısını izleme
- Ürün sayacını sıfırlama
- Sistem durumunu metinsel olarak görüntüleme

---

## 🧠 PLC Programlama Yapısı

PLC programı TIA Portal ortamında LAD dili kullanılarak geliştirilmiştir.

### Network 1 – PLC Haberleşme
Factory I/O ile Siemens S7-1200 PLC arasındaki haberleşme için gerekli fonksiyon bloğu kullanılmıştır.

### Network 2 – Sistem Başlatma ve Durdurma
START ve STOP komutları SR hafıza yapısıyla kontrol edilmiştir.

### Network 3 – Çalışma Süresi Kontrolü
HMI üzerinden girilen saniye değeri 1000 ile çarpılarak milisaniyeye dönüştürülmüştür.

DInt veri tipi ve zaman dönüşüm fonksiyonu kullanılarak TON zamanlayıcısına aktarılmıştır.

### Network 4 – Sensör Hafızası
Sensör sinyalleri ve kenar algılama mantığı kullanılarak ürün konum bilgileri değerlendirilmiştir.

### Network 5 – Konveyör ve Makine Kontrolü
Sensör hafızalarına göre konveyörler ve makine çalışma çıkışı kontrol edilmiştir.

### Network 6 – İşlenen Ürün Sayısı
Pozitif kenar algılama ve INC komutu kullanılarak ürün sayacı oluşturulmuştur.

### Network 7 – HMI Durum Bilgisi
MOVE komutları kullanılarak sistemin çalışma durumuna göre HMI ekranında farklı metinlerin gösterilmesi sağlanmıştır.

---

## 🖥️ Proje Görselleri

### 1. Sistem Genel Görünümü
![Sistem Genel Görünümü](01-Sistem-Genel-Gorunumu.png)

### 2. PLC Sensör Kontrolü
![PLC Sensör Kontrolü](02-PLC-Sensor-Kontrolu.png)

### 3. Robotik Ürün İşleme
![Robotik Ürün İşleme](03-Robotik-Urun-Isleme.png)

### 4. Ürün Çıkış Konveyörü
![Ürün Çıkış Konveyörü](04-Urun-Cikis-Konveyoru.png)

### 5. Otomatik Üretim ve Sayaç
![Otomatik Üretim ve Sayaç](05-Otomatik-Uretim-ve-Sayac.png)

### 6. HMI Durum Kontrol Programı
![HMI Durum Kontrol Programı](06-HMI-Durum-Kontrol-Programi.png)

### 7. Factory I/O – PLC Bağlantıları
![Factory I/O PLC Bağlantıları](07-Factory-IO-PLC-Baglantilari.png)

---

## 🔌 PLC Giriş / Çıkış Adresleri

| PLC Adresi | Açıklama |
|------------|----------|
| %I0.0 | Sensör 1 |
| %I0.1 | Sensör 2 |
| %I0.2 | Makine çalışma durumu |
| %Q0.0 | Konveyör 1 |
| %Q0.1 | Konveyör 2 |
| %Q0.2 | Makine çalıştırma |
| %M10.0 | HMI START |
| %M10.1 | HMI STOP |
| %M10.2 | Sistem START hafızası |
| %M10.3 | HMI RESET |
| %M10.4 | Makine çalışma hafızası |
| %M11.0 | Sensör hafızası |
| %MD20 | Sistem çalışma süresi |
| %MD24 | Milisaniye cinsinden süre |
| %MD28 | TIME veri tipi |
| %MW40 | İşlenen ürün sayısı |
| %MW50 | Sistem durum bilgisi |

---

## 🎯 Projede Kazanılan Teknik Deneyimler

- Siemens S7-1200 PLC programlama
- LAD ile endüstriyel kontrol algoritması geliştirme
- PLC giriş ve çıkış adresleme
- Sensör ve konveyör kontrolü
- SR hafıza yapıları
- TON zamanlayıcı kullanımı
- DInt ve TIME veri tipi dönüşümleri
- Pozitif kenar algılama
- INC ve MOVE komutları
- HMI ekran tasarımı ve PLC entegrasyonu
- Factory I/O ve S7-PLCSIM haberleşmesi
- Robotik üretim hattı simülasyonu

---

## 📂 Proje Dosyaları

Repository içerisinde sistemin çalışma aşamalarını gösteren ekran görüntüleri ve proje arşivi bulunmaktadır.

Proje; Siemens TIA Portal, S7-PLCSIM ve Factory I/O ortamlarında hazırlanmıştır.

---

## 👨‍💻 Geliştirici

**Mustafa Şahin**  
Elektrik-Elektronik Mühendisi

İlgi Alanları:
- Endüstriyel Otomasyon
- PLC Programlama
- SCADA ve HMI Sistemleri
- Robotik Sistemler
- Elektrik Kontrol Sistemleri

**GitHub:** https://github.com/msahin-engineering

---

⭐ Bu proje, endüstriyel otomasyon alanında PLC programlama ve üretim hattı kontrolü üzerine gerçekleştirilen uygulamalı bir mühendislik çalışmasıdır.
