Chat Filtering is a module that checks all messages in a chat that against the list of Regex syntaxes. Users with roles VIP / Trusted, Mods and SuperMods are excluded from filtering.

Content of filters is stored in:
* ```Bot/Channels/<Channel>/ChatFilters.xml```

# Adding a filter
Because regex can contain all sort of characters, it's bast to add it using SuiBot-V2-Windows frontend. It can however be added from the chat if the user is a moderator (or higher) using command:
* ```!chatfilter add <type> <filter>```

Example:
* ```!chatfilter add timeout (www\.|\:\/\/|\s)epicgames.com/store```

to filter out links to Epic Games Store.

Below is a table containing additional information about types:
| Type        | Should be followed by update? | Can specify duration? | Can provide response?
| ----------- |:----:|:-:|:-:|
| purge   | Optional |No |Yes|
| timeout | Yes      |Yes|Yes|
| ban     | Yes      |No |Yes|

# Updating filter
Filters can be updated either using GUI or by following command (mod status required):
* ```!chatfilter update <type> <filter id> response:"Your response"```

or in case of Timeout filters:
* ```!chatfilter update <type> <filter id> response:"Your response" duration:"Duration in seconds"```

Where ``<filter id>``, either ID (enumerated from 0) should be provided or alternatively word **last** can be used to update the last filter added. For example:
* ```!chatfilter update timeout last response:"No shilling for Tim Sweeney. GTFO", duration:"120"```
* ```!chatfilter update timeout 0 response:"Idk what I am doing at 7:00am without sleeping", duration:"451"```

# Searching for filter
## Searching with ID
Filters can be listed using ID, by using command:
* ```!chatfilter search <type> <id>```

Just like with update, a word last can be used to list last added filter.

## Searching using text lookup
Alternatively, when ID or type isn't known, a command can be used to find a filter that triggers provided phrase.
//TODO

# Removing filter
To remove filter you can either use GUI or utilise following command:
* ```!chatfilter remove <type> <filter id>```

Just like with filter update, a word last can be used instead of actual id to remove the last filter added.