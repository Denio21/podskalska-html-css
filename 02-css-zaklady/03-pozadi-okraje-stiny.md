# 🖌 Pozadí, stíny a pozicování

V této lekci se naučíš pracovat s pozadím, stíny a umísťovat prvky pomocí `position`.

---

## 🖼 Pozadí

```css
body {
    background-color: #f0f0f0;
}

.banner {
    background-image: url("../obrazky/hory.jpg");
    background-size: cover;        /* obrázek pokryje celý prvek */
    background-position: center;   /* vycentruje obrázek */
    background-repeat: no-repeat;  /* neopakuje se */
    height: 400px;
}
```

> ⚠️ Cesta v `url()` je relativní **k souboru CSS**, ne k HTML. Pokud je CSS ve složce `css/`, musíš se nejdřív vrátit o složku výš: `../obrazky/...`

### Přechod barev (gradient)

```css
.hlavicka {
    background: linear-gradient(to right, #6a11cb, #2575fc);
}

.kolecko {
    background: radial-gradient(circle, yellow, orange);
}
```

---

## 🌑 Stíny

```css
.karta {
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
    /* posun-x | posun-y | rozmazání | barva */
}

h1 {
    text-shadow: 2px 2px 3px gray;
}
```

> 💡 Jemný stín s průhlednou černou (`rgba(0,0,0,0.1–0.3)`) vypadá mnohem lépe než tvrdý šedý stín.

---

## 👻 Průhlednost

```css
.poloprusvitne {
    opacity: 0.5;   /* 0 = neviditelné, 1 = plně viditelné */
}
```

---

## 📍 Pozicování `position`

| Hodnota     | Chování                                                                      |
|-------------|------------------------------------------------------------------------------|
| `static`    | výchozí – prvek je tam, kde je v HTML                                        |
| `relative`  | posun **relativně k původní poloze**, místo po něm zůstane                   |
| `absolute`  | vyjme se z toku stránky, pozice **vůči nejbližšímu předkovi s `position`** (nejčastěji `relative`) |
| `fixed`     | pozice vůči **oknu prohlížeče**, nehýbe se při scrollování                   |
| `sticky`    | chová se normálně, při scrollu se „přilepí“                                  |

Pozici upravujeme vlastnostmi `top`, `right`, `bottom`, `left`.

### Příklad – štítek „Novinka“ v rohu karty

```html
<div class="produkt">
    <span class="stitek">Novinka</span>
    <h3>Mikina Podskalská</h3>
</div>
```

```css
.produkt {
    position: relative;   /* rodič, vůči kterému se počítá absolute */
    padding: 20px;
    border: 1px solid #ccc;
}

.stitek {
    position: absolute;
    top: 10px;
    right: 10px;
    background-color: red;
    color: white;
    padding: 4px 8px;
}
```

### Příklad – menu přilepené nahoře

```css
header {
    position: sticky;
    top: 0;
    background-color: white;
}
```

### `z-index` – co je navrchu

Když se prvky překrývají, vyšší `z-index` je navrchu (funguje jen u prvků s `position` jiným než `static`):

```css
.modal {
    position: fixed;
    z-index: 100;
}
```

---

## ℹ️ Shrnutí

- `background-image` + `background-size: cover` = obrázek na pozadí
- `linear-gradient()` vytvoří barevný přechod
- `box-shadow` přidá stín krabici, `text-shadow` textu
- `position: relative` na rodiči + `absolute` na potomkovi = přesné umístění
- `fixed` a `sticky` drží prvek na místě při scrollování
