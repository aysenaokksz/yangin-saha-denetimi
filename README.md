# Yangın Saha Denetimi

Bina Yangın Yönetmeliği'ne (RG 27.11.2026, Sayı 33443) göre hazırlanmış, telefon ve tablette çalışan saha denetim uygulaması. 50 bölüm ve 205 kontrol sorusu içerir.

## Özellikler
- Her soru için Uygun / Uygun Değil / Kısmen Uygun / Uygulaması Yok seçimi
- Bulgu, sorumlu, termin tarihi ve kameradan fotoğraf ekleme
- Kapakta skor özeti ve bölüm bazında uygunluk oranları
- Excel ve fotoğraflı rapor (HTML, tarayıcıdan PDF olarak yazdırılabilir) dışa aktarma
- Yedek alma ve yedekten yükleme (JSON)

## Veri
Sunucu yoktur. Denetimler ve fotoğraflar, uygulamanın açıldığı cihazın tarayıcısında (IndexedDB) saklanır. Başka cihaza taşımak için "Yedek al" ile dosya oluşturup diğer cihazda "Yedekten yükle" kullanılır. Tarayıcı verileri silinirse kayıtlar da silinir, bu yüzden düzenli yedek alın.

## Dosyalar
- `index.html` – uygulamanın tamamı
- `manifest.webmanifest`, `icon.svg`, `icon-192.png`, `icon-512.png` – ana ekrana ekleme için
