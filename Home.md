# Welcome!

Welcome to the My-Warns plugin page wiki

Below is a all you need to know guide on how to use the plugin.

You can also join my discord server listed in README.md if you need any help.

# Commands

> `/warn [array: player(s)…] <string: reason> (string: -s)`

You can warn multiple people at the same time buy separating there names out using a `,` e.g. `John,Doe`, You can also warn offline players, however they have to have logged into the server at the time that the plugin has been enabled on said server for them to register, you can also register it as a silent warn by adding `-s` to the end, if you don't it will broadcast it to the server, you can execute this command as console or a player.

> `/removewarn <string: warnId>`

`warnId` is the id of the warn you are trying to remove, you can ask a player for this ID, it will be listed under there warns in the format `"playerId:warnId": warn info`, you can execute this command as console or a player.

> `/seewarns <string: player>` 

`<player>` is the player you want to see the warns of, this is the exact same information a player could see on there end by executing `/mywarns`, you can execute this command as console or a player.

> `/mywarns` 

Much alike `/seewarns` this will list your own warns for you to see, take note of the information you are given, it could help with getting it removed, you can execute this command as only a player.

> `/players`

This command simply lists the current online players of the server, it separates out the ops and regular players for ease of access, you can execute this command as console or a player.

# API 

ID format comes in "playerid:warnid" 

Add warn:

  Adds a warn to a spasific player
  ```php 
  $this->getServer()->getPlugin("MyWarns")->addWarn("WolfDen133", "Profanity");
  ```
  
Remove warn: 

  Removes the warn with that ID if valid
  ```php
  $this->getServer()->getPlugin("MyWarns")->removeWarn($id);
  ```

Has warn:

  Returns true, if the warn ID is valid, else returns false
  ```php
  $this->getServer()->getPlugin("MyWarns")->hasWarn($id);
  ```
  
Get ID:

  Gets the players ID
  ```php
  $this->getServer()->getPlugin("MyWarns")->getID("WolfDen133");
  ```
  
Get warns:

  Gets the warns of a player by name
  ```php
  $this->getServer()->getPlugin("MyWarns")->getWarns("WolfDen133");
  ```
  
Get player name by ID:

  Returns the player name from the ID if valid
  ```php
  $this->getServer()->getPlugin("MyWarns")->getPlayerNameFromID($id);
  ```