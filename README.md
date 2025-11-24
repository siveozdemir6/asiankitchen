🍜 Asian Kitchen’s Menu

JavaScript ile Dinamik Menü Filtreleme – Ödev 3

Bu proje, uzak doğu mutfağına ait yemeklerin listelendiği modern bir menü uygulamasıdır. HTML ve CSS dosyaları hazır olarak verilmiş olup, JavaScript tarafı tamamen dinamik olarak yazılmıştır.
Kullanıcı, kategori butonlarına tıklayarak menüdeki öğeleri filtreleyebilir.

🚀 Özellikler

Menü verileri JavaScript içinde bir array olarak tanımlandı.

Her menü öğesi şu özellikleri içeriyor:
id, title, category, price, img, desc

Kategoriler reduce() yöntemiyle dinamik olarak oluşturuldu.

Menü kartları map() ile HTML'e dönüştürülüp ekrana basıldı.

Sayfa yüklenir yüklenmez tüm öğeler listeleniyor.

Kategori butonları tıklandığında yalnızca seçilen kategori gösteriliyor.

Modern, responsive ve sade tasarım.


📁 Kullanılan Dosyalar
📦 asian-kitchen-menu
 ┣ 📄 index.html
 ┣ 📄 style.css
 ┗ 📄 app.js

🧠 Kullanılan JavaScript Yöntemleri
✔ map()

Menüdeki her item üzerinde gezip HTML şablonuna dönüştürmek için:

menuItems.map(item => {
  return `<article> ... </article>`
})

✔ reduce()

Kategori butonlarını tekrar etmeyecek şekilde üretmek için:

const categories = menu.reduce((values, item) => {
  if (!values.includes(item.category)) values.push(item.category);
  return values;
}, ["All"]);

✔ filter()

Kategori seçildiğinde sadece ilgili yemekleri göstermek için:

menu.filter(item => item.category === selectedCategory)

🎨 Tasarım

Modern kart tasarımı

Yumuşak gölgeler

Renk paleti uzak doğu tonlarına uygun

Responsive grid yapısı

Google Fonts: Great Vibes, Zilla Slab

🔧 Nasıl Çalıştırılır?

Projeyi bilgisayarına indir.

Klasördeki index.html dosyasını tarayıcıda aç.

Menü filtreleme butonlarını kullanarak kategoriler arasında gezinebilirsin.
