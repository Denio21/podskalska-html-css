# 📱 Responzivní design

Responzivní stránka se **přizpůsobí velikosti obrazovky** – vypadá dobře na mobilu, tabletu i monitoru. Dnes víc než polovina návštěvníků webů přichází z mobilu, takže je to nutnost.

---

## 1️⃣ Meta viewport

Bez tohoto řádku v `<head>` se stránka na mobilu zobrazí jako zmenšený počítačový web:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

---

## 2️⃣ Pružné velikosti

Místo pevných `px` používej relativní jednotky a omezení:

```css
.obsah {
    width: 90%;
    max-width: 1100px;   /* na velkém monitoru se dál neroztahuje */
    margin: 0 auto;
}

img {
    max-width: 100%;     /* obrázek nikdy nepřeteče z rodiče */
    height: auto;
}
```

---

## 3️⃣ Media queries

Media query = **CSS, které platí jen za určité podmínky** (např. šířka obrazovky).

```css
/* platí jen pro obrazovky užší než 768px */
@media (max-width: 768px) {
    .menu {
        flex-direction: column;
    }
}
```

### Mobile first 📱➡️🖥

Doporučený postup: nejdřív napiš styly pro **mobil** a pomocí `min-width` přidávej styly pro větší obrazovky:

```css
/* základ = mobil: karty pod sebou */
.karty {
    display: grid;
    grid-template-columns: 1fr;
    gap: 20px;
}

/* tablet */
@media (min-width: 600px) {
    .karty {
        grid-template-columns: repeat(2, 1fr);
    }
}

/* počítač */
@media (min-width: 1000px) {
    .karty {
        grid-template-columns: repeat(4, 1fr);
    }
}
```

### Běžné body zlomu (breakpointy)

| Zařízení     | Šířka         |
|--------------|---------------|
| mobil        | do 600px      |
| tablet       | 600–1000px    |
| počítač      | od 1000px     |

---

## 🔍 Testování

1. Otevři vývojářské nástroje (`F12`).
2. Klikni na ikonu mobilu/tabletu (**Toggle device toolbar**, `Ctrl+Shift+M`).
3. Vyber zařízení nebo táhni okrajem a sleduj, jak se stránka mění.

---

## 🧪 Praktický příklad – menu, které se na mobilu skládá

```css
.hlavicka {
    display: flex;
    flex-direction: column;   /* mobil: logo a menu pod sebou */
    align-items: center;
    gap: 10px;
}

.menu {
    display: flex;
    flex-direction: column;
    text-align: center;
    list-style: none;
}

@media (min-width: 768px) {
    .hlavicka {
        flex-direction: row;
        justify-content: space-between;
    }

    .menu {
        flex-direction: row;
        gap: 20px;
    }
}
```

---

## 🎛 Bonus: CSS proměnné

Barvy a velikosti, které se opakují, si můžeš uložit do proměnných a změnit je na jednom místě:

```css
:root {
    --hlavni-barva: #2c3e50;
    --akcni-barva: #e67e22;
    --mezera: 20px;
}

.tlacitko {
    background-color: var(--akcni-barva);
    padding: var(--mezera);
}
```

---

## ℹ️ Shrnutí

- V `<head>` nesmí chybět `<meta name="viewport" ...>`
- Používej `%`, `max-width` a `img { max-width: 100%; }`
- `@media (min-width: ...)` přidává styly pro větší obrazovky (mobile first)
- Testuj v prohlížeči přes `F12` → režim zařízení
