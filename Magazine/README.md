# Toga & Talk - Romeinen Editie

Een modulair opgebouwde webpagina in magazine-stijl over het Romeinse Rijk.

## Auteurs
- **Jonne**: Xanten, De kracht van het Romeinse legion, De 'vijf goede keizers'
- **Maxime**: Martelen, Urine als wasmiddel, Fastfood en wijnbarretjes
- **Pim**: De toga, Latrines als ontmoetingsplek, Vreemde eetgewoontes
- **Aldo**: Propaganda, Nieuwe technieken, Gladiatorengevechten

## 📁 Projectstructuur

```
Magazine/
├── index.html              # Hoofdpagina
├── README.md               # Dit bestand
├── css/
│   ├── base.css            # Reset, variabelen, typografie
│   ├── layout.css          # Grid, structuur, containers
│   ├── components.css      # UI componenten (kaarten, buttons, etc.)
│   └── responsive.css      # Media queries voor alle schermformaten
└── img/
    ├── pattern-roman.svg   # Decoratief achtergrondpatroon
    └── README.md           # Documentatie voor afbeeldingen
```

## 🎨 CSS Architectuur

De CSS is modulair opgebouwd voor eenvoudig onderhoud:

### base.css
- CSS Custom Properties (variabelen) voor kleuren, fonts, spacing
- CSS Reset voor consistente basis
- Basis typografie regels
- Utility classes

### layout.css
- Pagina structuur (header, main, footer)
- Grid systemen voor artikelen
- Container en wrapper classes
- Sectie layouts

### components.css
- Artikel kaarten (normaal en uitgelicht)
- Buttons en tags
- Citaat blokken
- Sidebar widgets
- Tijdlijn component
- Auteur bio

### responsive.css
- Tablet aanpassingen (< 1024px)
- Mobiele layout (< 768px)  
- Klein mobiel (< 480px)
- Print styles
- Reduced motion ondersteuning

## 🛠 Aanpassen

### Kleuren wijzigen
Open `css/base.css` en pas de CSS variabelen aan:

```css
:root {
    --color-primary: #8B0000;      /* Hoofdkleur */
    --color-secondary: #D4AF37;    /* Accentkleur */
    /* etc. */
}
```

### Nieuwe component toevoegen
1. Voeg CSS toe aan `css/components.css`
2. Gebruik bestaande variabelen voor consistentie
3. Voeg responsive aanpassingen toe aan `css/responsive.css`

### Nieuwe pagina maken
1. Kopieer `index.html` als basis
2. Pas de content aan
3. CSS wordt automatisch geladen

## 📱 Browser Support

- Chrome, Firefox, Safari, Edge (laatste 2 versies)
- iOS Safari, Android Chrome
- Graceful degradation voor oudere browsers

## 📜 Licentie

Dit is een voorbeeldproject. Pas aan naar eigen wensen.
