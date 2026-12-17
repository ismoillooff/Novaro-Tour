<div align="center">

# NOVARO TOUR

### Turizm kompaniyasi uchun ko‘p sahifali statik veb-sayt

![HTML](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Deploy](https://img.shields.io/badge/Deploy-static-1EB53A)

[Sayt](https://novaro-tour.uz) · [Dasturchi](https://t.me/ismoillooff)

</div>

---

## 📖 Loyiha haqida

Novaro Tour turizm yo‘nalishlari, turlar, kompaniya, jamoa va aloqa sahifalarini ko‘rsatadigan HTML/CSS/JavaScript sayt. Manba fayllari tayyor statik ko‘rinishda; majburiy npm build yoki server ilovasi yo‘q.

Repo saytdagi sahifalar, uslublar, JavaScript va statik assetlarni o‘z ichiga oladi. Backend buyurtma qabul qilish yoki to‘lov tizimi ushbu manbada tasdiqlanmagan; formaning ko‘rinishi uning serverda qayta ishlanishini anglatmaydi.

## 🧭 Mundarija

- [Sahifalar](#-sahifalar)
- [Tuzilma](#-tuzilma)
- [Lokal ko‘rish](#-lokal-korish)
- [Kontentni o‘zgartirish](#-kontentni-ozgartirish)
- [Deploy](#-deploy)
- [Tekshiruv](#-tekshiruv)
- [Aloqa](#-dasturchi-va-huquqlar)

## 🗺 Sahifalar

| Fayl | Sahifa |
|---|---|
| `index.html` | Bosh sahifa |
| `about-us.html` | Kompaniya haqida |
| `team.html` | Jamoa |
| `contact-us.html` | Aloqa |
| `gallery.html` | Galereya |
| `blog.html`, `blog-details.html` | Blog ro‘yxati va maqola |
| `tour-destination-v1.html` … `v3.html` | Yo‘nalish taqdimot variantlari |
| `single-destination.html` | Yo‘nalish tafsiloti |
| `tour-single.html` | Tur tafsiloti |
| `archieve-tour.html` | Tur arxivi; fayl nomidagi mavjud yozilish saqlangan |

## 📁 Tuzilma

```text
*.html       Sayt sahifalari
app/         Sayt CSS va JavaScript resurslari
assets/      Rasmlar va boshqa statik materiallar
README.md    O‘rnatish va kontent bo‘yicha qo‘llanma
```

## 🚀 Lokal ko‘rish

Python 3 yordamida oddiy statik server yetarli:

```bash
git clone https://github.com/ismoillooff/Novaro-Tour.git
cd Novaro-Tour
python3 -m http.server 4173 --bind 127.0.0.1
```

Brauzerda `http://127.0.0.1:4173/` ni oching. Fayllarni `file://` orqali ochish o‘rniga HTTP server ishlatish havolalar va resurslarni production’ga yaqin tekshirishga yordam beradi.

## 📝 Kontentni o‘zgartirish

- Matnlar tegishli HTML sahifada yozilgan.
- Umumiy header/footer o‘zgarsa boshqa sahifalardagi nusxalarini ham tekshiring.
- Rasm yo‘lini o‘zgartirganda fayl nomidagi katta-kichik harflarni saqlang: Linux hosting bunga sezgir.
- Kontakt, narx, tur sanasi va takliflarni kompaniya tasdiqlagan qiymatlar bilan yangilang.
- Forma uchun backend kerak bo‘lsa uning endpointi, tekshiruvi va xatolik holatlari alohida ishlab chiqiladi.

## 🌍 Deploy

Nginx root’iga repo tarkibini joylashtiring. Amaldagi sayt `/var/www/novaro-tour.uz` dan xizmat qiladi; `www.novaro-tour.uz` asosiy domenga yo‘naltiriladi.

```nginx
server {
    listen 80;
    server_name novaro-tour.uz www.novaro-tour.uz;
    root /var/www/novaro-tour.uz;
    index index.html;
    location / { try_files $uri $uri/ =404; }
}
```

Bu HTTP uchun minimal namuna. Production’da sertifikat o‘rnating va HTTP’dan HTTPS’ga yo‘naltirishni sozlang. Sayt uchun doimiy Node yoki Python jarayoni talab qilinmaydi.

## 🧪 Tekshiruv

Har bir HTML sahifani, menyu havolalarini, mobil ko‘rinishni, CSS/JS va rasmlarni tekshiring. Brauzer Network oynasida 404 bo‘lmasligi kerak. Ushbu repo uchun avtomatlashtirilgan test yoki build tizimi e’lon qilinmagan.

## 🤝 Dasturchi va huquqlar

**Hayotbek Ismoilov — Ismoillooff** · [Portfolio](https://ismoillooff.uz/uz) · [Telegram](https://t.me/ismoillooff) · [GitHub](https://github.com/ismoillooff) · [Instagram](https://instagram.com/ismoillooff)

Novaro Tour brendi va fotosuratlar tegishli egalariga tegishli. Uchinchi tomon kutubxonalarining mavjud litsenziya yozuvlarini saqlang; kod va dizaynni qayta ishlatish shartlarini muallif bilan kelishing.
