Leaderboards is a module related to a website Speedrun.com. It is responsible for looking up speedrun times and returning results in the chat. Below are examples of how to use it.

# World Record
## Legacy methods
* ```!wr``` - Returns current best time for currently streamed game.
* ```!wr %game%``` - Returns current best time for specified game. In place of **%game%** you can provide either game name or short name (url). e.g. '''!wr Deus Ex'''

## Syntax lookup
In addition to legacy methods inherited from SuiBot Console, SuiBot V2 also offers a leaderboards syntax for a search. Parameters for it are:
* ```game```
* ```category```
* ```level```

Each parameter should be followed by a colon character ``:`` and its argument. Arguments can be provided inside of quotation marks ``"`` if there are whitespaces present or without them for a single word. Here are examples of some syntax lookups using ``!wr`` command. The same syntax can be used with ``!pb`` commands.
* ```!wr game:dxhr``` - Find a best time for default category for DXHR.
* ```!wr game:"Deus Ex: Human Revolution"``` Find a best time for default category for Deus Ex Human Revolution.
* ```!wr game:"Deus Ex: Human Revolution", category:"All Missions"``` - Find best time for "All Missions" category in Deus Ex Human Revolution.
* ```!wr game:"Hitman: Contracts", level:"The Bjarkhov Bomb"``` - Find the best time on level "The Bjarkhov Bomb" of default category in "Hitman: Contracts"
* ```!wr game:"Hitman: Contracts", level:"The Bjarkhov Bomb", category:"Silent Assassin"``` - Find the best time on level "The Bjarkhov Bomb" for category "Silent Assassin" in Hitman: Contracts.
* ```!wr level:"The Bjarkhov Bomb", category:"Silent Assassin"``` - Find the best time on level "The Bjarkhov Bomb" for category "Silent Assassin" for the currently streamed game.
* ```!wr game:"this", level:"The Bjarkhov Bomb", category:"Silent Assassin"``` - same as above. ``this`` as a game name always uses currently streamed game title.

# Personal best
In addition to looking up for best time, SuiBot V2 can also look up the best time of a runner. The rules are identical as with ```!wr``` command, with the exception that the personal best is being searched for. Do note that the runner's name has to be set up for leadearboards. See [Set Properties](Modules-Leaderboards#set-properties)

# Set Properties
Moderators can also set properties for leaderboards module. Setting properties starts with ```!leaderboards``` command and should be followed up by one of the following properties after whitespace. Below are examples of possible functions.
* username
   * ```!leaderboards username %USERNAME%``` - Sets username for ```!pb``` searches.
   * ```!leaderboards username``` - Resets the leaderboard to empty string (no user).
* game
   * ```!leaderboards game %game name%``` - Overrides the default game name look up (for short ```!wr``` and ```!wr this```)
   * ```!leaderboards game``` - Disables overriding the game.
* level
   * ```!leaderboards level %level name%``` - Enables override for which level to look for.
   * ```!leaderboards level``` - Disables level override.
* category
   * ```!leaderboards category %category name%``` - Enables default category override.
   * ```!leaderboards category``` - Disables level override.