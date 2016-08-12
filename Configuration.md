##Tinybot configuration
Tinybot comes with some basic configuration settings, these can be found on line [13](https://github.com/nortxort/tinybot/blob/master/tinybot.py#L13) in tinybot.py. The default configuration should work in most cases, but you can change it to fit your needs.

**prefix** - The prefix for commands.

**key** - This key is a unique bot controller key, the key should be at least 6 characters long. With this key a user can gain access to certain  commands that are only else available to moderators. Choose who you give this key to with care. For more info about what commands needs a key, see [this](https://github.com/nortxort/tinybot/wiki/Commands). **NOTE**: *If the bot is in the room, only a user using the room owner account or a super moderator can change this key.*

**super\_key** - This key is a unique super moderator key, the key should be at least 8 characters long. With this key a user has unlimited access to all commands. This key should NOT be shared. For more info about what the super key gives access to, see [this](https://github.com/nortxort/tinybot/wiki/Commands). **NOTE**: *It is only possible to be a super moderator if the bot is using the room owner account.*


**bot\_msg\_to\_console** - Shows all public bot messages in console and the chat log if chat_logging is enabled in pinylib. **NOTE**: *i am not sure if this will stay.*

**auto\_message\_enabled** - If this is set to True, the bot will send a random message  from a list of messages every X minutte. This can be useful in a room with low activity. The basic idea was to have the bot send a message every now and again to keep it from dying/timing out.

**public\_cmds** - If set to True, then the public commands can be used by any user.

**debug\_to\_file** - Setting this to True will log information from core files and sub modules in pinylib and tinybot. The name of the debug file can be set with *debug\_file\_name*. The location of this log will be in the root directory. It is not recommended to leave this set to True for a long period of time, as this file can get rather big.

**auto\_message\_interval** - The interval for sending auto messages if *auto\_message\_enabled* is True.

**nick\_bans** - The name of the file that contains nicks that are auto banned/kicked.
The location of the file is \files\roomname\

**account\_bans** - The name of the file that contains accounts that are auto banned/kicked.
The location of the file is \files\roomname\

**ban\_strings** - The name of the file that contains strings(words) that are auto banned/kicked. The location of the file is \files\roomname\

**debug\_file\_name** - The name of tinybots debug log.