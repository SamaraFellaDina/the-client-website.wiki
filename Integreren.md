# Integreren

### Integratie van JavaScript en CSS in de HTML-code

Hieronder wordt gedemonstreerd hoe de JavaScript- en CSS-code is geïntegreerd in de HTML-code van de website.

#### JavaScript

De JavaScript-code is toegevoegd aan het einde van de HTML-pagina binnen een `<script>`-element. Dit zorgt ervoor dat de JavaScript-functionaliteit wordt geladen en uitgevoerd nadat de HTML-pagina is ingeladen, wat een goede praktijk is.

<details>
<summary>Javascript Functionaliteit</summary>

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

### Uitleg

Zit dit in een mooi markdown block code:



Hier is de JavaScript-code uitgelegd in een Markdown-codeblok:


Deze JavaScript-code definieert verschillende functies en voegt event listeners toe aan specifieke elementen op de webpagina. Hier is een overzicht van wat de code doet:

showPopup(): Deze functie zoekt naar elementen met de class "popup" en stelt hun display-eigenschap in op "flex" om ze zichtbaar te maken.

closePopup(): Deze functie zoekt naar elementen met de class "popup" en stelt hun display-eigenschap in op "none" om ze te verbergen.

showSidebar(): Deze functie zoekt naar een element met de class "sidebar" en stelt zijn display-eigenschap in op "flex" om de zijbalk zichtbaar te maken.

hideSidebar(): Deze functie zoekt naar een element met de class "sidebar" en stelt zijn display-eigenschap in op "none" om de zijbalk te verbergen.

Event Listeners: Verschillende event listeners worden toegevoegd aan elementen met de class "like", "sidebarmenu", en "sidebarexit". Wanneer de gebruiker met de muis over een "like"-element gaat (mouseover), wordt de showPopup()-functie aangeroepen om een popup weer te geven. Als de muis uit het element beweegt (mouseout), wordt de closePopup()-functie aangeroepen om de popup te verbergen. De "sidebarmenu" en "sidebarexit" elementen worden gebruikt om de zijbalk weer te geven en te verbergen wanneer erop wordt geklikt.

Dit script voegt interactieve functies toe aan de webpagina, zoals het tonen van pop-ups en het beheren van de zijbalk, om de gebruikerservaring te verbeteren.