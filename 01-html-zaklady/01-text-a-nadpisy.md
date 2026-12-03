# ✍️ Nadpisy, odstavce a formátování textu

V této lekci se naučíš, jak na stránce zobrazit a strukturovat text.

---

## 🔠 Nadpisy `<h1>` – `<h6>`

HTML má 6 úrovní nadpisů. `<h1>` je nejdůležitější (hlavní nadpis stránky), `<h6>` nejméně důležitý.

```html
<h1>Hlavní nadpis stránky</h1>
<h2>Kapitola</h2>
<h3>Podkapitola</h3>
<h4>Menší nadpis</h4>
<h5>Ještě menší</h5>
<h6>Nejmenší nadpis</h6>
```

> 💡 Na stránce by měl být **jen jeden `<h1>`** a úrovně bychom neměli přeskakovat (po `<h2>` následuje `<h3>`, ne `<h5>`). Nadpisy nevybíráme podle velikosti – velikost se nastaví v CSS.

---

## 📃 Odstavce `<p>`

```html
<p>Toto je první odstavec. Prohlížeč ho zobrazí jako samostatný blok textu.</p>
<p>Toto je druhý odstavec.</p>
```

Prohlížeč **ignoruje více mezer a zalomení řádků** v kódu. Pokud chceš zalomit řádek uvnitř odstavce, použij `<br>`:

```html
<p>
    Podskalská 10<br>
    Praha 2<br>
    120 00
</p>
```

---

## 🖋 Formátování textu

| Značka       | Význam                              | Výsledek                 |
|--------------|-------------------------------------|--------------------------|
| `<strong>`   | důležitý text (tučně)               | **důležité**             |
| `<em>`       | zdůrazněný text (kurzíva)           | *zdůrazněné*             |
| `<mark>`     | zvýrazněný text                     | <mark>zvýrazněné</mark>  |
| `<small>`    | menší text (poznámky, copyright)    | <small>malý text</small> |
| `<del>`      | přeškrtnutý (smazaný) text          | ~~smazané~~              |
| `<sub>`      | dolní index                         | H<sub>2</sub>O           |
| `<sup>`      | horní index                         | m<sup>2</sup>            |
| `<code>`     | ukázka kódu                         | `print()`                |

```html
<p>Voda má vzorec H<sub>2</sub>O a byt má 60 m<sup>2</sup>.</p>
<p><strong>Pozor:</strong> test se píše <em>už v pondělí</em>!</p>
<p>Cena: <del>500 Kč</del> <mark>350 Kč</mark></p>
```

---

## ➖ Další užitečné prvky

```html
<hr>   <!-- vodorovná dělicí čára -->

<blockquote>
    Kdo se nebojí, ten se nic nenaučí.
</blockquote>   <!-- citace -->
```

### Speciální znaky (entity)

Některé znaky mají v HTML zvláštní význam, proto je píšeme pomocí entit:

| Znak | Entita     |
|------|------------|
| `<`  | `&lt;`     |
| `>`  | `&gt;`     |
| `&`  | `&amp;`    |
| `©`  | `&copy;`   |
| nedělitelná mezera | `&nbsp;` |

```html
<p>V HTML se odstavec píše jako &lt;p&gt;.</p>
<p>&copy; 2026 SPŠ Podskalská</p>
```

---

## 🧪 Praktický příklad

```html
<h1>Můj oblíbený předmět</h1>

<h2>Proč programování?</h2>
<p>Programování mě baví, protože si můžu <strong>vytvořit vlastní věci</strong>,
třeba hru nebo <em>webovou stránku</em>.</p>

<h2>Co už umím</h2>
<p>Umím napsat <code>print("Ahoj")</code> v Pythonu a teď se učím HTML.</p>

<hr>
<p><small>&copy; 2026 Jan Novák, 1A</small></p>
```

---

## ℹ️ Shrnutí

- Nadpisy `<h1>`–`<h6>` určují **důležitost**, ne velikost
- Odstavce píšeme do `<p>`, zalomení řádku pomocí `<br>`
- `<strong>` a `<em>` dávají textu význam (důležité / zdůrazněné)
- Speciální znaky zapisujeme entitami (`&lt;`, `&copy;`…)
