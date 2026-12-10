# 🌈 Barvy, text a písma

V této lekci se naučíš měnit barvy, písma a vzhled textu.

---

## 🎨 Zápis barev

```css
h1 { color: tomato; }                   /* název barvy */
h2 { color: #ff6347; }                  /* HEX zápis */
h3 { color: rgb(255, 99, 71); }         /* RGB (červená, zelená, modrá 0–255) */
h4 { color: rgba(255, 99, 71, 0.5); }   /* RGB + průhlednost (0–1) */
h5 { color: hsl(9, 100%, 64%); }        /* odstín, sytost, světlost */
```

| Zápis    | Příklad                    | Poznámka                                    |
|----------|----------------------------|---------------------------------------------|
| název    | `red`, `navy`, `tomato`    | jednoduché, ale omezený výběr               |
| HEX      | `#ff0000`, `#f00`          | nejčastější, `#RRGGBB`                      |
| RGB      | `rgb(255, 0, 0)`           | čitelné složky                              |
| RGBA     | `rgba(0, 0, 0, 0.5)`       | s průhledností                              |
| HSL      | `hsl(0, 100%, 50%)`        | odstín 0–360°, sytost %, světlost %         |

> 💡 Barvu snadno vybereš přímo ve VS Code (najeď myší na barvu) nebo na [https://coolors.co](https://coolors.co).

### Barva textu vs. barva pozadí

```css
body {
    color: #222;              /* barva textu */
    background-color: #f5f5f5; /* barva pozadí */
}
```

---

## 📏 Jednotky velikosti

| Jednotka | Význam                                                     |
|----------|------------------------------------------------------------|
| `px`     | pixely – pevná velikost                                    |
| `%`      | procenta z rodičovského elementu                           |
| `em`     | násobek velikosti písma rodiče                             |
| `rem`    | násobek velikosti písma kořene (`html`, výchozí 16px)      |
| `vw`/`vh`| procento šířky / výšky okna prohlížeče                     |

```css
p  { font-size: 16px; }
h1 { font-size: 2.5rem; }   /* 2,5 × 16px = 40px */
```

---

## 🔤 Písmo

```css
body {
    font-family: Arial, Helvetica, sans-serif;  /* záložní písma oddělená čárkou */
    font-size: 18px;
    font-weight: bold;      /* normal, bold, nebo číslo 100–900 */
    font-style: italic;     /* normal, italic */
    line-height: 1.5;       /* výška řádku – lepší čitelnost */
}
```

### Písma z Google Fonts

1. Otevři [https://fonts.google.com](https://fonts.google.com) a vyber písmo (např. **Roboto**).
2. Zkopíruj `<link>` do `<head>` (nad svůj `style.css`):
   ```html
   <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
   ```
3. Použij v CSS:
   ```css
   body {
       font-family: 'Roboto', sans-serif;
   }
   ```

---

## 📝 Úprava textu

```css
h1 {
    text-align: center;           /* left, right, center, justify */
    text-transform: uppercase;    /* uppercase, lowercase, capitalize */
    letter-spacing: 2px;          /* mezery mezi písmeny */
}

a {
    text-decoration: none;        /* odstraní podtržení odkazu */
}

.podtrzene {
    text-decoration: underline;
}

.stin {
    text-shadow: 2px 2px 4px gray; /* posun-x posun-y rozmazání barva */
}
```

---

## 🧪 Praktický příklad

```css
body {
    font-family: 'Roboto', Arial, sans-serif;
    font-size: 18px;
    line-height: 1.6;
    color: #333;
    background-color: #fafafa;
}

h1 {
    font-size: 3rem;
    color: #2c3e50;
    text-align: center;
    text-transform: uppercase;
    letter-spacing: 3px;
}

a {
    color: #e67e22;
    text-decoration: none;
}

a:hover {
    text-decoration: underline;
}
```

---

## ℹ️ Shrnutí

- Barvy zapisujeme názvem, HEX (`#ff0000`), `rgb()` nebo `rgba()`
- `color` = barva textu, `background-color` = barva pozadí
- Velikosti: `px` (pevné), `rem`/`em` (relativní), `%`
- Písmo: `font-family`, `font-size`, `font-weight`, `line-height`
- Text: `text-align`, `text-decoration`, `text-transform`
