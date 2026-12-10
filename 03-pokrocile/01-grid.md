# 🔳 CSS Grid

**Grid** je mřížka – umožňuje rozvrhnout prvky do **řádků a sloupců zároveň**. Zatímco Flexbox je ideální pro jednu řadu, Grid se hodí na rozvržení celé stránky nebo galerie.

---

## 🚀 Zapnutí gridu

```html
<div class="mrizka">
    <div>1</div>
    <div>2</div>
    <div>3</div>
    <div>4</div>
    <div>5</div>
    <div>6</div>
</div>
```

```css
.mrizka {
    display: grid;
    grid-template-columns: 200px 200px 200px;   /* 3 sloupce po 200px */
    gap: 10px;
}
```

---

## 📏 Jednotka `fr`

`fr` (fraction) = **díl volného místa**.

```css
.mrizka {
    grid-template-columns: 1fr 1fr 1fr;   /* 3 stejně široké sloupce */
    grid-template-columns: 2fr 1fr;       /* první sloupec 2× širší */
    grid-template-columns: 250px 1fr;     /* pevný panel + zbytek */
}
```

### Funkce `repeat()`

```css
.mrizka {
    grid-template-columns: repeat(4, 1fr);   /* = 1fr 1fr 1fr 1fr */
}
```

### Automaticky responzivní galerie ✨

```css
.galerie {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 15px;
}
```

Sloupců bude tolik, kolik se jich vejde (každý min. 200px). Na mobilu 1, na monitoru třeba 5 – bez jediného media query.

---

## ↕️ Řádky

```css
.mrizka {
    grid-template-rows: 100px auto 50px;   /* výšky řádků */
}
```

---

## 🧩 Roztažení přes více buněk

```css
.velky {
    grid-column: span 2;   /* zabere 2 sloupce */
    grid-row: span 2;      /* zabere 2 řádky */
}

.hlavicka {
    grid-column: 1 / -1;   /* od první do poslední čáry = celá šířka */
}
```

---

## 🗺 Pojmenované oblasti `grid-template-areas`

Nejpřehlednější způsob, jak rozvrhnout celou stránku:

```html
<body>
    <header>Hlavička</header>
    <nav>Menu</nav>
    <main>Obsah</main>
    <aside>Panel</aside>
    <footer>Zápatí</footer>
</body>
```

```css
body {
    display: grid;
    grid-template-columns: 200px 1fr 200px;
    grid-template-areas:
        "header header header"
        "nav    main   aside"
        "footer footer footer";
    gap: 10px;
    min-height: 100vh;
}

header { grid-area: header; }
nav    { grid-area: nav; }
main   { grid-area: main; }
aside  { grid-area: aside; }
footer { grid-area: footer; }
```

---

## ⚖️ Flexbox vs. Grid

| Flexbox                                  | Grid                                       |
|------------------------------------------|--------------------------------------------|
| jednorozměrný (řádek **nebo** sloupec)   | dvourozměrný (řádky **i** sloupce)         |
| menu, tlačítka, zarovnání prvků v řadě   | rozvržení stránky, galerie, dashboardy     |

Klidně je kombinuj – stránka v gridu, menu ve flexboxu. 👍

---

## 🎮 Procvič si hrou

- [Grid Garden](https://cssgridgarden.com/#sk) – zalij mrkvičky pomocí CSS Gridu (česky není, slovensky ano)

---

## ℹ️ Shrnutí

- `display: grid` + `grid-template-columns` vytvoří mřížku
- `fr` je díl volného místa, `repeat()` zkracuje zápis
- `repeat(auto-fit, minmax(200px, 1fr))` = automaticky responzivní mřížka
- `grid-column: span 2` roztáhne prvek přes více sloupců
- `grid-template-areas` umožňuje „nakreslit“ rozvržení stránky
