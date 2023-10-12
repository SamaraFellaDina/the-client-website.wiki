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