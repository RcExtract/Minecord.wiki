This page shows what you will need to know about the chat management system before going on.
# Server
A server is a group for necessary components for the chat system to work to store inside, typically a place for storing channels, and a place for users to choose a channel and start to chat. It stores channels, ranks and preferences towards user. Components can only apply to other components in the same server.
# Channel
A channel is a group for front components for the chat system to work to store inside, typically a place for chatting.
# User
A user is a wrapper class for org.bukkit.entity.Player, which stores additional information for the additional features provided by Minecord. It stores an extra name and a nickname for Minecord to use. After the multichat update, User now stores something called "ServerIdentity" (will be removed soon) which stores the relation settings between user and server.
# ServerIdentity (Will be removed soon)
A ServerIdentity stores the relation settings between user and server, including the rank, channel preferences, and whether the player has joined the server.
# Listener
A listener (Will be renamed to "ChannelPreference") stores the relation settings specifically between user and channel, including whether the user mutes notification of messages from the channel, and the latest message the user has read.