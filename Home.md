Welcome to the VaGABfS wiki!

# Commandstructure
## Executing a command
To execute a command, you have to mention the bot followed by the command you want to execute.

## Rights to execute a command
There are three levels of permissions: Users, Moderatores and Admins.
* Every group member is a User per deafault, Users can execute simple comands like `whoAreYou`, `vote` or `voteInfo`.
* Moderatores can execute moast commands (for example `voting`)
* Admins can execute every comand (inclouding `stopBot`)

# manual
## user commands

### whoAreYou
Sends this message: https://github.com/The-Bug-Bashers/VaGABfS/issues/2#issuecomment-1944608547

**-m / --mention** 

`-m` or `--mention` is used to specify to wich user VaGABfS should reply.

**-p / --private**

`-p` or `--private` is used to send the whoAreYou message via a private chat.

### whatRoleIs
Shows the role of the specifyed user

**-u / --user**

`-u` or `--user` is used to specify the user, it the command is executet without the attribute the role of the autho wil be returend.

### vote
Give your opinion to one of the currently running votings

### voteInfo
Have a summary of all running votings and see the current state of the results

## admin commands
### logNewMessages
Logs the new messages from the last ~10 seconds to the selected signal chat.

### stopBot
Stops the bot (To reactivate it, you have to restart the file in the command line).

## More commands will be added soon.