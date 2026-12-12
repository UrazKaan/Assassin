# 🕵️‍♂️ Suikastçi (Silent Assassin) - Web FPS & Manga Hikaye Oyunu

Tarayıcı üzerinde çalışan, **HTML5 Canvas** ve **Web Audio API** ile geliştirilmiş birinci şahıs (FPS) nişancılık ve interaktif siyah-beyaz manga hikaye oyunu.

> 🚧 **Geliştirme Durumu:** Proje aktif olarak geliştirilmektedir. Şu an **1. Bölüm (Sessiz İnfaz ve Kaçış)** oynanabilir durumdadır.

---

## 🎮 Özellikler (Bölüm 1)

* **Birinci Şahıs (FPS) Bakış Açısı:** Fare hareketleriyle sokağın sağına, soluna ve yukarısına bakabilme, merkezde konumlandırılmış susturuculu tabanca tutuşu.
* **Nişan ve Dürbün Mekaniği:** Sağ tıka basılı tutulduğunda kamera yakınlaşır ve suikastçi dürbün merceği açılır.
* **Dinamik Ses Efektleri:** Harici ses dosyasına ihtiyaç duymadan kodla üretilen susturuculu tabanca sesleri, ayak sesleri ve karakterin gerilim seviyesine göre hızlanan tedirgin nefes sesleri.
* **Hedef ve Geri Çekilme Sistemi:** Arkası dönük hedefler vurulduğunda yere devrilir, yerlerine yenileri gelir ve karakter her vuruştan sonra istemsizce bir adım geri çekilir.
* **Otomatik Sinematik Manga Ara Sahnesi:** Görev tamamlandığında karakter ara sokaklardan kaçarak bekleyen araca biner; ses efektleriyle desteklenen siyah-beyaz manga kareleri otomatik olarak akar.

---

## 🕹️ Kontroller

| Tuş / Eylem | İşlev |
| :--- | :--- |
| **Fare Hareketi** | Etrafa bakma ve nişan alma |
| **Sol Tık** | Ateş etme |
| **Sağ Tık (Basılı Tut)** | Dürbün / Yakınlaştırma açma |
| **R Tuşu** | Şarjör yenileme (12 Mermi) |

---

## 🚀 Kurulum ve Çalıştırma

Herhangi bir kurulum veya sunucu gerektirmez:

1. Repoyu bilgisayarınıza indirin veya klonlayın:
   ```bash
   git clone https://github.com/kullanici-adin/suikastci-oyunu.git
   ```
2. İndirdiğiniz klasördeki `.html` oyun dosyasını herhangi bir modern web tarayıcısında (Chrome, Edge, Firefox vb.) çift tıklayarak açın.
3. **"GÖREVE BAŞLA (SESLİ)"** butonuna tıklayarak oyuna başlayın.

---

## 🗺️ Yol Haritası (Güncelleme Planı)

* [x] **Aşama 1:** Silah tutuşu, geri tepme, şarjör ve dürbün mekaniği
* [x] **Aşama 2:** 1. şahıs kamera, arkası dönük hedefler, nefes/silah sesleri ve 1. Bölüm otomatik manga sahnesi
* [ ] **Aşama 3 (Yakında):** 2. Bölüm manga devamı (araba içi diyaloglar, yeni hedef dosyası ve yeni görev mekanı)
* [ ] **Aşama 4:** Farklı silahlar, zaman baskısı ve yakalanma riski mekanikleri

---

## 🛠️ Kullanılan Teknolojiler

* **HTML5 & CSS3** (Arayüz, grid tabanlı manga panelleri ve animasyonlar)
* **Vanilla JavaScript (Canvas API)** (Oyun döngüsü, 1. şahıs kamera, çizimler)
* **Web Audio API** (Gerçek zamanlı sentezlenen silah, nefes ve ortam sesleri)
