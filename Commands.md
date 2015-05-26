Here we will explain in detail how the command system works in Enquiry.

### Searching
Searching with Enquiry is simple enough. In order to search you can use `/enquiry <engine> Golden Apple` and you would get results for a 'Golden Apple'. Replace `<engine>` with an alias specified in the configuration file for that engine (by default, Bing uses `bing` and `b` while Google uses `google` and `g`).

If you want to send the results to another player you can do `/enquiry <engine> NinjaGrinch Golden Apple`. This will send the results for 'Golden Apple' to the player 'NinjaGrinch'.

### Permissions
Permissions are tied to the engine's command. If the player does not have the permission then the player may not search using that engine.

|  Engine  | Permission                      |
|:--------:|:--------------------------------|
|   Bing   | `enquiry.command.search.bing`   |
|  Google  | `enquiry.command.search.google` |

