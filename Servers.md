# Creating a server

To create a server you need the client, a servername, region and a servericon is optional.

You can get the regions the from misc. functions.
The servericon is a Texture2D.

`client.CreateServer(servername, region, icon);`

# Basic functionality of a server

When you got a DiscordServer object you can edit or delete the server, but you need to have the permission todo that.

```
server.Edit(servername, region, verificationLevel, afkchannel, timeout, icon, splash);
server.ChangeOwner(newOwner);
server.Delete();
server.Leave();
```

# Advanced functionality

```
server.GetInvites();
server.GetOfflineMembers(filter, limit);
StartCoroutine(server.GetIcon());
StartCoroutine(server.GetSplash());
```