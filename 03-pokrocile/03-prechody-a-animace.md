# ✨ Přechody a animace

Pomocí CSS můžeš stránku rozpohybovat – bez jediného řádku JavaScriptu.

---

## 🔄 Přechody `transition`

Přechod zajistí, že se změna vlastnosti (např. při `:hover`) neprovede skokem, ale **plynule**.

```css
.tlacitko {
    background-color: #3498db;
    color: white;
    padding: 10px 20px;
    border: none;
    border-radius: 6px;
    transition: background-color 0.3s ease;
    /* vlastnost | délka | průběh */
}

.tlacitko:hover {
    background-color: #2c3e50;
}
```

| Část              | Příklad                                           |
|-------------------|---------------------------------------------------|
| vlastnost         | `background-color`, `transform`, `all`            |
| délka             | `0.3s`, `500ms`                                   |
| průběh (easing)   | `ease`, `linear`, `ease-in`, `ease-out`           |

```css
.karta {
    transition: all 0.3s ease;   /* plynule mění všechny vlastnosti */
}
```

---

## 🌀 Transformace `transform`

```css
.box:hover {
    transform: scale(1.1);          /* zvětšení o 10 % */
    transform: rotate(15deg);       /* otočení */
    transform: translateY(-10px);   /* posun nahoru */
    transform: translateY(-5px) scale(1.05);   /* více najednou */
}
```

### Příklad – karta, která se při najetí „zvedne“

```css
.karta {
    box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
    transition: transform 0.3s, box-shadow 0.3s;
}

.karta:hover {
    transform: translateY(-8px);
    box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
}
```

---

## 🎬 Animace `@keyframes`

Animace běží sama (nepotřebuje `:hover`) a může mít více kroků.

```css
@keyframes pulzovani {
    0%   { transform: scale(1); }
    50%  { transform: scale(1.2); }
    100% { transform: scale(1); }
}

.srdce {
    animation: pulzovani 1s ease-in-out infinite;
    /* název | délka | průběh | počet opakování */
}
```

### Příklad – nadpis, který se objeví

```css
@keyframes objeveni {
    from {
        opacity: 0;
        transform: translateY(20px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

h1 {
    animation: objeveni 1s ease-out;
}
```

| Vlastnost                   | Význam                                         |
|-----------------------------|------------------------------------------------|
| `animation-name`            | název `@keyframes`                             |
| `animation-duration`        | délka (`2s`)                                   |
| `animation-iteration-count` | počet opakování (`3`, `infinite`)              |
| `animation-delay`           | zpoždění startu (`0.5s`)                       |
| `animation-direction`       | `normal`, `reverse`, `alternate`               |

---

## ⚠️ S mírou

Animace mají stránku **zpříjemnit**, ne rozptylovat. Krátké přechody (0.2–0.4 s) působí profesionálně, nekonečně blikající prvky spíš otravují.

Někteří lidé mají v systému zapnuté **omezení pohybu** (animace jim dělají špatně). Jejich nastavení můžeš respektovat:

```css
@media (prefers-reduced-motion: reduce) {
    * {
        animation: none !important;
        transition: none !important;
    }
}
```

---

## ℹ️ Shrnutí

- `transition` plynule mění vlastnosti (typicky s `:hover`)
- `transform` posouvá (`translate`), zvětšuje (`scale`) a otáčí (`rotate`)
- `@keyframes` + `animation` vytvoří samostatně běžící animaci
- Méně je více – krátké a jemné animace
