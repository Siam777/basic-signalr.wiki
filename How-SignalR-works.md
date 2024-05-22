### Connection and Hubs

**Connections**: SignalR establishes a persistent connection between the client and server. This connection is used to send messages in both directions.
 As per Wiki, "HTTP persistent connection, also called HTTP keep-alive, or HTTP connection reuse, is the idea of using a single TCP connection to send and receive multiple HTTP requests/responses, as opposed to opening a new connection for every single request/response pair. The newer HTTP/2 protocol uses the same idea and takes it further to allow multiple concurrent requests/responses to be multiplexed over a single connection."

![image](https://github.com/Siam777/basic-signalr/assets/48563560/a046ab74-85d7-4753-b065-ee2daf4f7436)

**Hubs**: Hubs are high-level pipelines that handle communication between the client and server. We can define methods in a hub class, and clients can call these methods directly.

### Transports

* **WebSockets**: If the client and server support WebSockets, SignalR will use this protocol. WebSockets provide the best performance and lowest latency.
* **Server-Sent Events (SSE)**: If WebSockets are not available, SignalR will use SSE for communication.
* **Long Polling**: As a fallback, SignalR uses long polling, where the client repeatedly polls the server for updates.

### SignalR Workflow

* **Establishing a Connection**: When a client wants to start a real-time connection, it sends a request to the SignalR server.
* **Negotiation**: The server and client negotiate the best transport method (WebSockets, SSE, or long polling).
* **Communication**: Once the connection is established, the server can push updates to the client, and the client can send messages to the server.

