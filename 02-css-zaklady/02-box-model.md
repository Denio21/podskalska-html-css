# 📦 Box model

Každý element na stránce je pro prohlížeč **obdélník (krabice)**. Pochopení box modelu je nejdůležitější krok k tomu, abys uměl prvky na stránce správně rozmístit.

---

## 🧊 Z čeho se krabice skládá

```
┌──────────────────────────────────────┐
│               margin                 │  ← vnější okraj (průhledný)
│   ┌──────────────────────────────┐   │
│   │           border             │   │  ← rámeček
│   │   ┌──────────────────────┐   │   │
│   │   │       padding        │   │   │  ← vnitřní okraj
│   │   │   ┌──────────────┐   │   │   │
│   │   │   │   content    │   │   │   │  ← obsah (text, obrázek)
│   │   │   └──────────────┘   │   │   │
│   │   └──────────────────────┘   │   │
│   └──────────────────────────────┘   │
└──────────────────────────────────────┘
```

| Část       | Význam                                                       |
|------------|--------------------------------------------------------------|
| `content`  | samotný obsah, velikost určuje `width` a `height`            |
| `padding`  | mezera **mezi obsahem a rámečkem** (má barvu pozadí)         |
| `border`   | rámeček                                                      |
| `margin`   | mezera **mezi rámečkem a okolními prvky** (průhledná)        |

> 💡 Box model uvidíš ve vývojářských nástrojích prohlížeče (`F12` → záložka **Elements** → **Computed**).

---

## 📐 Šířka a výška

```css
.karta {
    width: 300px;
    height: 200px;
    max-width: 100%;   /* nikdy nebude širší než rodič */
}
```

---

## ↔️ Padding a margin

```css
.box {
    padding: 20px;                  /* všechny 4 strany */
    padding: 10px 20px;             /* nahoře+dole | vlevo+vpravo */
    padding: 10px 20px 30px 40px;   /* nahoře | vpravo | dole | vlevo (po směru hodin) */
    padding-top: 10px;              /* jen jedna strana */

    margin: 20px;                   /* funguje úplně stejně */
    margin-bottom: 30px;
}
```

### Vycentrování bloku

```css
.obsah {
    width: 800px;
    margin: 0 auto;   /* nahoře/dole 0, vlevo/vpravo automaticky = na střed */
}
```

---

## 🔲 Rámeček (border)

```css
.box {
    border: 2px solid black;     /* tloušťka | styl | barva */
    border-radius: 10px;         /* zaoblené rohy */
}

.kruh {
    width: 100px;
    height: 100px;
    border-radius: 50%;          /* kruh */
}
```

Styly rámečku: `solid`, `dashed`, `dotted`, `double`, `none`.

---

## ⚠️ `box-sizing: border-box`

Ve výchozím stavu se `padding` a `border` **přičítají** k šířce:

```css
.box {
    width: 200px;
    padding: 20px;
    border: 5px solid black;
    /* skutečná šířka = 200 + 2×20 + 2×5 = 250px 😱 */
}
```

S `border-box` je šířka opravdu taková, jakou napíšeš:

```css
* {
    box-sizing: border-box;   /* dej na začátek každého CSS souboru */
}
```

Často se na začátek CSS dává i tzv. **reset**:

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```

---

## 👁 Vlastnost `display`

| Hodnota         | Chování                                                         |
|-----------------|-----------------------------------------------------------------|
| `block`         | nový řádek, celá šířka, lze nastavit width/height               |
| `inline`        | v řádku, **nelze** nastavit width/height                        |
| `inline-block`  | v řádku, ale **lze** nastavit width/height a padding            |
| `none`          | element se úplně skryje                                         |
| `flex` / `grid` | rozvržení potomků (viz pokročilé lekce)                         |

```css
nav li {
    display: inline-block;   /* položky menu vedle sebe */
}
```

---

## 🧪 Praktický příklad – karta

```html
<div class="karta">
    <h2>Eva Nováková</h2>
    <p>Studentka 1A, ráda programuje a kreslí.</p>
</div>
```

```css
* {
    box-sizing: border-box;
}

.karta {
    width: 300px;
    margin: 40px auto;
    padding: 20px;
    border: 1px solid #ddd;
    border-radius: 12px;
    background-color: white;
}
```

---

## ℹ️ Shrnutí

- Každý element je krabice: **content → padding → border → margin**
- `padding` = vnitřní mezera, `margin` = vnější mezera
- `margin: 0 auto` vycentruje blok s danou šířkou
- `box-sizing: border-box` zjednoduší počítání šířek
- `display` určuje, jak se element chová (block, inline, inline-block, none)
