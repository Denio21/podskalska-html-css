# 🧱 Struktura HTML dokumentu

**HTML** (HyperText Markup Language) je značkovací jazyk, kterým popisujeme **obsah a strukturu** webové stránky – co je nadpis, co odstavec, co obrázek. O tom, jak stránka **vypadá**, rozhoduje CSS (to přijde později).

---

## 🏷 Značky (tagy) a elementy

HTML se skládá ze **značek** v ostrých závorkách. Většina značek je **párová** – má otevírací a uzavírací značku:

```html
<p>Toto je odstavec.</p>
```

- `<p>` – otevírací značka
- `</p>` – uzavírací značka (s lomítkem)
- celé dohromady i s obsahem nazýváme **element**

Některé značky jsou **nepárové** – nemají obsah ani uzavírací značku:

```html
<br>   <!-- zalomení řádku -->
<hr>   <!-- vodorovná čára -->
<img src="kocka.jpg" alt="Kočka">
```

---

## ⚙️ Atributy

Atributy upřesňují vlastnosti elementu. Píšou se do otevírací značky ve tvaru `nazev="hodnota"`:

```html
<a href="https://www.w3schools.com">Odkaz na W3Schools</a>
<img src="logo.png" alt="Logo školy" width="200">
```

---

## 📝 Komentáře

Komentáře prohlížeč nezobrazí. Slouží k poznámkám v kódu:

```html
<!-- Toto je komentář -->
```

---

## 📄 Kostra každé stránky

Každá HTML stránka má stejnou základní kostru:

```html
<!DOCTYPE html>
<html lang="cs">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Moje první stránka</title>
</head>
<body>
    <h1>Ahoj světe!</h1>
    <p>Toto je moje první webová stránka.</p>
</body>
</html>
```

| Část                        | Význam                                                                 |
|-----------------------------|------------------------------------------------------------------------|
| `<!DOCTYPE html>`           | říká prohlížeči, že jde o moderní HTML5                                |
| `<html lang="cs">`          | kořenový element, `lang` určuje jazyk stránky                          |
| `<head>`                    | „hlavička“ – informace o stránce, které nejsou vidět (titulek, styly) |
| `<meta charset="UTF-8">`    | kódování – díky němu fungují háčky a čárky (ěščřžýáíé)                 |
| `<meta name="viewport">`    | správné zobrazení na mobilech                                          |
| `<title>`                   | text, který se zobrazí v záložce prohlížeče                            |
| `<body>`                    | vše, co uživatel na stránce **vidí**                                   |

---

## 🌳 Vnořování elementů

Elementy můžeme vkládat do sebe. Musí se ale **uzavírat ve správném pořadí** (co se otevře poslední, zavře se první):

```html
<!-- ✅ Správně -->
<p>Toto je <strong>důležité</strong> slovo.</p>

<!-- ❌ Špatně -->
<p>Toto je <strong>důležité</p></strong>
```

Pro přehlednost vnořené elementy **odsazujeme** (Tab nebo 4 mezery).

---

## ℹ️ Shrnutí

- HTML popisuje **strukturu** stránky pomocí značek
- Značky jsou párové (`<p></p>`) nebo nepárové (`<br>`)
- Atributy upřesňují vlastnosti elementu (`href`, `src`, `alt`…)
- Každá stránka má kostru `<!DOCTYPE html>`, `<html>`, `<head>` a `<body>`
- Ve VS Code kostru vygeneruješ pomocí `!` + `Tab`
