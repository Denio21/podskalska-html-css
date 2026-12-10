# 📝 Formuláře

Formuláře umožňují uživateli zadávat data – přihlášení, registrace, vyhledávání, objednávky…

> ℹ️ Samotné HTML data jen **sbírá**. Na jejich zpracování (uložení, odeslání e-mailu) je potřeba server (např. Python, PHP). V této lekci se naučíme formulář **postavit**.

---

## 📦 Element `<form>`

```html
<form action="/odeslat" method="post">
    <!-- prvky formuláře -->
</form>
```

- `action` – kam se data odešlou
- `method` – způsob odeslání (`get` = data v adrese, `post` = data „skrytě“)

---

## ⌨️ Vstupní pole `<input>`

```html
<label for="jmeno">Jméno:</label>
<input type="text" id="jmeno" name="jmeno" placeholder="Např. Eva">
```

- `<label>` – popisek pole. Atribut `for` musí odpovídat `id` pole → po kliknutí na popisek se pole aktivuje.
- `name` – pod tímto jménem se hodnota odešle
- `placeholder` – šedý nápovědný text

### Typy `<input>`

| `type`       | Co zobrazí                               |
|--------------|------------------------------------------|
| `text`       | jednořádkový text                        |
| `password`   | heslo (skryté tečkami)                   |
| `email`      | e-mail (kontroluje zavináč)              |
| `number`     | číslo (se šipkami)                       |
| `date`       | výběr data z kalendáře                   |
| `color`      | výběr barvy                              |
| `range`      | posuvník                                 |
| `checkbox`   | zaškrtávací políčko (více možností)      |
| `radio`      | přepínač (jen jedna možnost)             |
| `file`       | nahrání souboru                          |
| `submit`     | tlačítko pro odeslání                    |

---

## ☑️ Checkbox a radio

```html
<p>Jaké jazyky znáš?</p>
<input type="checkbox" id="html" name="jazyky" value="html">
<label for="html">HTML</label>
<input type="checkbox" id="css" name="jazyky" value="css">
<label for="css">CSS</label>

<p>Ve které jsi třídě?</p>
<input type="radio" id="trida-1a" name="trida" value="1A">
<label for="trida-1a">1A</label>
<input type="radio" id="trida-1b" name="trida" value="1B">
<label for="trida-1b">1B</label>
```

> 💡 Radio tlačítka se **stejným `name`** tvoří skupinu – vybrat jde jen jedno.

> ⚠️ `id` nezačínej číslicí (`id="1a"`). V HTML to projde, ale v CSS selektor `#1a` nefunguje.

---

## 🔽 Výběr `<select>` a víceřádkový text `<textarea>`

```html
<label for="obor">Obor:</label>
<select id="obor" name="obor">
    <option value="it">Informační technologie</option>
    <option value="gym">Gymnázium</option>
    <option value="sos">SOŠ</option>
</select>

<label for="zprava">Zpráva:</label>
<textarea id="zprava" name="zprava" rows="5" cols="40"></textarea>
```

---

## 🔘 Tlačítka

```html
<button type="submit">Odeslat</button>
<button type="reset">Vymazat</button>
```

---

## ✅ Validace (kontrola) přímo v HTML

Prohlížeč umí některé věci zkontrolovat sám, ještě než formulář odešle:

```html
<input type="text" name="jmeno" required>                  <!-- povinné pole -->
<input type="number" name="vek" min="15" max="99">         <!-- rozsah čísla -->
<input type="text" name="psc" minlength="5" maxlength="5"> <!-- délka textu -->
<input type="email" name="email" required>                 <!-- musí být e-mail -->
```

---

## 🧪 Praktický příklad – registrace

```html
<form action="/registrace" method="post">
    <fieldset>
        <legend>Registrace</legend>

        <label for="jmeno">Jméno:</label><br>
        <input type="text" id="jmeno" name="jmeno" required><br><br>

        <label for="email">E-mail:</label><br>
        <input type="email" id="email" name="email" required><br><br>

        <label for="heslo">Heslo:</label><br>
        <input type="password" id="heslo" name="heslo" minlength="8" required><br><br>

        <input type="checkbox" id="souhlas" name="souhlas" required>
        <label for="souhlas">Souhlasím s pravidly</label><br><br>

        <button type="submit">Zaregistrovat</button>
    </fieldset>
</form>
```

- `<fieldset>` seskupí související pole a `<legend>` je jejich nadpis.

---

## ℹ️ Shrnutí

- Formulář = `<form>` s poli `<input>`, `<select>`, `<textarea>` a tlačítkem
- Každé pole má mít `<label>` (propojený přes `for` a `id`) a atribut `name`
- `type` u `<input>` určuje druh pole (text, email, checkbox, radio…)
- `required`, `min`, `max`, `minlength` zajistí základní kontrolu dat
