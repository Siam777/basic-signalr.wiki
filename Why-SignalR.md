Let's see how traditional Pulling Web Applications work.

### Scenario1

Previously, when we were creating an Application like a chat app or something different, the first thing we would think is how to get the latest chats from the user, so we usually put a timer inside our page in the ASP.NET client, which calls the Web Service method or the Data access logic in every 5 seconds (depends on a timer) and updates the chat data on the client side.

This Application works perfectly for us, but it has too many problems.

Increase network traffic (In each particular time the  communication happens, there is a request to the Server and gets back a response from the Server.)
HTTP connections for the client-Server communication connection are re-established for each request.
Delay in receiving the data due to pooling time period.

![image](https://github.com/Siam777/basic-signalr/assets/48563560/3d537d57-5af9-42ba-b436-ffbb0493f164)

In real-time, lots of requests from the client are wasted when there is no updated data in the Server, and it returns null in the response. If we are not maintaining client app correctly, whole app also refreshes in each round trip.

![image](https://github.com/Siam777/basic-signalr/assets/48563560/d3d26543-ae66-446a-b18a-957985a06924)

When we need a continuous update from the Server, we will call the Server at a particular period of time, so in every request, a connection is established with the Server and checks for the update. If there is any update, it will talk to the client, so this is called Pulling.

![image](https://github.com/Siam777/basic-signalr/assets/48563560/a6a50377-3d79-4466-92cc-7feb6ff5c23c)

### Real-Time Pushing
SignalR support "server Push" is a functionality in which the Server code can call out client code in the Browser, using remote procedure calls(RPC). Server push means if any update occurs in the database, it just pushes the data to the client instead of creating a connection checking for the update, etc.

In SignalR, we have a persistent connection, which is established once in the beginning and remains.

![image](https://github.com/Siam777/basic-signalr/assets/48563560/65822987-c6f6-46c7-bf98-f6e84709b7ce)

