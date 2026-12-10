# 💼 Cvičení: Osobní portfolio (závěrečný projekt)

Vytvoř responzivní webové stránky – portfolio, kde se představíš a ukážeš své projekty.

---

## 🎯 Cíl

- Spojit vše, co ses naučil: HTML, CSS, Flexbox, Grid, responzivitu
- Výsledná stránka musí vypadat dobře **na mobilu i na počítači**

---

## 🧾 Zadání

### Struktura

Web bude mít **alespoň 2 stránky** propojené menu:

- `index.html` – úvodní stránka
- `kontakt.html` – kontaktní formulář

```
portfolio/
├── index.html
├── kontakt.html
├── css/
│   └── style.css
└── obrazky/
```

### Úvodní stránka

1. **Hlavička** – logo/jméno vlevo, navigace vpravo (Flexbox). Hlavička zůstane při scrollování nahoře (`position: sticky`).
2. **Hero sekce** – velký nadpis, podnadpis a tlačítko, pozadí s obrázkem nebo gradientem.
3. **O mně** – fotka a text vedle sebe (na mobilu pod sebou).
4. **Projekty** – mřížka alespoň **6 karet** (Grid). Každá karta má obrázek, název a krátký popis.
5. **Dovednosti** – seznam dovedností (např. HTML, CSS, Python).
6. **Zápatí** – kontakt a copyright.

### Kontaktní stránka

- Formulář: jméno, e-mail, předmět (`select`), zpráva, tlačítko Odeslat
- Stejná hlavička a zápatí jako na úvodní stránce

### Responzivita

| Šířka obrazovky | Karty projektů v řádku | Menu         |
|-----------------|------------------------|--------------|
| do 600px        | 1                      | pod logem    |
| 600–1000px      | 2                      | vedle loga   |
| od 1000px       | 3                      | vedle loga   |

---

## 💡 Tipy

- Barvy si vyber na [https://coolors.co](https://coolors.co) a ulož je do **CSS proměnných** (`:root`)
- Pro karty projektů zkus `grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));`
- Obrázky zdarma najdeš na [https://unsplash.com](https://unsplash.com)
- Testuj v režimu zařízení (`F12` → `Ctrl+Shift+M`)

---

## 🎯 Bonus

- Karty projektů se při najetí myší zvednou a zvětší stín
- Hero nadpis se při načtení stránky plynule objeví (`@keyframes`)
- Odkaz na aktuální stránku v menu bude zvýrazněný (třída `.aktivni`)
- Zveřejni web zdarma přes **GitHub Pages** ([návod](../../04-zverejneni/github-pages.md))

---

## ✅ Hodnocení

| Kritérium                                         | Body |
|---------------------------------------------------|------|
| Správná struktura HTML a sémantické značky        | 20   |
| Externí CSS, přehledný a okomentovaný kód         | 15   |
| Hlavička a menu (Flexbox, sticky)                 | 15   |
| Mřížka projektů (Grid)                            | 15   |
| Responzivita (mobil / tablet / počítač)           | 20   |
| Kontaktní formulář                                | 10   |
| Celkový dojem a vlastní nápady                    | 5    |
| **Celkem**                                        | **100** |

---

## 🧪 Shrnutí, co si procvičíš

- Vícestránkový web a relativní odkazy
- Flexbox, Grid a pozicování
- Media queries a mobile first přístup
- Přechody, animace a CSS proměnné
