This page teaches you how to **properly** handle chatting events.
# Do not handle AsyncPlayerChatEvent
This plugin uses an AsyncPlayerChatEvent handler to detect chatting and get its basic components. Therefore, if you handle AsyncPlayerChatEvent directly, your modifications may not be taken by it if your handler runs after Minecord's. Meanwhile, Minecord will fire a UserMessageEvent, so handling it instead will guarantee your modifications to be taken. Also, you can make modifications of additional options of Minecord through UserMessageEvent but not AsyncPlayerChatEvent.

The AsyncPlayerChatEvent handler inside Minecord has its EventPriority set to HIGHEST so it will try to take most modifications from handlers which does not implement the API of Minecord properly.
# Make a UserMessageEvent handler
Making an event handler of it is same as handling other events:
```java
public class HandlerName implements Listener {
    @EventHandler
    public void onUserMessage(UserMessageEvent event) {
        //Put your handler code here.
    }
}
```
Also, don't forget to register the listener:
```java
Bukkit.getPluginManager().registerEvents(new HandlerName());
```
# Methods Explanation
_Due to fancy chat message has not been built, this section will receive a large update in the future. Besides, the UserMessageEvent will re-implement the API update of ChannelManager removal and multichat release, so more updates to this section will be coming soon._
- `getIdentifier()`: Gets the message identifier.
- `getMessage()`: Gets the message.
- `getChannel()`: Gets where the message is sent.
- `getRecipients()`: Gets the users receiving this message regardless their online state.
- `getTags()`: Currenty disabled until the fancy chat message update releases.
- `getFinalMessage()`: Currently disabled until the fancy chat message update releases.