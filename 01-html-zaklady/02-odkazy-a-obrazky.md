# 🔗 Odkazy a obrázky

Odkazy propojují stránky dohromady – díky nim vzniká „web“. Obrázky stránku oživí.

---

## 🔗 Odkazy `<a>`

Odkaz vytvoříme značkou `<a>` (anchor) a adresu zadáme v atributu `href`:

```html
<a href="https://www.w3schools.com">Přejít na W3Schools</a>
```

### Absolutní a relativní cesty

| Typ          | Příklad                         | Kdy použít                                   |
|--------------|----------------------------------|----------------------------------------------|
| absolutní    | `https://www.seznam.cz`          | odkaz na **jiný web**                        |
| relativní    | `kontakt.html`                   | soubor ve **stejné složce**                  |
| relativní    | `stranky/galerie.html`           | soubor v **podsložce**                       |
| relativní    | `../index.html`                  | soubor o **složku výš**                      |

```html
<a href="index.html">Domů</a>
<a href="stranky/kontakt.html">Kontakt</a>
```

### Otevření v nové záložce

```html
<a href="https://developer.mozilla.org" target="_blank">MDN (otevře se v nové záložce)</a>
```

### Další typy odkazů

```html
<a href="mailto:ucitel@skola.cz">Napiš mi e-mail</a>
<a href="tel:+420123456789">Zavolej mi</a>
<a href="#kontakt">Skoč na sekci Kontakt</a>   <!-- odkaz na element s id="kontakt" -->

<h2 id="kontakt">Kontakt</h2>
```

---

## 🖼 Obrázky `<img>`

Obrázek vložíme nepárovou značkou `<img>`:

```html
<img src="obrazky/kocka.jpg" alt="Zrzavá kočka spí na gauči" width="300">
```

| Atribut  | Význam                                                                                 |
|----------|----------------------------------------------------------------------------------------|
| `src`    | cesta k obrázku (relativní nebo absolutní)                                             |
| `alt`    | **alternativní text** – zobrazí se, když se obrázek nenačte, a čtou ho čtečky pro nevidomé |
| `width` / `height` | rozměry v pixelech (lepší je ale nastavovat v CSS)                          |

> ⚠️ Atribut `alt` **vždy vyplňuj**. Popiš, co je na obrázku.

### Obrázek s popiskem

```html
<figure>
    <img src="obrazky/praha.jpg" alt="Pražský hrad v noci">
    <figcaption>Pražský hrad v noci</figcaption>
</figure>
```

### Obrázek jako odkaz

```html
<a href="https://www.podskalska.cz">
    <img src="logo.png" alt="Logo školy Podskalská">
</a>
```

---

## 📁 Doporučená struktura projektu

```
moje-stranka/
├── index.html
├── kontakt.html
├── css/
│   └── style.css
└── obrazky/
    ├── logo.png
    └── kocka.jpg
```

> 💡 Názvy souborů piš **bez diakritiky, mezer a malými písmeny** (`moje-fotka.jpg`, ne `Moje Fotka.JPG`). Ušetříš si spoustu problémů.

---

## 🎬 Bonus: video a audio

```html
<video src="video/ukazka.mp4" controls width="400"></video>
<audio src="hudba/pisnicka.mp3" controls></audio>
```

---

## ℹ️ Shrnutí

- Odkaz: `<a href="adresa">text</a>`, nová záložka pomocí `target="_blank"`
- Relativní cesty používáme pro vlastní soubory, absolutní pro jiné weby
- Obrázek: `<img src="..." alt="...">` – `alt` vyplňuj vždy
- Soubory pojmenovávej bez diakritiky a mezer
