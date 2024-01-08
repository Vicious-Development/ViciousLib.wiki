# CommandHandler
The CommandHandler class is an abstract class that has most of the required functionality for a basic command system. It requires minor additions for a full implementation. I will demonstrate this system with a project I already made, MDLR

## Creation
First, a CommandHandler class must be made and all abstract methods implemented. In addition the type of the USERTYPE and CHANNELTYPE generics must be declared. The USERTYPE represents the object that can send commands and the CHANNELTYPE represents the location where commands can be sent. In this case, the USERTYPE is CommandUser and the CHANNELTYPE is Channel and the command specifier is '!'. These types need not be different, you could have the User and Channel be the same type.
```java
public class MdlrCommandHandler extends CommandHandler<CommandUser, Channel> {
    @Override
    public void messageUser(CommandUser u, String s) {
        u.sendMessage(s);
    }

    @Override
    public boolean isAuthorized(Command<CommandUser, Channel> command, CommandUser u) {
        return u.hasPermission(command.permission);
    }

    @Override
    public boolean isUserACommandSender(CommandUser u) {
        return true;
    }

    @Override
    public boolean canBeCommand(String s) {
        return s.startsWith("!");
    }
}
```

## Setup
Once you have a command handler, you can add commands to it using the builder pattern.`
```java
CommandHandler<CommandUser,Channel> commandHandler = new MdlrCommandHandler();
commandHandler.register(Command.<CommandUser, Channel>builder()
                .permission("mdlr.reload")
                .description("Reloads all mdlr functions.")
                .identifiers("!reload")
                .isPublicAccessible(true)
                .isPrivateMessageAccessible(true)
                .executor((ctx, user) -> {
                    reload();
                    commandHandler.messageUser(user,"Reloaded MDLR Features.");
                    return true;
                })
                .build());
```
This simple reload command will now be callable by anyone running !reload. All commands must be set to either publicAccessible or privateAccessible to work. This was done for the purpose of discord bots handling commands in both dms and in guilds. It is likely that these methods will remain, but that another more generic system will be added in the future. 

## Calling the command handler
When you want the command handler to process a String, you must call CommandHandler$processCommand, providing the User and Channel objects as well as the command String. Here is an example for a Console command handler.
```java
public class Console implements CommandUser, Channel {
    public Console(){
        Scanner scanner = new Scanner(System.in);
        while(true){
            if(scanner.hasNextLine()){
                try {
                    String line = scanner.nextLine();
                    Mdlr.commandHandler.processCommand(line,this,this);
                } catch (Exception e) {
                    if(e instanceof CommandException ex){
                        Mdlr.logger.warn(ex.getMessage());
                    }
                    else{
                        Mdlr.logger.error("Exception encountered while processing command", e);
                    }
                }
            }
        }
    }
    @Override
    public boolean hasPermission(String permission) {
        return true;
    }

    @Override
    public void sendMessage(String message) {
        Mdlr.logger.info(message);
    }
}

```