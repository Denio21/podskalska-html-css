# 🗂 Sémantické značky a rozvržení stránky

V této lekci se naučíš, jak stránku rozdělit na logické části tak, aby jí rozuměl nejen člověk, ale i prohlížeč, vyhledávač (Google) a čtečka pro nevidomé.

---

## 📦 `<div>` a `<span>` – obecné kontejnery

- `<div>` – **blokový** kontejner (začíná na novém řádku, zabere celou šířku)
- `<span>` – **řádkový** kontejner (je uvnitř textu)

Samy o sobě nic neznamenají – používáme je hlavně proto, abychom na ně mohli použít CSS.

```html
<div class="karta">
    <p>Cena: <span class="cena">250 Kč</span></p>
</div>
```

### Blokové vs. řádkové elementy

| Blokové (block)                            | Řádkové (inline)                         |
|--------------------------------------------|------------------------------------------|
| začínají na novém řádku                    | jsou součástí řádku textu                |
| `div`, `p`, `h1`–`h6`, `ul`, `table`, `form` | `span`, `a`, `strong`, `em`, `img`       |

---

## 🧭 Sémantické značky

Sémantické = **mají význam**. Místo samých `<div>` použijeme značky, které říkají, *co* daná část je.

| Značka       | Význam                                                       |
|--------------|--------------------------------------------------------------|
| `<header>`   | záhlaví stránky nebo sekce (logo, nadpis)                    |
| `<nav>`      | navigace (menu)                                              |
| `<main>`     | hlavní obsah stránky (jen jeden na stránce)                  |
| `<section>`  | tematická sekce s vlastním nadpisem                          |
| `<article>`  | samostatný obsah (článek, příspěvek, produkt)                |
| `<aside>`    | doplňkový obsah (postranní panel, reklama)                   |
| `<footer>`   | zápatí (kontakty, copyright)                                 |

```
┌─────────────────────────────────────┐
│              <header>               │
│               <nav>                 │
├───────────────────────────┬─────────┤
│          <main>           │ <aside> │
│   <section>  <article>    │         │
├───────────────────────────┴─────────┤
│              <footer>               │
└─────────────────────────────────────┘
```

---

## 🏷 Atributy `id` a `class`

Pomocí nich elementy pojmenujeme, abychom je mohli stylovat v CSS:

```html
<section id="o-mne">...</section>       <!-- id je na stránce UNIKÁTNÍ -->
<div class="karta">...</div>             <!-- class můžeme použít vícekrát -->
<div class="karta zvyraznena">...</div>  <!-- element může mít více tříd -->
```

---

## 🧪 Praktický příklad – kostra webu

```html
<!DOCTYPE html>
<html lang="cs">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Můj blog</title>
</head>
<body>
    <header>
        <h1>Můj blog</h1>
        <nav>
            <ul>
                <li><a href="index.html">Domů</a></li>
                <li><a href="clanky.html">Články</a></li>
                <li><a href="kontakt.html">Kontakt</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <article>
            <h2>Můj první den na Podskalské</h2>
            <p>Dnes jsem poprvé přišel do nové školy...</p>
        </article>

        <article>
            <h2>Učím se HTML</h2>
            <p>HTML není vůbec těžké...</p>
        </article>
    </main>

    <aside>
        <h3>O autorovi</h3>
        <p>Jmenuji se Jan a studuji 1. ročník.</p>
    </aside>

    <footer>
        <p>&copy; 2026 Jan Novák</p>
    </footer>
</body>
</html>
```

---

## ✔️ Kontrola správnosti kódu

Svůj HTML kód si můžeš nechat zkontrolovat validátorem: [https://validator.w3.org/](https://validator.w3.org/) (záložka **Validate by Direct Input**).

---

## ℹ️ Shrnutí

- `<div>` (blokový) a `<span>` (řádkový) jsou obecné kontejnery bez významu
- Sémantické značky (`header`, `nav`, `main`, `section`, `article`, `aside`, `footer`) popisují **význam** části stránky
- `id` je unikátní, `class` lze použít opakovaně – obojí používáme v CSS
