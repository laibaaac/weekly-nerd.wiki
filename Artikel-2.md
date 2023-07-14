# "Hello you there?" "Hmm 🧐 maybe?"

## Introduction
Real-time communication has become increasingly important for web applications. Whether it's chat applications, collaborative tools, or live data updates, the need to exchange information instantly between web browsers and servers is crucial.
WebSockets provide are a solution to provide real-time data. In this Article i will be talking about WebSockets, what they are and how you canimplement them in your code. 

## What are WebSockets?
WebSockets are a technology that allows real-time communication between web browsers and servers (like Whatsapp). WebSockets establish a persistent connection that remains open as long as needed. During the connection real-time data is exchanged, you can build really powerfull applications (like we did during the subject Real time web, in the minor web development)


## How Do WebSockets Work?
WebSockets follow a simple handshake process to establish a connection between the client (web browser) and the server. The handshake begins with an HTTP or HTTPS request sent by the client to the server, expressing its intention to upgrade the connection to a WebSocket.

Once the server approves the upgrade, both the client and the server can start sending messages to each other directly over the WebSocket connection. These messages can be of any format, such as text or data, allowing for data exchange.

WebSockets also support advanced features like multiplexing, where multiple messages can be sent over the same connection, and event-driven communication, where the server can push data to the client without requests.

## Implementing WebSockets in Your Code
Implementing WebSockets into your web application is quite straightforward. Most modern programming languages provide WebSocket libraries or modules that handle the underlying WebSocket protocol, making it easier for developers to implement real-time communication.

Here is an overview of the implementation in your code:

```javascript
// Step 1: Create a WebSocket object and provide the server URL
const socket = new WebSocket('wss://example-server.com');

// Step 2: Define functions to handle WebSocket events
socket.onopen = function() {
  console.log('Connected to the server!');
  socket.send('Hello server!');
};

socket.onmessage = function(event) {
  console.log('Message received: ' + event.data);
};

socket.onclose = function() {
  console.log('Connection to the server closed!');
};

// Step 3: Send a message to the server
function sendMessage(message) {
  socket.send(message);
}
```

In this example, we create a WebSocket object by providing the server URL. We define functions to handle various WebSocket events, such as `onopen`, `onmessage`, and `onclose`. When the connection is established, we send a message to the server, and if we receive a message from the server, we display it using `console.log()`. The `sendMessage()` function allows sending messages to the server.

## Advantages of WebSockets
WebSockets offer several advantages over traditional polling or long-polling techniques for real-time communication:

1. **Efficiency**: WebSockets eliminate the need for continuous requests, reducing unnecessary network traffic and server load. The persistent connection allows for instant data transfer.

2. **Real-time Updates**: With WebSockets, updates are delivered to clients in real-time, providing instant data synch on multiple devices or users.

3. **Bi-directional Communication**: WebSockets provides seamless bidirectional communication, allowing both the client and server to initiate data transfer at any time.

4. **Low Latency**: WebSockets minimize latency by eliminating the overhead associated with establishing new connections for each request. This makes them ideal for applications that require instant data exchange.

## Conclusion
WebSockets provide a simple and effective way to enable real-time communication between web browsers and servers. They allow for easy exchange of real-time data. By using WebSockets, we can build real-time chat apps, collaboration platforms, and other interactive applications.

## Sources
- https://developer.mozilla.org/en-US/docs/Web/API/WebSocket
- https://www.geeksforgeeks.org/what-is-web-socket-and-how-it-is-different-from-the-http/
- https://medium.com/neocoast/websockets-a-brief-explanation-and-practical-use-d60d724c1b39 