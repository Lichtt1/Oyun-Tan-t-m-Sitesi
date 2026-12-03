# Oyun Tanıtım Portalı

Not: Ai'dan yardım alınmıştır.

**BLM2537 Açık Kaynaklı Web Programlama: Dönem Projesi (2026–2027 Güz)**

Sevdiğim üç oyunu (**Elden Ring**, **Cyberpunk 2077** ve **The Witcher 3**) tanıtan bir web sitesi. Ziyaretçiler oyunların konusunu, özelliklerini, oyun içi ekran görüntülerini ve karakter sınıflarını inceleyebilir, sistem gereksinimlerini karşılaştırabilir ve oyunlara puan verip yorum yazabilir.

🎬   **Video:** [1. hafta tanıtım videosu](https://drive.google.com/file/d/1HfenD-UO3b42gtnoXb2LIkhmQoaIq0Lw/view?usp=drive_link)
      **Video:** [2. ve 3. hafta tanıtım videosu](https://drive.google.com/file/d/1hSJ4eZRfm6d-Q7b4lSqna7KldpNfwJY7/view?usp=drive_link)
      **Video:** [4. hafta tanıtım videosu](https://drive.google.com/file/d/1p3v1OxCpz_ZHH2jA0RUv1d_SfvOKyQpv/view?usp=drive_link)
      **Video:** [5. hafta tanıtım videosu](https://drive.google.com/file/d/165NmoOk2qAhSHJwhAYTshKvLCXi3UULf/view?usp=drive_link)

---

## Kullanılan Teknolojiler

| Başlık | Seçim |
|---|---|
| Temel teknolojiler | HTML, CSS, JavaScript |
| Veri saklama | localStorage (tarayıcıda) |
| JavaScript ile yönetilecek veri | Oyuncu yorumları ve puanları (ekleme, listeleme, güncelleme, silme) |
| Harici API | Yok |
| Sunucu tarafı | Yok |
| CSS çerçevesi / kütüphane | Yok (harici `stil.css`, Flexbox ve Grid) |

---

## Sayfalar

| Sayfa | İçerik |
|---|---|
| `index.html` | Ana sayfa ve Elden Ring tanıtımı: özellikler, galeri, karakterler |
| `cyberpunk.html` | Cyberpunk 2077 tanıtımı: özellikler, galeri, karakterler |
| `witcher.html` | The Witcher 3 tanıtımı: özellikler, galeri, karakterler |
| `gereksinimler.html` | Üç oyunun minimum ve önerilen sistem gereksinimlerini karşılaştıran tablolar |
| `incelemeler.html` | Oyunlara puan (0–100) ve yorum ekleme formu, kaydedilen yorumların tablosu |

Tüm sayfalar üst menü ile birbirine bağlıdır. Her oyun sayfası kendi renk temasını kullanır: Elden Ring altın, Cyberpunk neon sarı, Witcher kırmızı.

---

## Şu Anki Durum

✅ Tamamlanan haftalar: **1–5**. Site HTML ve CSS olarak hazır, telefon ve tablete uyumlu. JavaScript kısmı sonraki haftalarda eklenecek.

| Hafta | Yapılacak iş | Durum |
|---|---|---|
| 1 | Konu, GitHub deposu, klasörler ve `index.html` | ✅ |
| 2 | `cyberpunk.html`, `witcher.html`, resimler ve üst menü | ✅ |
| 3 | `gereksinimler.html` tablosu ve `incelemeler.html` formu | ✅ |
| 4 | `stil.css`: renkler, yazı tipleri, kapak alanı, Flexbox menü | ✅ |
| 5 | Grid/Flexbox kartlar, tablo ve form stilleri, `@media` mobil uyum | ✅ |
| 6 | `uygulama.js`: DOM ile tıklama ve resim değiştirme | ⏳ |
| 7 | Yorum formu doğrulaması (boş alan, puan 0–100) ve uyarı mesajı | ⏳ |
| 8 | Yorumları localStorage'a kaydetme ve tabloda listeleme | ⏳ |
| 9 | Yorum düzenleme ve silme, son kontroller | ⏳ |

---

## Nasıl Çalıştırılır?

1. Depoyu bilgisayarına indir:
   ```bash
   git clone https://github.com/Lichtt1/Oyun-Tan-t-m-Sitesi.git
   ```
2. Klasörün içine gir.
3. `index.html` dosyasını tarayıcıda aç (veya VS Code'da **Live Server** eklentisiyle **Go Live** düğmesine bas).

Başka bir şey kurmaya gerek yok.

---

## Klasör Yapısı

```
Oyun-Tan-t-m-Sitesi/
├── css/
│   └── stil.css
├── img/
│   ├── logo.svg
│   ├── elden-kapak.png
│   ├── elden-galeri-1.jpg … elden-galeri-3.jpg
│   ├── elden-ring-class-*.jpg        (5 karakter resmi)
│   ├── cyberpunk-kapak.jpg
│   ├── cyberpunk-galeri-1.jpg … cyberpunk-galeri-3.jpg
│   ├── cyberpunk-*.jpg               (5 karakter resmi)
│   ├── witcher-kapak.jpg
│   ├── witcher-galeri-1.jpg … witcher-galeri-3.jpg
│   └── witcher-*.jpg                 (5 karakter resmi)
├── index.html
├── cyberpunk.html
├── witcher.html
├── gereksinimler.html
├── incelemeler.html
└── README.md
```
