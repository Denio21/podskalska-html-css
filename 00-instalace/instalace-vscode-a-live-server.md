# Instalace Visual Studio Code a Live Serveru

Tento návod vás provede instalací editoru Visual Studio Code (VS Code) a rozšíření, díky kterým budete pohodlně psát HTML a CSS a hned vidět výsledek v prohlížeči.

Na rozdíl od Pythonu nemusíme instalovat žádný „jazyk“ – HTML a CSS umí přečíst každý webový prohlížeč. Potřebujeme jen **editor** a **prohlížeč**.

---

## 🌍 Prohlížeč

Doporučuji **Google Chrome** nebo **Mozilla Firefox**. Oba obsahují **vývojářské nástroje** (otevřete je klávesou `F12`), které budeme často používat ke zkoumání stránky a hledání chyb.

---

## 🛠 Instalace Visual Studio Code

1. Navštivte: [https://code.visualstudio.com/](https://code.visualstudio.com/)
2. Stáhněte a nainstalujte VS Code podle vašeho operačního systému.
3. Otevřete VS Code a přejděte do sekce **Extensions** (Ctrl+Shift+X).
4. Vyhledejte a nainstalujte rozšíření:
   - **Live Server** (vývojář: Ritwick Dey) – spustí stránku v prohlížeči a po každém uložení ji automaticky obnoví.
   - *(volitelně)* **Prettier – Code formatter** – automaticky upraví odsazení kódu.

---

## ✅ První stránka a test

1. Vytvořte si na disku složku pro projekt (např. `moje-stranka`) a otevřete ji ve VS Code (**File → Open Folder**).
2. Vytvořte nový soubor `index.html`.
3. Napište `!` a stiskněte `Tab` – VS Code za vás vygeneruje základní kostru stránky (tzv. **Emmet**).
4. Mezi značky `<body>` a `</body>` napište:
   ```html
   <h1>HTML je připraveno!</h1>
   ```
5. Klikněte pravým tlačítkem do souboru a zvolte **Open with Live Server** (nebo vpravo dole **Go Live**). Stránka se otevře v prohlížeči.
6. Změňte text nadpisu a uložte soubor (`Ctrl+S`) – stránka se sama obnoví. 🎉

---

## 💡 Užitečné zkratky ve VS Code

| Zkratka                 | Co dělá                                      |
|-------------------------|----------------------------------------------|
| `!` + `Tab`             | vygeneruje kostru HTML dokumentu             |
| `Ctrl + /`              | zakomentuje / odkomentuje řádek              |
| `Shift + Alt + F`       | naformátuje (odsadí) kód                     |
| `Alt + ↑ / ↓`           | přesune řádek nahoru / dolů                  |
| `Ctrl + D`              | označí další výskyt stejného slova           |
