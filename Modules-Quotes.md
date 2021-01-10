The quotes module allows storing quotes. You can use it for pretty much whatever you want, either something funny stated in a chat, something smart that you have found online or in a book - whatever you want.

Content of custom cvars is stored in:
* ```Bot/Channels/<Channel>/Quotes.xml```

Note that when "ID" is mentioned, I mean a basic iterator from Quote list (as such removing a quote may lower it).

# Basic usage
* ```!quote``` - Returns a random quote.
* ```!quote last``` - Returns last added quote.
* ```!quote ID``` - Returns quote with specified ID (or error)
* ```!quote Regex_Pattern``` - Finds all the quotes fitting the Regex pattern and then returns a random quote from them.

# Adding quotes
To add quotes a user has to be vip or moderator. Adding quotes can be done via command:
* ```!quote add author:"Author's name" quote:"Quote goes here"```

Alternatively, if author of a quote is unknown, you can skip author parameter and just provide quote only:
* ```!quote add quote:"Quote goes here"```

Do keep in mind not to use additional quotation marks inside either author or quote block, as the block is going to get closed on first ``"`` character.