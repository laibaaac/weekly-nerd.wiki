# POP POP POP-OVERS 

## Intro
Tijdens de Weekly Nerd van Hidde de Vries kwam ik onlangs iets interessants tegen: een nieuwe CSS-eigenschap genaamd "pop-over". Dit element wordt gebruikt voor het maken van interactieve en gebruiksvriendelijke interfaces. In dit artikel heb ik het over de nieuwe CSS-eigenschap popover. 


## About
De popover is een CSS-eigenschap waarmee je een info overlay kunt tonen wanneer een element wordt aangeklikt of wanneer de muis over hovert. Het is een handige manier om extra info, context of interactie aan de gebruiker te laten zien zonder de user experience te verstoren.

## Code
Het gebruik van de popover CSS-eigenschap is best makkelijk. Je begint met het selecteren van een element waarop je de popover wilt activeren, bijvoorbeeld een knop of een link. Daarna define je de stijlregels voor de popover in je CSS. 
Zie hier een voorbeeld:

```css
.btn {
  position: relative;
}

.btn::after {
  content: attr(data-popover-content);
  position: absolute;
  top: 100%;
  left: 50%;
  transform: translate(-50%, 0);
  background-color: #ffffff;
  padding: 10px;
  border-radius: 4px;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.2);
  display: none;
}

.btn:hover::after {
  display: block;
}
```

In dit voorbeeld wordt de  pseudoklasse `::after` om de stijl van de popover te definen. Met behulp van de `content`-eigenschap kun je de tekstinhoud van de popover weergeven. Deze tekst wordt opgeslagen in het `data-popover-content`-attribuut van het element. Door de `display`-eigenschap te wijzigen naar "block" wanneer de muis erover hovert, wordt de popover getoond.

## Conclusie
Met de introductie van de popover CSS-eigenschap kunnen we nu op een eenvoudige en mooie manier informatieve overlays toevoegen aan onze websites. Dit opent nieuwe mogelijkheden om de UX te verbeteren en gebruikers relevante info te bieden. Het is belangrijk om te vermelden dat niet alle browsers de popover-functionaliteit volledig ondersteunen, dus is het handig om een fallback hiervoor te verzinnen. 

Al met al is de popover CSS-eigenschap een waardevolle toevoeging. Het stelt ons in staat om interacties te verbeteren en gebruikers op makkelijke manier te voorzien van relevante info. 