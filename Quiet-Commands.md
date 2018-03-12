# Silent Commands
TODO: Format this nicely and give more examples

Any command which broadcasts messages can be explicitly silenced using a -s flag, eg:
```
/ban Gandalf -s You shall not pass!
```

Would result in Gandalf being banned, with the reason "You shall not pass!". The only people informed of the ban will be:
* Gandalf
* The admin who ran the command
* Console
* Anyone with the maxbans.silent permission