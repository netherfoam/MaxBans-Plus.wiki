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