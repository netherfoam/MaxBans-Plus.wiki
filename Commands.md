# Command List
Here's the official list of supported commands in MaxBans Plus:
* /ban <user> [duration] [message]
* /mute <user> [duration] [message]
* /ipban <user|address> [duration] [message]
* /ipmute <user|address> [duration] [message]
* /warn <user> [message]
* /unban <user|address>
* /unmute <user|address>
* /kick <user> [message]
* /iplookup <user>
* /lockdown <ALL|JOIN|NEW|OFF> [message]
* /history [page] [user]

---

## Ban
This command bans a user, either permanently or until it expires. If you want to prematurely end a ban, you can unban the user using the [Unban](#Unban) command. A banned player will be kicked and not allowed to join the server while the ban is active.

Some examples of the ban command are:
```
/ban Merlin 5 hours Wizards are not allowed
/ban Merlin Wizards are not allowed
/ban Merlin 5 hours
```

You'll notice that the reason and time are optional in the command. Bans with no time given are permanent.

## Mute
This command mutes a user. A muted user can't speak in public chat. If you want to prevent the player from using commands, you can configure it in the [Config.yml](Configuration) file. Just list the commands you want to be blocked when a player is muted, such as:
```yml
["me", "say", "broadcast", "whisper", "tell"]
```