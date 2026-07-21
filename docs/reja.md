**ZarraCSS** nomi juda zo‘r tanlov — **ZarraJS** bilan ajoyib tandem bo‘ladi. CSS framework yaratishda eng katta xato birdaniga class’larni yozib ketishdir. Chunki keyinchalik arxitekturani o‘zgartirish juda qiyin bo‘ladi.

Hajmi juda kichik va tizimli loyiha bo‘lishi uchun ishni aniq bosqichma-bosqich reja asosida boshlash kerak. Quyida ZarraCSS’ni noldan boshlash bo‘yicha strategik reja:

### 1-bosqich: Loyiha strukturasini va asboblarini sozlash

Dastlab kodni tartibli yozish va yakunda hajmini siqish (minify) uchun muhit tayyorlab olasiz.

* **Asbob tanlash:** Loyihani toza CSS’da emas, **Sass (SCSS)** da yozishni maslahat beraman. SCSS sizga o‘zgaruvchilar, sikllar (masalan, padding va marginlarni avtomat yaratish uchun) va kodni modullarga bo‘lish imkonini beradi.
* **Build script:** `package.json` faylini ochib, yozilgan SCSS kodni siqilgan (minified) bitta `zarra.min.css` fayliga aylantiradigan kichik komanda (masalan, `sass --style=compressed`) sozlab olasiz.

### 2-bosqich: Dizayn tizimi va o‘zgaruvchilar (Design Tokens)

ZarraCSS’ning asosi — uning CSS o‘zgaruvchilari (Custom Properties) bo‘ladi. Eng birinchi faylingizda standart o‘lchamlar va ranglarni belgilab olasiz:

* **Ranglar palitrasi:** Ko‘p emas, faqat eng keraklilari (`--zr-primary`, `--zr-success`, `--zr-danger`, `--zr-dark`, `--zr-light`).
* **O‘lchamlar (Spacing):** Padding va marginlar uchun cheklangan o‘lchovlar (`--zr-space-1: 0.25rem;`, `--zr-space-2: 0.5rem;` va hokazo).
* **Border Radius:** Bir xillikni saqlash uchun (`--zr-radius-sm`, `--zr-radius-md`).

### 3-bosqich: Base va Reset (Zamin yaratish)

Barcha brauzerlar elementlarni bir xil ko‘rsatishi uchun minimal "Reset" kodini yozasiz.

* Barcha elementlarga `box-sizing: border-box` berish.
* `body` uchun standart shrift, fon rangi va matn rangini yuqoridagi o‘zgaruvchilarga bog‘lash.

### 4-bosqich: Utility Class’larni generatsiya qilish (Eng muhim qism)

Hajm kichik bo‘lishi uchun faqat eng kerakli utility class’larni yaratamiz. SCSS’dagi `@each` sikllari orqali ranglar va o‘lchamlarni avtomat class’larga aylantirasiz:

* **Layout:** `.d-flex`, `.d-grid`, `.d-block`, `.d-none`.
* **Flex/Grid:** `.justify-between`, `.items-center`, `.gap-1` dan `.gap-5` gacha.
* **Spacing:** `.m-1` (margin), `.p-1` (padding), `.mt-2` (margin-top). Tailwind’gacha bo‘lgan qisqartmalarni o‘zingiz xohlagandek o‘ta qisqa qiling.
* **Typography:** `.text-center`, `.font-bold`, `.text-sm`, `.text-xl`.

### 5-bosqich: Core (Asosiy) Komponentlar

Utility’lar tayyor bo‘lgach, Bootstrap uslubidagi, lekin o‘ta yengil komponentlarni yozasiz. Ular ichida murakkab mantiq bo‘lmaydi, faqat vizual ko‘rinish:

* `.btn` va uning turlari (`.btn-primary`, `.btn-success`).
* `.form-control` (chiroyli va sodda inputlar).
* `.card` (kontentlarni ajratish uchun boks).
* `.modal` va `.dropdown` (bularning faqat ko‘rinishi bo‘ladi, ochilib-yopilishini **ZarraJS** boshqaradi).

### 6-bosqich: Test va Hujjatlashtirish (Documentation)

* Bitta `index.html` fayli ochib, barcha yaratgan class va komponentlaringizni yozib chiqasiz va brauzerda qanday ko‘rinayotganini, responsive (mobil qurilmalarga mosligi) holatini tekshirasiz.
* Kodni GitHub’ga yuklab, README fayliga qaysi class nima ish qilishini qisqacha yozib qo‘yasiz.

---

**Ishni bugunning o‘zidayoq nimadan boshlash kerak?**

Hozir kompyuteringizda bitta papka oching, ichiga `index.html` va `zarra.css` (yoki scss) fayllarini yarating. `index.html` ichiga 3 xil tugma (`<button>`) va bitta input joylashtiring. Keyin esa `zarra.css` faylida CSS o‘zgaruvchilarini e’lon qilib, o‘sha tugmalarni o‘zingiz tasavvur qilgan eng chiroyli va qisqa class’lar bilan bezashni boshlang.

Ilk g‘ishtni qo‘yishga tayyor bo‘lsangiz, birinchi bo‘lib aynan qaysi komponent yoki utility tizimining kod arxitekturasini birgalikda chizib chiqamiz?