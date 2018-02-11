> This is an advanced chat channel management plugin. The aim of this project is to let players chat privately, increasing privacy, also for game plugin developers to easily generate team chats by using the API of this plugin.​
# How is the name Minecord taken?
Let's split the word "Minecord" into "Mine" and "cord". "Mine" means Minecraft, taken due to this plugin is an extension of Minecraft Server (wrapped by Bukkit and Spigot), while "cord" means Discord, taken because I am inspired by the awesome chatroom.
# Will this plugin synchronizes Discord server?
I don't intend to do this. I will make the decision in the future when there are a decent amount of requests for synchronization. Besides, Discord and this plugin both do not support some one another's features.
# How does the chat management system work?
This plugin does not use the official Bukkit chat system. It sends message to suitable players with `Player.sendMessage(String)` instead of modifying the recipients set because a tagging feature will present which allows player to click on the message to reply, view sender, etc. which Vanilla message does not support currently. Therefore, if there are similar plugins using this chat managing method and processes the message before this plugin (Any `org.bukkit.event.player.AsyncPlayerChatEvent` handlers with `EventPriority.HIGH` or lower) will override this plugin chat management system.

Besides classes like `Minecord`, `DatabaseManager`, `EventHandler`, `CommandHandler`, and all events, other things are just used to let `EventManager `determine the recipients of a message.
