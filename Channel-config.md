Channel config is a XML file specific to a channel joined that contains information about which modules are enabled, username on Speedrun.com etc. It does NOT contain. Channel configs are stored in:
* ```<Work Folder>/Bot/Channels/<channel_name>.xml```

Properties stored in this file can be set either via the Suibot-V2-Windows UI using:
* ```Channels -> Edit channel settings -> <channel_name> -> General features```

or using ``!setProperty`` command:
*```!setProperty <property name> <value>```

* e.g. ```!setPropety QuotesEnabled true```

Note to use !setProperty command, a user has to have at least moderator rights.