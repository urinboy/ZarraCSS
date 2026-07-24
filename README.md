# ZarraCSS

Yengil, modulli va CSS Custom Properties asosidagi utility-first CSS framework. **ZarraJS** bilan tandem ishlash uchun mo'ljallangan: ZarraCSS faqat ko'rinishni (`.zr-modal`, `.zr-dropdown`) beradi, ochilib-yopilish mantig'ini ZarraJS boshqaradi.

## O'rnatish va build

```bash
npm install
npm run build   # src/zarra.scss -> dist/zarra.min.css (bir martalik)
npm run watch    # o'zgarishlarni kuzatib, avtomatik qayta build qiladi
```

`dist/zarra.min.css` — sahifangizga ulanadigan yagona fayl:

```html
<link rel="stylesheet" href="dist/zarra.min.css" />
```

Demo/test uchun `index.html`ni brauzerda oching (masalan `npx serve .`).

## Versiyalash va nashr qilish

Versiyalar qo'lda emas, commit xabarlaridan avtomatik hisoblanadi va `master`ga push qilinganda GitHub Actions orqali npm'ga avtomatik nashr qilinadi. Qoida va ishlash tartibi: [CONTRIBUTING.md](./CONTRIBUTING.md).

## Papka strukturasi

```
src/
├── abstracts/     # Faqat Sass — token xaritalari, funksiyalar, mixinlar (CSS chiqarmaydi)
├── base/          # :root token'lari (CSS Custom Properties) va reset
├── utilities/      # zr-d-flex, zr-p-2 kabi bitta-vazifali class'lar
├── components/    # .zr-btn, .zr-card kabi tayyor UI bo'laklari
└── zarra.scss      # Bosh fayl — hammasini shu yerda bog'laydi
```

Muhim: rang/spacing/radius/font-size qiymatlari **faqat** `abstracts/_variables.scss`da e'lon qilinadi. `base/_root.scss` ularni `--zr-*` CSS o'zgaruvchilariga aylantiradi, utilities va components esa doim shu o'zgaruvchilarga murojaat qiladi — xom qiymatga emas.

## Token'lar (CSS Custom Properties)

| Guruh | O'zgaruvchilar |
|---|---|
| Ranglar | `--zr-primary`, `--zr-success`, `--zr-danger`, `--zr-warning`, `--zr-dark`, `--zr-light` |
| Spacing | `--zr-space-0` ... `--zr-space-5` |
| Radius | `--zr-radius-sm`, `--zr-radius-md`, `--zr-radius-lg`, `--zr-radius-full` |
| Typography | `--zr-font-family`, `--zr-font-size-sm/base/lg/xl`, `--zr-line-height-base` |
| Semantik | `--zr-body-bg` (= `--zr-light`), `--zr-body-color` (= `--zr-dark`) |

Bu o'zgaruvchilarni loyihangizda `:root` orqali qayta belgilasangiz (masalan dark-mode uchun), butun framework avtomatik moslashadi.

## Utility class'lar

| Kategoriya | Class'lar |
|---|---|
| Display | `.zr-d-block`, `.zr-d-inline-block`, `.zr-d-flex`, `.zr-d-grid`, `.zr-d-none` |
| Flex | `.zr-justify-start/center/between/end`, `.zr-items-start/center/end`, `.zr-gap-0`...`.zr-gap-5` |
| Spacing | `.zr-m{t\|r\|b\|l\|x\|y}?-0`...`-5` (margin), `.zr-p{t\|r\|b\|l\|x\|y}?-0`...`-5` (padding) |
| Typography | `.zr-text-left/center/right`, `.zr-font-bold`, `.zr-text-sm/base/lg/xl` |

Masalan: `.zr-mt-2` = `margin-top: var(--zr-space-2)`, `.zr-px-3` = chap+o'ng `padding: var(--zr-space-3)`.

## Komponentlar

- **`.zr-btn`** + `.zr-btn-primary/success/danger/warning/dark/light` — `disabled` holatini qo'llab-quvvatlaydi.
- **`.zr-form-control`** — matn input/textarea/select uchun, `:focus` va `:disabled` holatlari bilan.
- **`.zr-card`** — kontentni ajratish uchun oddiy boks.
- **`.zr-modal`** / **`.zr-modal-content`** — markazlashgan overlay. Ochish uchun JS orqali `.zr-modal`ga `.is-open` klassini qo'shing.
- **`.zr-dropdown`** / **`.zr-dropdown-menu`** / **`.zr-dropdown-item`** — trigger nisbiy joylashgan, menyu esa `position: absolute`. Ochish uchun `.zr-dropdown-menu`ga `.is-open` qo'shing.

`.is-open` — ZarraCSS bilan ZarraJS o'rtasidagi yagona shartnoma: CSS faqat shu klassga reaksiya qiladi, ochish/yopish logikasi butunlay JS tomonda.

## Brauzer talabi

Komponentlar `color-mix()` CSS funksiyasidan foydalanadi (chegara/soyalarni tokenlardan hosil qilish uchun, yangi xom rang qo'shmasdan) — shuning uchun zamonaviy brauzerlar kerak (Chrome 111+, Firefox 113+, Safari 16.2+).
