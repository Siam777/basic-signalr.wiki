To develop SignalR Application, we need 2 things in our Application. 

1. HUB Class(Server side)
1. SignalR Clients(Client side)

SignalR supports almost clients for all technologies. If we look at this, it has a client for Web, Android, iPhone, etc.

![image](https://github.com/Siam777/basic-signalr/assets/48563560/f44f22d7-111d-4c0b-9fab-17b479a9be08)


Install the nugget package: Microsoft.AspNetCore.SignalR.Client

### SignalR client installation

 ```
 npm init
 ```
 ```
 npm install @microsoft/signalr 
 ```

### MessageHub Class
```
using Microsoft.AspNetCore.SignalR;

namespace Practical.AspNetCore.SignalR
{
   public class MessageHub : Hub
   {

      public Task SendMessageToAll(string message)
      {
         return Clients.All.SendAsync("ReceiveMessage", message);
      }

      public Task SendMessageToCaller(string message)
      {
         return Clients.Caller.SendAsync("ReceiveMessage", message);
      }

      public Task SendMessageToUser(string connectionId, string message)
      {
         return Clients.Client(connectionId).SendAsync("ReceiveMessage", message);
      }

      public Task JoinGroup(string group)
      {
         return Groups.AddToGroupAsync(Context.ConnectionId, group);
      }

      public Task SendMessageToGroup(string group, string message)
      {
         return Clients.Group(group).SendAsync("ReceiveMessage", message);
      }

      public override async Task OnConnectedAsync(){
         await Clients.All.SendAsync("UserConnected", Context.ConnectionId);
         await base.OnConnectedAsync();
      }

       public override async Task OnDisconnectedAsync(Exception ex){
         await Clients.All.SendAsync("UserDisconnected", Context.ConnectionId);
         await base.OnDisconnectedAsync(ex);
      }

   }
}
```
* **OnConnectedAsync** is an overridden method inherited from the Hub class and is executed once a connection between the client and the server is established. This basically creates a bi-directional communication channel per connection per client.
