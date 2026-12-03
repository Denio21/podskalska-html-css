# 📐 Flexbox

**Flexbox** je nejjednodušší způsob, jak rozmístit prvky **vedle sebe nebo pod sebe** a zarovnat je. Hodí se na menu, řady karet, vycentrování čehokoliv…

---

## 🚀 Zapnutí flexboxu

Flexbox se nastavuje na **rodiče** (kontejner). Jeho přímí potomci se pak automaticky seřadí vedle sebe.

```html
<div class="kontejner">
    <div class="box">1</div>
    <div class="box">2</div>
    <div class="box">3</div>
</div>
```

```css
.kontejner {
    display: flex;
}
```

---

## ↔️ Směr `flex-direction`

```css
.kontejner {
    flex-direction: row;      /* vedle sebe (výchozí) → */
    flex-direction: column;   /* pod sebou ↓ */
}
```

Směr určuje **hlavní osu**. Druhá (kolmá) osa je **vedlejší osa**.

---

## 🎯 Zarovnání

### Na hlavní ose – `justify-content`

| Hodnota          | Výsledek                                      |
|------------------|-----------------------------------------------|
| `flex-start`     | `[1][2][3]          ` – na začátek            |
| `center`         | `     [1][2][3]     ` – na střed              |
| `flex-end`       | `          [1][2][3]` – na konec              |
| `space-between`  | `[1]      [2]      [3]` – mezery mezi         |
| `space-around`   | ` [1]    [2]    [3] ` – mezery kolem          |
| `space-evenly`   | `  [1]   [2]   [3]  ` – stejné mezery         |

### Na vedlejší ose – `align-items`

| Hodnota        | Výsledek                                    |
|----------------|---------------------------------------------|
| `stretch`      | roztáhne prvky na celou výšku (výchozí)     |
| `flex-start`   | nahoru                                      |
| `center`       | na střed                                    |
| `flex-end`     | dolů                                        |

### 🎯 Vycentrování čehokoliv (nejčastější trik)

```css
.kontejner {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;   /* celá výška okna */
}
```

---

## 📏 Mezery `gap`

```css
.kontejner {
    display: flex;
    gap: 20px;   /* mezera mezi prvky – žádné počítání marginů */
}
```

---

## 🔁 Zalamování `flex-wrap`

Ve výchozím stavu se všechny prvky snaží vejít na jeden řádek. Pokud chceš, aby se zalomily:

```css
.kontejner {
    display: flex;
    flex-wrap: wrap;
}
```

---

## 📊 Velikost potomků – `flex`

Nastavuje se na **potomky**:

```css
.box {
    flex: 1;   /* všechny boxy si rozdělí místo rovným dílem */
}

.box.velky {
    flex: 2;   /* tento box bude 2× širší než ostatní */
}
```

Užitečná kombinace pro karty, které se zalamují:

```css
.karta {
    flex: 1 1 250px;   /* roste | zmenšuje se | základní šířka */
}
```

---

## 🧪 Praktický příklad – navigační menu

```html
<header class="hlavicka">
    <div class="logo">Podskalská</div>
    <nav>
        <ul class="menu">
            <li><a href="#">Domů</a></li>
            <li><a href="#">O nás</a></li>
            <li><a href="#">Kontakt</a></li>
        </ul>
    </nav>
</header>
```

```css
.hlavicka {
    display: flex;
    justify-content: space-between;   /* logo vlevo, menu vpravo */
    align-items: center;
    padding: 10px 30px;
    background-color: #2c3e50;
}

.logo {
    color: white;
    font-size: 24px;
    font-weight: bold;
}

.menu {
    display: flex;
    gap: 20px;
    list-style: none;   /* odstraní puntíky */
}

.menu a {
    color: white;
    text-decoration: none;
}
```

---

## 🎮 Procvič si hrou

- [Flexbox Froggy](https://flexboxfroggy.com/#cs) – pomoz žabkám dostat se na leknín (česky)

---

## ℹ️ Shrnutí

- `display: flex` na rodiči → potomci jsou vedle sebe
- `flex-direction` určuje směr (řádek / sloupec)
- `justify-content` zarovnává na hlavní ose, `align-items` na vedlejší
- `gap` nastaví mezery, `flex-wrap: wrap` povolí zalamování
- `flex: 1` na potomcích rozdělí místo rovným dílem
