# Versiyalash qoidasi

Bu loyihada versiya (`patch`/`minor`/`major`) qo'lda emas, **commit xabarlaridan avtomatik** hisoblanadi ([semantic-release](https://semantic-release.gitbook.io/) orqali, `master`ga har push'da GitHub Actions ichida ishlaydi — `.github/workflows/release.yml`).

Buning uchun har bir commit xabari [Conventional Commits](https://www.conventionalcommits.org/) formatida yozilishi shart:

```
<tur>[ixtiyoriy qamrov]: <qisqa tavsif>

[ixtiyoriy batafsil tavsif]

[ixtiyoriy footer]
```

## Turlar va ular qaysi versiyani ko'taradi

| Commit turi | Versiya | Misol |
|---|---|---|
| `fix:` | **patch** (1.0.0 → 1.0.1) | `fix: .zr-btn-light sahifa foniga singib ko'rinmay qolishi` |
| `feat:` | **minor** (1.0.0 → 1.1.0) | `feat: .zr-badge komponenti qo'shildi` |
| `feat!:` yoki footer'da `BREAKING CHANGE:` | **major** (1.0.0 → 2.0.0) | `feat!: .zr-btn-outline-* class'lari .zr-btn-ghost-* ga o'zgartirildi` |
| `docs:`, `chore:`, `style:`, `refactor:`, `test:` | versiya ko'tarilmaydi | `docs: README yangilandi` |

**Muhim:** turni tanlashda commit necha qatorni o'zgartirganiga emas, balki **paket foydalanuvchisiga ta'siriga** qarang:

- Mavjud class/token nomi yoki xatti-harakati buziladigan har qanday o'zgarish — hajmidan qat'i nazar — **major** (`!` bilan yoki `BREAKING CHANGE:` footer bilan belgilang).
- Eski kodni buzmaydigan yangi class/komponent/token — **minor**.
- Tashqi API o'zgarmaydigan tuzatish (vizual bug, xato hisoblash va h.k.) — **patch**.

## Release qanday ishlaydi

1. `master`ga push qilinganda GitHub Actions `semantic-release`ni ishga tushiradi.
2. U oxirgi tag'dan beri barcha commit'larni o'qib, eng yuqori darajadagi o'zgarishni aniqlaydi (bitta ham `feat` bo'lsa — minor, bitta ham breaking bo'lsa — major, aks holda patch).
3. `package.json`dagi versiyani ko'taradi, `CHANGELOG.md`ni yangilaydi, git tag yaratadi, GitHub Release ochadi va `npm publish` qiladi — hammasi avtomatik.
4. Agar push qilingan commit'lar orasida `fix`/`feat` bo'lmasa (masalan faqat `docs`/`chore`), yangi versiya chiqarilmaydi.

Shuning uchun qo'lda `npm version` yoki `npm publish` ishlatish **kerak emas** — shunchaki to'g'ri prefiks bilan commit yozib, `master`ga push qilish yetarli.
