There are some special functions inside the DiscordClient that might be useful.

# Status, etc

To set your status (gamestatus) you can do

`client.SetStatus(false, "Overwatch");`

To get active maintenances and upcoming maintenances

Both will fire the OnStatusReceived event

`client.GetActiveMaintenances();`

`client.GetUpcomingMaintenances();`

Both will fire the OnStatusReceived event.

To edit your profile

`client.EditProfile(avatar, email, username, password, newPassword);`

Any of these parameters can be null.

For creating private message channels

`client.CreatePrivateChannel(recipient);`

# Invites

Accepting invites only works for clients logged in with an account. This does not work with bots.

To get info over an invite

`client.GetInvite(invite);`

To accept an invite

`client.AcceptInvite(invite);`

For deleting an invite

`client.DeleteInvite(invite);`