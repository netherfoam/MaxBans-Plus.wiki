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