# Basic structure of a DiscordClient

First you need to make a new DiscordClient

`DiscordClient client = new DiscordClient();`

Then there are 2 ways of starting a client:
* `client.Start(email, password);`
* `client.StartBot(botToken);`

For receiving events you need to assign them to a function:

```
client.OnClientOpened += ClientOpened;

private void ClientOpened(object s, DiscordEventArgs e) 
{

}
```

But before you can receive events you'll need to update the client through unity (mostly this is done inside the Update() function)

`client.Update();`

For stopping the client (mostly this is done inside the OnDestroy() function)

`client.Stop();`

Putting these together you can create something like this:

```
private DiscordClient client;

void Start ()
{
	// Start the bot
	client = new DiscordClient();
	client.StartBot(botToken);

	// Listen for events
	client.OnClientOpened += ClientStarted;
	client.OnClientClosed += ClientClosed;
	client.OnMessageCreated += MessageReceived;
}

void Update()
{
	// Update the client
	client.Update();
}

void OnDestroy()
{
	// Stop the client
	if (client.isOnline)
	{
		client.Stop();
	}
}
```