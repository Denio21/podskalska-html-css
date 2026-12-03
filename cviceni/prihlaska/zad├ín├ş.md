# 📝 Cvičení: Přihláška na kroužek

Vytvoř stránku s formulářem, přes který se studenti přihlásí na školní kroužek.

---

## 🧾 Zadání

1. Stránka bude mít nadpis „Přihláška na kroužek“ a krátký popis.
2. Formulář bude obsahovat tato pole (každé s `<label>`):

| Pole                 | Typ                     | Pravidla                                |
|----------------------|-------------------------|-----------------------------------------|
| Jméno a příjmení     | `text`                  | povinné                                 |
| E-mail               | `email`                 | povinné                                 |
| Datum narození       | `date`                  | –                                       |
| Třída                | `select`                | 1A, 1B, 1C, 1D, 1G                      |
| Kroužek              | `radio`                 | Robotika, Programování her, Webdesign   |
| Co už umíš           | `checkbox`              | HTML, CSS, Python, JavaScript           |
| Počet hodin týdně    | `number`                | min. 1, max. 5                          |
| Poznámka             | `textarea`              | –                                       |
| Souhlas s pravidly   | `checkbox`              | povinné                                 |

3. Na konci budou tlačítka **Odeslat** a **Vymazat**.
4. Pole rozděl do dvou skupin pomocí `<fieldset>` a `<legend>`:
   - **Osobní údaje**
   - **Kroužek**

---

## 🎨 Styl (CSS)

- Formulář bude vycentrovaný, max. šířka `500px`, bílé pozadí a stín
- Každý popisek bude nad svým polem (`display: block`)
- Textová pole budou na celou šířku (`width: 100%`) s `padding`
- Aktivní pole (`:focus`) bude mít barevný rámeček
- Tlačítko Odeslat bude barevné a při `:hover` ztmavne

---

## 🔁 Ukázka chování

```
Klik na „Odeslat“ s prázdným jménem
→ prohlížeč zobrazí: „Vyplňte prosím toto pole.“

Zadání e-mailu „eva.seznam.cz“
→ prohlížeč zobrazí: „Do e-mailové adresy zahrňte znak @.“
```

---

## 💡 Tipy

- `for` u `<label>` musí odpovídat `id` pole
- Radio tlačítka musí mít **stejné** `name`
- Povinná pole označ atributem `required`

---

## 🎯 Bonus

- Povinná pole označ v popisku červenou hvězdičkou `*`
- Pole s neplatnou hodnotou obarvi pomocí pseudotřídy `:invalid`
- Přidej `input type="range"` pro hodnocení, jak moc se na kroužek těšíš

---

## 🧪 Shrnutí, co si procvičíš

- Všechny základní prvky formulářů
- Validaci pomocí HTML atributů
- Stylování formulářů, pseudotřídy `:focus` a `:hover`
