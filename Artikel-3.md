# I like it Picasso 👩‍🎨🎨

## Intro 
Tijdens de Weekly Nerd van Servin Nissen (Level30Wizards) werd ik gefascineerd door de HTML-element canvas en WebGL. 
Hierover wou ik wat meer onderzoeken
In dit artikel zal ik uitleggen wat het canvas en webGL precies is en hoe je het kan implementeren in je code.

## Canvas
Het canvas is een HTML-element waarmee dynamische, interactieve afbeeldingen en animaties kunnen worden gemaakt. Het biedt een leeg gebied waarop je met behulp van JavaScript grafische elementen kunt tekenen. 
Het canvas kan worden gebruikt voor allerlei toepassingen, variërend van eenvoudige tekeningen tot complexe spelletjes en datavisualisaties.


## WebGL
WebGL is een API die je kunt gebruiken op het canvas. De API is speciaal ontworpen voor het renderen van 3D- en 2D-graphics in webbrowsers.
Het maakt gebruik van de grafische kaart van een computer om complexe visuele effecten mogelijk te maken.

## Code
Om WebGL toe te voegen aan het canvas, moet je eerst een WebGL-context oproepen. 

Zie hier een voorbeeld:

``` HTML
<canvas id="myCanvas"></canvas>
```

```JavaScript
const canvas = document.getElementById('myCanvas');
const gl = canvas.getContext('webgl');

if (!gl) {
  // Geef een foutmelding als WebGL niet wordt ondersteund
  alert('WebGL wordt niet ondersteund in deze browser');
}

// Voeg hier je WebGL-code toe
```

Zodra je een WebGL-context hebt opgeroepen, kun je gebruikmaken van WebGL-shaders om complexe grafische effecten te creëren. Shaders zijn kleine programma's die op de GPU worden uitgevoerd en worden gebruikt om de weergave van geometrie en pixels te manipuleren. Met shaders kun je kleuren, texturen, verlichting en andere visuele aspecten aanpassen (PS het is zeer wiskundig, ik zou een library hiervoor downloaden). 

## Conclusie
Door de combinatie van het canvas en WebGL kan je 3D- en 2D-graphics maken. 
Door het gebruik van JavaScript en WebGL-shaders kun je makkelijk interactieve visualisaties maken. 

 



