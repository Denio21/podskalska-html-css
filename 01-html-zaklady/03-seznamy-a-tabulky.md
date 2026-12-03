# 📋 Seznamy a tabulky

Seznamy a tabulky slouží k přehlednému zobrazení více položek nebo dat.

---

## • Nečíslovaný seznam `<ul>`

```html
<ul>
    <li>Mléko</li>
    <li>Chléb</li>
    <li>Máslo</li>
</ul>
```

- `<ul>` – unordered list (nečíslovaný seznam)
- `<li>` – list item (položka seznamu)

## 1. Číslovaný seznam `<ol>`

```html
<ol>
    <li>Zapni počítač</li>
    <li>Otevři VS Code</li>
    <li>Napiš kód</li>
</ol>
```

Číslování můžeš upravit atributy:

```html
<ol start="5">      <!-- začne od 5 -->
<ol type="A">       <!-- A, B, C... -->
<ol reversed>       <!-- pozpátku -->
```

## 🪆 Vnořený seznam

Seznam můžeme vložit do položky jiného seznamu:

```html
<ul>
    <li>Ovoce
        <ul>
            <li>Jablko</li>
            <li>Banán</li>
        </ul>
    </li>
    <li>Zelenina</li>
</ul>
```

> 💡 Seznamy (`<ul>` + odkazy) se velmi často používají pro **navigační menu** stránky.

---

## 📊 Tabulky `<table>`

```html
<table>
    <tr>
        <th>Jméno</th>
        <th>Třída</th>
        <th>Známka</th>
    </tr>
    <tr>
        <td>Eva</td>
        <td>1A</td>
        <td>1</td>
    </tr>
    <tr>
        <td>Petr</td>
        <td>1B</td>
        <td>2</td>
    </tr>
</table>
```

| Značka   | Význam                                  |
|----------|-----------------------------------------|
| `<table>`| celá tabulka                            |
| `<tr>`   | řádek tabulky (table row)               |
| `<th>`   | buňka záhlaví (table header) – tučně    |
| `<td>`   | běžná buňka (table data)                |

### Struktura s `<thead>`, `<tbody>`, `<tfoot>` a `<caption>`

```html
<table>
    <caption>Rozvrh – pondělí</caption>
    <thead>
        <tr>
            <th>Hodina</th>
            <th>Předmět</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>1.</td>
            <td>Matematika</td>
        </tr>
        <tr>
            <td>2.</td>
            <td>Programování</td>
        </tr>
    </tbody>
</table>
```

### Slučování buněk

```html
<table>
    <tr>
        <th colspan="2">Jméno a příjmení</th>   <!-- buňka přes 2 sloupce -->
    </tr>
    <tr>
        <td>Jan</td>
        <td>Novák</td>
    </tr>
</table>
```

- `colspan="2"` – buňka zabere 2 **sloupce**
- `rowspan="2"` – buňka zabere 2 **řádky**

> 💡 Tabulka bez CSS nemá ohraničení. Rychle ho přidáš v CSS:
> ```css
> table, th, td { border: 1px solid black; border-collapse: collapse; }
> ```

---

## ⚠️ Tabulky nepoužívej pro rozložení stránky

Dříve se tabulky používaly k rozvržení celé stránky. Dnes je to **špatná praxe** – tabulky slouží jen pro **tabulková data**. Rozložení stránky děláme pomocí CSS (Flexbox, Grid).

---

## ℹ️ Shrnutí

- `<ul>` = nečíslovaný seznam, `<ol>` = číslovaný seznam, položky `<li>`
- Tabulka: `<table>` → řádky `<tr>` → buňky `<th>` / `<td>`
- `colspan` a `rowspan` slučují buňky
- Tabulky jsou jen pro data, ne pro rozvržení stránky
