# Intro
Op 19 April hadden wij een presentatie van de Weekly nerd gastspreker Hidde de Vries. Hidde de Vries is een front-end developer en werkt bij W3C web accesibility. Hidde is een toegankelijkheids expert.
 
Hij gaat tijdens de presentatie meer praten over de nieuwe web features (css)

# Dialogs en modals
In the beginning content was linear. Today it can overlap in all sorts of ways.

Dialogs zijn vensters die tijdelijk verschijnen om de gebruiker specifieke informatie te tonen of om acties te vereisen, waarbij de achtergrond vaak wordt donker. Modals zijn vergelijkbaar, maar leggen de focus op een specifiek deelvenster waarin de gebruiker taken kan uitvoeren of gegevens kan invoeren. Beide elementen helpen bij het verbeteren van de user experience door  interacties mogelijk te maken zonder de rest van de pagina te verstoren

Hidde adviseert de volgende: "A modal element is a drastic measure, as the user can do nothing else. Use it sparingly!" 

# Modals vs non-modals

Verschillen tussen een modal en een non model:
- Modal: enige element waar de gebruiker kan interacteren 
- Non-modal: kan er gebruik worden gemaakt van andere delen op de pagina

# Light dismiss vs explicit dismiss

Light dismiss: een pop up die van zelf sluit

Explicit dismiss: Op het kruisje klikken/ op een button klikken, om het kleine venster te kunnen sluiten

# Z-index vs top-layer
Z-index : wat komt precies er op? (in css bepalen welke element op een ander komt)

Top-layer: een laag bovenop de allerhoogste z-index.


# Backdrop
Sommige elementen hebben een backdrop, met een achtergrond en de element zit op alles boven op, maar in css kan je dit makkelijk doen door ::backdrop.

# Keyboard focus trap
Het is belangrijk om te voorkomen dat de focus met de Tab-toets uit een component gaat. Dit zou altijd tijdelijk moeten zijn.

# Popover
- Kan worden toegevoegd aan elk element
- Niet altijd zichtbaar
- geen default role

Wordt gebruikt voor componenten zoals datumkiezers, tooltips, menu's, enz.
Popovers hebben een bovenste laag en kunnen gesloten worden door op de "esc" toets te drukken.

Dialogen hebben betere ondersteuning in vergelijking met popovers. 

# Reflectie
We hebben door Hidde kennis kunnen maken met de nieuwste features (in css). Ik weet nu meer over de nieuwe features en ga zeker de feature pop over en nog andere toepassen in toekomstige applicaties. Heel handig!



