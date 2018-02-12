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

Permission: `maxbans.ban`

## Mute
This command mutes a user. A muted user can't speak in public chat. If you want to prevent the player from using commands, you can configure it in the [Config.yml](Configuration) file. Just list the commands you want to be blocked when a player is muted, such as:
```yml
["me", "say", "broadcast", "whisper", "tell"]
```

Permission: `maxbans.mute`

## IP Ban
This command works similar to the [Ban Command](#Ban) by preventing a player from joining. It also bans the players IP address, preventing anyone who uses the same address from joining. This usually means that anyone in the same house, building or school won't have access to your server until the ban is lifted. If you wish to simply ban an address and not a player, you can do so by specifying the address instead of the players name. You can lift the ban using the [Unban Command](#Unban).

Some examples of the IP ban command are:
```
/ipban Merlin 5 hours Wizards are not allowed
/ipban Merlin Wizards are not allowed
/ipban 123.45.6.101 Wizards are not allowed
```

By banning a player explicitly, if even their address changes, they will continue to be banned.  Beware that this command doesn't work very well against players who receive [dynamic ip](https://www.iplocation.net/static-vs-dynamic-ip-address).

Permission: `maxbans.ipban`

## IP Mute
This command works similar to the [Mute](#Mute) and [Ban](#Ban) commands. It prevents anyone from a targeted address from chatting. You can lift a mute by using the [Unmute Command](#Unmute). Examples of this command are:
```
/mute Merlin 5 hours No spellcasting!
/mute Merlin No spellcasting!
/mute 123.45.6.101 No spellcasting!
```

Permission: `maxbans.ipmute`

## Warn
The warn command is a tricky one and requires some [Config.yml](#Configuration) setup first. The command gives a player a warning. The punishment is determined by how many warnings the player has. For example, this might happen:

```
/warn Gandalf Blocking the passage
Gandalf was warned by Console. Reason: Blocking the passage
/warn Gandalf Still blocking the passage
Gandalf was warned by Console. Reason: Still blocking the passage
Gandalf was kicked by Console. Reason: Still blocking the passage (Warning #2)
/warn Gandalf Stop blocking the passage
Gandalf was banned by Console for 1 hour. Reason: Stop blocking the passsage (Warning #3)
```

Notice that there are three stages of warnings here. The first, is simply a message stating the player was given their first warning. The second, the player is kicked. Finally, the after a third warning, the player is banned for 1 hour.

Warnings will expire after a configurable amount of time. In your [Config.yml](Config), you can see it defined as 3 days by default:
```yml
warnings: 
    duration: "3 days"
```

Permission: `maxbans.warn`

## Unban
This command can be used to lift an existing ban on a player or IP address. Bans can be lifted by doing:
```
/unban Gandalf
/unban 123.45.62.101
```

Note that, if the player is banned through an IP ban, the IP ban will be lifted.

Permission: `maxbans.unban`

## Unmute
This command can be used to lift an existing mute on a player or IP address. Mutes can be lifted by doing:
```
/unmute Gandalf
/unmute 123.45.62.101
```

Note that, if the player is bmuted through an IP ban, the IP ban will be lifted

Permission: `maxbans.unmute`

## Kick
This command kicks the player from the server with an optional message. The player may rejoin immediately. Kicks can be dealt by using:
```
/kick Gandalf Wizarding is not allowed
```

A kick can only target a player and not an IP address, at present.

## IP Lookup
The address lookup command provides the moderator with useful information to discover the identity of a player. It gives them access to the address, ban and mute status, warning history and country of the player in question. They can also view accounts which use the same IP address. Usage looks like:

```
/iplookup Gandalf
/iplookup 123.45.62.101
```

* **Note**: You can configure the format of this message inside messages.yml

Permission: `maxbans.iplookup`

## Lockdown
The lockdown command prevents players from joining the server. It's a useful manual-defence tool against bot attacks and helps assist when setting up a server initially. There are four modes for this:

Mode | Effect
-|-
Off | Anyone can join
New | Accounts created in the last 30 minutes can't join
Join | Users who are currently playing can continue to play. Players can't reconnect though.
All | All users are kicked and nobody may rejoin. May only be done from the console

Permission: `maxbans.lockdown`

## History
The history command lets a user view all the historical actions performed on a player or address. The player is optional, or can be replaced with an IP address. A page number can also be used as the second argument. Usage works like this:
```
/history
/history Gandalf
/history 123.45.62.101
/history Gandalf 2
```

Permission: `maxbans.history`