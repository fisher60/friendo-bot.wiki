### Creating a New Command

To create commands we use [Cogs](https://discordpy.readthedocs.io/en/latest/ext/commands/cogs.html). If your command is small and fits into an existing cog, then it is preferred you put your command into the existing structure. Otherwise you should create a new cog. 

### Create a cog
To create a cog, create a new .py file in bot/cogs with a logical name that is short, yet descriptive of what the cog is for. If your new cog will require multiple local resources, then you should consider creating a sub-directory for the cog and/or cog's resources. You must include a Setup() command for your cog in order for it to be initialized [see other cogs for examples](https://github.com/fisher60/Friendo_Bot/blob/master/bot/cogs/greetings.py#L17). In order to fully initialize your cog you must add the line `bot.load_extension(<path_to_cog>)` to bot/__main__.py.