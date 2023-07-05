# "Hello you there?" "Hmm 🧐 maybe?"

## Intro
Om real time data naar elkaar te kunnen versturen worden er WebSockets gebruikt, je kan basically met elkaar chatten. In dit artikel ga ik vertellen wat WebSockets zijn, hoe je WebSockets in je eigen code kunt gebruiken om realtime communicatie mogelijk te maken.

## Wat zijn WebSockets
WebSockets zijn een soort technologie waarmee webbrowsers en servers direct en continu met elkaar kunnen communiceren. Net als whatsapp kan je tot elkaar praten, daar wordt ook WebSockets gebruikt. De WebSockets stellen de browser en de server in staat om op elk moment berichten naar elkaar te sturen, zonder dat er steeds nieuwe verbindingen moeten worden geopend. Hierdoor kunnen we realtime data uitwislen zonder vertraging.

## Code 
Ik laat hier zien hoe de WebSockets geïmplementeerd kunnen worden in je code. 

```javascript
// Stap 1: Maak een WebSocket-object en geef de server-URL op
const socket = new WebSocket('wss://voorbeeldserver.com');

// Stap 2: Definieer functies om berichten te verzenden en te ontvangen
socket.onopen = function() {
  console.log('Verbonden met de server!');
  socket.send('Hallo server!');
};

socket.onmessage = function(event) {
  console.log('Bericht ontvangen: ' + event.data);
};

// Stap 3: Sluit de WebSocket-verbinding wanneer dat nodig is
socket.onclose = function() {
  console.log('Verbinding met de server verbroken!');
};

// Stap 4: Verstuur een bericht naar de server
function verzendBericht(bericht) {
  socket.send(bericht);
}
```

In dit voorbeeld roepen we de WebSockets op. Vervolgens definen we de functies om berichten te verzenden en te ontvangen. Wanneer de verbinding onstaan, wordt het bericht 'Hallo server!' naar de server gestuurd. Als we een bericht van de server ontvangen, wordt het weergegeven door de console.log. 

## Conclusie
WebSockets bieden een eenvoudige en effectieve manier om realtime communicatie mogelijk te maken tussen webbrowsers en servers. Zo kan je makkelijk real time data uitwisseln. Door WebSockets te gebruiken, kunnen we realtime chat-apps, samenwerkingsplatforms en andere interactieve toepassingen bouwen. 