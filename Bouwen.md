## Bouwen

In deze fase zijn we begonnen met het bouwen van de nieuwe saved houses section op basis van ons ontwerp.

<details>
<summary>Code voorbeeld</summary>
.

</details>

## Code conventies
Als onderdeel van het bouwproces kregen we de opdracht om verschillende code conventies op te zetten om iedereen in eenzelfde html en css stijl te laten werken. Een code conventie is eigenlijk een soort afspraak die je maakt met al je groepsleden/developers over het schrijven van je code. Welke kleur gebruik je bijvoorbeeld of hoe beschrijf je je ID's. Elk persoon binnen ons groepje heeft vijf conventies gevonden die ze belangrijk vinden om te gebruiken. Uiteindelijk zijn er vijf gekozen voor het hele groepje om rekening mee te houden. 
Alle conventies per persoon zijn hieronder te zien.

<details>
<summary>Sascha</summary>
Sascha's code conventies:

1. Zorg ervoor dat je de namen van de classes zo kort mogelijk houdt. Het moet echter niet zo zijn dat de namen zo kort worden dat het niet meer duidelijk is wat ermee bedoeld wordt. Op deze manier wordt de code zowel begrijpelijk en efficient. Een voorbeeld is '.navigation'. Dit kan makkelijk afgekort worden naar .nav en dan is het nog steeds duidelijk wat voor selector het is. Wanneer je '.author' afkort naar '.atr' is het helemaal niet zo duidelijk, want atr kan voor heel veel verschillende dingen staan.


2. Zorg ervoor dat je zo min mogelijk ID selectors gebruikt. Er wordt verwacht dat ID-kenmerken uniek zijn over de hele pagina, wat moeilijk te garanderen is als een pagina veel componenten bevat waaraan door veel verschillende technici is gewerkt. De voorkeur ligt dus bij het gebruik van class selectors. Gebruik dus niet: '#example', maar '.example'.


3. Gebruik een spatie nadat 
Gebruik een spatie na de dubbele punt van de naam van een property. Gebruik om consistentieredenen altijd één spatie tussen eigenschap en waarde (maar geen spatie tussen eigenschap en dubbele punt). Doe dus niet dit: font-weight:bold;, maar dit: font-weight: bold;

4. Gebruik enkele ('') in plaats van dubbele ("") aanhalingstekens voor attribuut selectoren en property waarden. Gebruik geen aanhalingstekens in URI-waarden (url()).
Uitzondering: als je de @charset-regel moet gebruiken, gebruik dan dubbele aanhalingstekens: [enkele aanhalingstekens zijn dan niet toegestaan]. Voorbeeld in de html: niet "open sans", maar 'open sans'.


5. Gebruik HTML voor zijn doel. Gebruik elementen waarvoor ze zijn gemaakt. Gebruik bijvoorbeeld kopelementen voor kopteksten, p-elementen voor alinea's, a-elementen voor ankers, enz. Dit is belangrijk vanwege de toegankelijkheid, het hergebruik en de efficiëntie van de code. Zie het voorbeeld hieronder:

Niet aanbevolen:
```<div onclick="goToRecommendations();">All recommendations</div>```
Aanbevolen:
```<a href="recommendations/">All recommendations</a>```


</details>
<details>
<summary>Sammy</summary>

1. maak gebruik van tabs wanneer je aan een nieuwe property start. 

```css
#selector-3 {
    background: #fff;
    color: #000;
}
```

2. Voor heb gebruik van meerdere selectoren, benoem je ze allemaal op een nieuwe regel.
    
    Juist
    
    ```css
    #selector-1,
    #selector-2,
    #selector-3 {
        background: #fff;
        color: #000;
    }
    ```
    
    Onjuist
    
    ```css
    #selector-1, #selector-2, #selector-3 {
        background: #fff;
        color: #000;
        }
    
    #selector-1 { background: #fff; color: #000; }
    ```
    

3. Gebruik geen hoofdletters en kapitalen gebruiken in je code
    
    juist
    
    ```css
    #selector-1 {
        background: #fff;
        display: block;
        margin: 0;
        margin-left: 20px;
    }
    
    ```
    
    Onjuist
    
    ```css
    #selector-1 {
        background:#FFFFFF;
        display: BLOCK;
        margin-left: 20PX;
        margin: 0;
    }
    ```
    
4. Zorg dat er een regel zit tussen een nieuwe property
    
    juist
    
    ```css
    .avatar {
      border-radius: 50%;
      border: 2px solid white;
    }
    
    .one,
    .selector,
    .per-line {
      // ...
    }
    
    ```
    
    onjuist
    
    ```css
    .avatar{
        border-radius:50%;
        border:2px solid white; }
    .no, .nope, .not_good {
        // ...
    }
    #lol-no {
      // ...
    }
    ```
    
5. Elementen moeten op een juiste manier worden afgesloten
    
    juist
    
    ```css
    <br/>
    ```
    
    onjuist
    
    ```css
    <br />
    ```
</details>

</details>
<details>
<summary>Nadira</summary>
Nadira's code conventies:

1. Identatie; het gebruik van consistente layout, dus bijvoorbeeld 2 spaties om je code leesbaar te houden.

2. Namen van classes en ID's; Duidelijke en beschrijvende namen aan mijn HTML-elementen geven om de structuur van mijn pagina gemakkelijker te begrijpen. Bijvoorbeeld, de kop van mijn pagina aangeven met een 'Header'

3. Scheiding van HTML en CSS; De CSS en HTML code gescheiden houden van elkaar. Dit maakt het gemakkelijker om wijzigingen aan te brengen en maakt je code overzichtelijker.

4.Gebruik van Alt-tekst voor afbeeldingen; Voor toegankelijkheid voeg je altijd een Alt-tekst toe aan afbeeldingen om de inhoud of betekenis ervan te beschrijven.

5. Comments; Voeg commentaar toe aan de code om te verklaren/uit te leggen wat het doet. Dit helpt jou en andere om je code te begrijpen.


</details>

<details>
<summary>Riley</summary>

## Codeconventies die ik heb toegepast:

1. **Consistente indentatie en opmaak:**
   - Ik heb de HTML- en CSS-code netjes geïmplementeerd en gestructureerd, wat de leesbaarheid en onderhoudbaarheid verbetert.
<details>
<summary>Voorbeeld</summary>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Funda Bewaarde Huizen</title>
    <link rel="stylesheet" href= "styles/style.css">
    <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:opsz,wght,FILL,GRAD@20..48,100..700,0..1,-50..200">
  </head>

  <body id="basic-layout-1">
    <header>
      <img src="assets/Logo's/01-funda-Orange.svg" alt="logo funda" class="funda-logo">
      <nav>
          <ul class="navlist-left">
              <li class="navlist-left-menu"><a href="#">Menu</a></li>
              <li class="sidebarmenu"><a href="#"><svg xmlns="http://www.w3.org/2000/svg" height="30" viewBox="0 -960 960 960" width="27"><path d="M120-240v-80h720v80H120Zm0-200v-80h720v80H120Zm0-200v-80h720v80H120Z"/></svg></a></li>
          </ul>
    
          <ul class="navlist-right">
              <li><a href="#">Mijn huis</a></li>
              <li><a href="#">Profiel</a></li>
          </ul>
      </nav>
    </header>
</details>

2. **Duidelijke bestandsnamen en mappenstructuur:**
   - Ik heb zinvolle bestandsnamen gebruikt en een goed georganiseerde mappenstructuur opgezet, wat de projectorganisatie ten goede komt.


3. **Externe lettertypen geïntegreerd:**
   - Ik heb een succesvol externe lettertypen (Google Fonts) geïntegreerd in mijn HTML, waardoor je verschillende lettertypen in je ontwerp kunt gebruiken.

<details>
<summary>Voorbeeld</summary>
 
```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:opsz,wght,FILL,GRAD@20..48,100..700,0..1,-50..200">
```

</details>

4. **Consistent kleurenpalet gebruikt:**
   - Ik heb consequent dezelfde kleuren gebruikt in mijn ontwerp, zoals de blauwe kleur kenmerkend van uit Funda die dat ook gebruikt voor de huis namen, wat zorgt voor een uniform visueel uiterlijk.

5. **Doordachte class naming-conventie:**
   - Ik heb duidelijke en betekenisvolle klassenamen gebruikt voor HTML-elementen en CSS-regels, waardoor anderen gemakkelijk de structuur van mijn document kunnen begrijpen en wijzigingen kunnen aanbrengen.

<details>
<summary>Voorbeeld</summary>
 
```html
<div class="house-text">
        <div class="ht1"><h4>Saschaweg 20</h4></div>
        <div class="ht2"><p>$1.600 /maand <br> 1037 RK Zaandam</p></div>
    </section>
    <section class="sec8">
      <img
        src="assets/brabant huis.jpg"
        alt="funda_4"
        width="150"
        height="150"
        class="image-with-text"
      />

```

</details>
</details>




<details>
<summary>Jasper</summary>

### CSS Grid Layout
In de CSS wordt een consistent gebruik van de CSS Grid Layout-conventie gevolgd voor de indeling van de webpagina. Dit wordt gedaan door het definiëren van het raster met `grid-template-columns` en `grid-template-areas`.

<details>
<summary>Voorbeeld</summary>

```css
body {
  background-color: rgba(255, 255, 255, 255);
  display: grid;
  grid-template-columns: 1fr 3fr 0.5fr 3fr 1fr;
  grid-template-rows: 0.5fr 0.25fr 0.125fr 0.125fr 0.125fr 0.125fr 0.125fr 0.125fr 1fr 1fr 1fr 1fr;
  grid-gap: 1rem;
  grid-template-areas:
    "header header header header header"
    ". h1 h1 h1 ."
    ". sec1 sec1 sec1 ."
    ". sec2 sec2 sec2 ."
    ". sec3 sec3 sec3 ."
    ". sec4 sec4 sec4 ."
    ". div div div ."
    ". h2 h2 h2 ."
    ". sec5 sec5 sec5 ."
    ". sec6 sec6 sec6 ."
    ". sec7 sec7 sec7 ."
    ". sec8 sec8 sec8 .";
  font-family: sans-serif;
  margin: 0;
  overflow-x: hidden;
}
```

</details>

### Externe Font-familie
In de CSS wordt een aangepaste lettertypefamilie gedefinieerd met `@font-face` voor het lettertype "ProximaNova". Dit helpt bij het handhaven van een consistente typografie op de website.

<details>
<summary>Voorbeeld</summary>

```css
@font-face {
  font-family: "ProximaNova";
  src: url(../assets/Fonts/ProximaNova-Regular_2607783814[2260].otf);
}
```

</details>

### Responsive Design
Er is een media query gebruikt om de lay-out van de website aan te passen aan verschillende schermgroottes. Dit zorgt voor een responsief ontwerp dat goed werkt op zowel grote als kleine schermen.

<details>
<summary>Voorbeeld</summary>

```css
@media (min-width: 1125px) {
  body {
    background-color: rgba(255, 255, 255, 255);
    display: grid;
    grid-template-columns: 2fr 3fr 0.5fr 3fr 2fr;
    grid-template-rows: 0.5fr 0.25fr 0.25fr 0.25fr 0fr 0.25fr 1fr 1fr;
    grid-gap: 0.5rem;
    grid-template-areas:
      "header header header header header"
      ". h1 h1 h1 ."
      ". sec1 . sec2 ."
      ". sec3 . sec4 ."
      ". div div div ."
      ". h2 h2 h2 ."
      ". sec5 . sec7 ."
      ". sec6 . sec8 .";
    font-family: sans-serif;
    margin: 0;
  }

  .house-text {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    grid-template-rows: 0.5fr 1fr;
    border: 0 solid rgba(255, 255, 255, 0);
    background-color: unset;
    grid-gap: 0rem;
    grid-template-areas:
      "ht1 ht1 like"
      "ht2 popup popup";
    font-family: sans-serif;
    margin: 0;
  }

  .ht1 h4 {
    margin-left: 1rem;
    color: #0071b3;
  }
}

```

</details>

### CSS Selectors
Er wordt gebruik gemaakt van verschillende CSS-selectors zoals elementselectoren (`body`, `header`, `li`), klassenselectoren (`.popup`, `.like`), en ID-selectoren (`#aantal-huizen`). Dit helpt bij het toepassen van stijlen op specifieke elementen.

<details>
<summary>Voorbeeld</summary>

```css
.house-text {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr 1fr;
  grid-template-rows: 0.5fr 1fr 1fr;
  border: 0 solid rgba(255, 255, 255, 0);
  background-color: unset;
  grid-gap: 0rem;
  grid-template-areas:
    "ht1 ht1 ht1 like"
    "ht2 ht2 ht2 ht2"
    "popup popup popup popup";
  font-family: sans-serif;
  margin: 0;
}

.ht1 {
  grid-area: ht1;
  border: 0 solid rgba(255, 255, 255, 0);
  background-color: unset;
}

.ht1 h4 {
  color: #0071b3;
}

.like {
  position: relative;
  justify-self: right;
  grid-area: like;
  background-color: lime;
  border-radius: 50%;
  right: 0;
  width: 1.5em;
  height: 1.5em;
  margin-right: 1em;
  margin-top: 1em;
}

.popup {
  position: relative;
  display: none;
  background-color: greenyellow;
  z-index: 10;
  border: rgba(0, 0, 0, 0);
  margin-right: 0.5em;
  margin-bottom: 0.5em;
  grid-area: popup;
  height: 75%;
}

.like:hover {
  position: relative;
  justify-self: right;
  border-radius: 50%;
  right: 0;
  width: 1.5em;
  height: 1.5em;
  background-color: greenyellow;
}
```

</details>

### JavaScript Event Listeners
In de JavaScript-code worden event listeners gebruikt om interacties aan de website toe te voegen. Deze worden op de juiste manier toegepast op elementen, zoals mouseover- en click-events voor de "like"-knoppen en "sidebarmenu"-knoppen, wat zorgt voor interactiviteit en een betere gebruikerservaring.

<details>
<summary>Voorbeeld</summary>

```javascript
// Function to show the popup by class name
function showPopup() {
  const popups = document.getElementsByClassName("popup");
  for (const popup of popups) {
    popup.style.display = "flex";
  }
}

// Function to close the popup by class name
function closePopup() {
  const popups = document.getElementsByClassName("popup");
  for (const popup of popups) {
    popup.style.display = "none";
  }
}

function showSidebar() {
  const sidebar = document.querySelector(".sidebar");
  sidebar.style.display = "flex";
}
function hideSidebar() {
  const sidebar = document.querySelector(".sidebar");
  sidebar.style.display = "none";
}

// Event listener for all frame-view-buttons
document.querySelectorAll(".like").forEach((button, index) => {
  button.addEventListener("mouseover", () => {
    showPopup();
  });
});

// Event listener for all frame-view-buttons
document.querySelectorAll(".like").forEach((button, index) => {
  button.addEventListener("click", () => {
    showPopup();
  });
});

// Event listener for all frame-view-buttons
document.querySelectorAll(".like").forEach((button, index) => {
  button.addEventListener("mouseout", () => {
    closePopup();
  });
});

// Event listener for all frame-view-buttons
document.querySelectorAll(".sidebarmenu").forEach((button, index) => {
  button.addEventListener("click", () => {
    showSidebar();
  });
});

// Event listener for all frame-view-buttons
document.querySelectorAll(".sidebarexit").forEach((button, index) => {
  button.addEventListener("click", () => {
    hideSidebar();
  });
});

```

</details>
</details>

## Gekozen code conventies
Nadat we allerlei voorbeelden en regels hadden opgezocht die ons geschikt leken voor onze eigen conventie, hebben wij uiteindelijk de volgende regels meegenomen in onze eigen code. 
1. Elementen moeten op een juiste manier worden afgesloten. Hieronder een voorbeeld waaruit blijkt wat goed en niet goed is. Zorg ervoor dat je dus bijvoorbeeld geen onnodige spaties toevoegt binnen je code.

    
juist
    
```
    <br/>
```
    
onjuist

```    
    <br />
```



2. Gebruik HTML voor het juiste doel. Dat betekent onder andere dat je elementen moet gebruiken waarvoor ze zijn gemaakt. Gebruik bijvoorbeeld kopelementen voor kopteksten, p-elementen voor alinea's, a-elementen voor ankers, enz. Dit is belangrijk vanwege de toegankelijkheid, het hergebruik en de efficiëntie van de code. 
3. Zorg dat je gebruik maakt van consistente indentatie en opmaak binnen de layout. De HTML- en CSS-code moeten netjes worden geïmplementeerd en gestructureerd, wat de leesbaarheid zou moeten verbeteren. 
4. Gebruik geen hoofdletters in je code! 
    
    juist
    
    ```css
    #selector-1 {
        background: #fff;
        display: block;
        margin: 0;
        margin-left: 20px;
    }
    
    ```
    
    Onjuist
    
    ```css
    #selector-1 {
        background:#FFFFFF;
        display: BLOCK;
        margin-left: 20PX;
        margin: 0;
    }
    ```

5. Verder is het belangrijk dat alle id's en classes logische namen krijgen. Het zou dan betekenen dat je dus moet specificeren per onderdeel, zodat alles logisch onder elkaar kan staan.

## Gebruikte code
Hieronder kan je een voorbeeld zien van een van de lijnen code waarin deze regels in voorkomen.
