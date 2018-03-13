## Mute
This command mutes a user. A muted user can't speak in public chat. If you want to prevent the player from using commands, you can configure it in the [Config.yml](Configuration) file. Just list the commands you want to be blocked when a player is muted, such as:
```yml
["me", "say", "broadcast", "whisper", "tell"]
```

Examples of this command are:
```
/mute Merlin 5 hours No spellcasting!
/mute Merlin No spellcasting!
```

Permission: `maxbans.mute`

## IP Mute
This command works similar to the [Mute](#Mute) and [Ban](#Ban) commands. It prevents anyone from a targeted address from chatting. You can lift a mute by using the [Unmute Command](#Unmute). Examples of this command are:
```
/ipmute 123.45.6.101 No spellcasting!
```

Permission: `maxbans.ipmute`

## Unmute
This command can be used to lift an existing mute on a player or IP address. Mutes can be lifted by doing:
```
/unmute Gandalf
/unmute 123.45.62.101
```

Note that, if the player is bmuted through an IP ban, the IP ban will be lifted

Permission: `maxbans.unmute`