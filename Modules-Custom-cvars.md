Cvars module allows to create and store custom commands that the bot responds to.

Content of custom cvars is stored in:
* ```Bot/Channels/<Channel>/Cvars.xml```

# Basic usage
* ```!<command name>``` - Responds to command

# Adding a cvar
To add the cvar a user has to be a moderator. Adding cvars can be done via command:
* ```!cvar add <cvar name> <response>```
Example:
* ```!cvar add test Test response.```

# Removing cvar
To remove the cvar a user also have to be a moderator. Removing cvar is done via command:
* ```!cvar remove <cvar id>```    
or    
* ```!cvar remove <cvar name>```

Cvar names are NOT case sensitive!