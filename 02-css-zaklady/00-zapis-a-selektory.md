# 🎨 Zápis CSS a selektory

**CSS** (Cascading Style Sheets) určuje, jak stránka **vypadá** – barvy, písma, velikosti, rozložení. HTML je kostra, CSS je oblečení. 👕

---

## ✏️ Syntaxe CSS

```css
selektor {
    vlastnost: hodnota;
    vlastnost: hodnota;
}
```

```css
h1 {
    color: blue;
    font-size: 40px;
}
```

- **selektor** – *co* chceme stylovat (`h1`)
- **vlastnost** – *co* měníme (`color`)
- **hodnota** – *na co* to měníme (`blue`)
- každý řádek končí **středníkem** `;`

### Komentáře v CSS

```css
/* Toto je komentář v CSS */
```

---

## 🔌 Tři způsoby, jak připojit CSS

### 1. Externí soubor (✅ doporučeno)
Styly jsou v samostatném souboru `style.css`, který připojíme v `<head>`:

```html
<head>
    <link rel="stylesheet" href="css/style.css">
</head>
```

### 2. Interní styl
Ve značce `<style>` v hlavičce:

```html
<head>
    <style>
        p { color: green; }
    </style>
</head>
```

### 3. Inline styl (❌ nedoporučeno)
Přímo v atributu `style`:

```html
<p style="color: red;">Červený text</p>
```

### Kdy co použít?
- **externí**: vždy, když je to možné – jeden soubor stylů pro celý web
- **interní**: rychlé zkoušení, jednostránkové ukázky
- **inline**: jen výjimečně, špatně se udržuje

---

## 🎯 Selektory

| Selektor          | Zápis              | Vybere                                          |
|-------------------|--------------------|-------------------------------------------------|
| všechny elementy  | `*`                | úplně vše                                       |
| podle značky      | `p`                | všechny `<p>`                                   |
| podle třídy       | `.karta`           | všechny elementy s `class="karta"`              |
| podle id          | `#menu`            | element s `id="menu"`                           |
| skupina           | `h1, h2, h3`       | všechny `h1`, `h2` i `h3`                        |
| potomek           | `nav a`            | všechny `<a>` uvnitř `<nav>`                    |
| přímý potomek     | `ul > li`          | `<li>`, které jsou přímo v `<ul>`               |
| kombinace         | `p.dulezite`       | `<p>` s třídou `dulezite`                        |

```css
p {
    color: #333;
}

.karta {
    background-color: lightgray;
}

#hlavni-nadpis {
    text-align: center;
}

nav a {
    text-decoration: none;
}
```

---

## 🖱 Pseudotřídy

Stylují element v určitém **stavu**:

```css
a:hover {            /* myš je nad odkazem */
    color: red;
}

input:focus {        /* pole je aktivní (kliknuto) */
    border-color: blue;
}

li:first-child {     /* první položka seznamu */
    font-weight: bold;
}

tr:nth-child(even) { /* každý sudý řádek tabulky */
    background-color: #f2f2f2;
}
```

---

## 🌊 Kaskáda a specifita

Když na jeden element platí více pravidel, rozhoduje:

1. **Specifita** – konkrétnější selektor vyhrává: inline `style=""` > `#id` > `.trida` > `znacka`
2. **Pořadí** – při stejné specifitě vyhrává pravidlo napsané **později**

Hodnota s `!important` (`color: red !important;`) přebije všechno. Používej ji jen výjimečně – když ji potřebuješ, většinou je chyba jinde.

```css
p        { color: black; }
.info    { color: green; }   /* vyhraje nad p */
#upozorneni { color: red; }  /* vyhraje nad .info */
```

```html
<p class="info" id="upozorneni">Jakou mám barvu?</p>  <!-- červenou -->
```

---

## 🧪 Praktický příklad

**index.html**
```html
<!DOCTYPE html>
<html lang="cs">
<head>
    <meta charset="UTF-8">
    <title>Selektory</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <h1 id="nadpis">Moje stránka</h1>
    <p>Obyčejný odstavec.</p>
    <p class="dulezite">Důležitý odstavec.</p>
    <a href="#">Najeď na mě myší</a>
</body>
</html>
```

**style.css**
```css
#nadpis {
    color: darkblue;
}

.dulezite {
    color: red;
    font-weight: bold;
}

a:hover {
    color: orange;
}
```

---

## ℹ️ Shrnutí

- CSS pravidlo = `selektor { vlastnost: hodnota; }`
- CSS připojujeme nejlépe externím souborem přes `<link>`
- Základní selektory: značka `p`, třída `.trida`, id `#id`
- Pseudotřídy (`:hover`, `:focus`…) stylují stav elementu
- Při konfliktu rozhoduje specifita a pořadí pravidel
