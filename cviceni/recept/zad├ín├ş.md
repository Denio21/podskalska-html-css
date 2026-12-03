# 🍰 Cvičení: Stránka s receptem

Vytvoř stránku s receptem na své oblíbené jídlo a nastyluj ji pomocí CSS.

---

## 🧾 Zadání

### HTML (`index.html`)

1. Použij sémantické značky: `<header>`, `<main>`, `<footer>`.
2. V `<header>` bude **název receptu** (`<h1>`) a krátký popis.
3. V `<main>`:
   - **obrázek** jídla (s `alt`)
   - **tabulka** se základními informacemi: doba přípravy, počet porcí, obtížnost
   - sekce **Ingredience** – nečíslovaný seznam
   - sekce **Postup** – číslovaný seznam
4. V `<footer>` bude autor a zdroj receptu (odkaz).

### CSS (`css/style.css`)

1. CSS připoj jako **externí soubor**.
2. Nastav pro celou stránku:
   - písmo z **Google Fonts**
   - barvu pozadí a barvu textu
   - `line-height` pro lepší čitelnost
3. Obsah stránky omez na šířku max. `800px` a **vycentruj** ho (`margin: 0 auto`).
4. Tabulka bude mít **ohraničení** a záhlaví s barevným pozadím.
5. Obrázek nesmí přetéct (`max-width: 100%`) a bude mít **zaoblené rohy**.
6. Sekce Ingredience a Postup budou ve **„kartách“** – bílé pozadí, `padding`, `border-radius`, `box-shadow`.

---

## 🔁 Ukázka vzhledu

```
┌──────────────────────────────────────┐
│        BÁBOVKA OD BABIČKY            │
│   Nadýchaná bábovka na neděli        │
├──────────────────────────────────────┤
│   [ obrázek bábovky ]                │
│                                      │
│  ┌──────────┬──────────┬──────────┐  │
│  │ Příprava │ Porce    │ Obtížnost│  │
│  │ 60 min   │ 8        │ snadná   │  │
│  └──────────┴──────────┴──────────┘  │
│                                      │
│  ┌ Ingredience ───────────────────┐  │
│  │ • 250 g mouky                  │  │
│  │ • 3 vejce ...                  │  │
│  └────────────────────────────────┘  │
│  ┌ Postup ────────────────────────┐  │
│  │ 1. Předehřej troubu...         │  │
│  └────────────────────────────────┘  │
├──────────────────────────────────────┤
│        © 2026 Eva, 1B                │
└──────────────────────────────────────┘
```

---

## 💡 Tipy

- Na začátek CSS dej `* { box-sizing: border-box; }`
- Pro karty si vytvoř třídu `.karta` a použij ji dvakrát
- `border-collapse: collapse;` udělá z dvojitých čar tabulky jednoduché
- Zkus `tr:nth-child(even)` pro střídavé barvy řádků

---

## 🎯 Bonus

- Ingredience a Postup dej **vedle sebe** pomocí Flexboxu
- Při najetí myší se karta jemně zvedne (`transition` + `transform`)
- Na mobilu budou karty pod sebou (media query)

---

## 🧪 Shrnutí, co si procvičíš

- Sémantické značky, tabulky a seznamy
- Připojení externího CSS a Google Fonts
- Selektory, barvy, text a box model
