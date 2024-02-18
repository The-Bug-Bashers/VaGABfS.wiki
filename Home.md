Welcome to the VaGABfS wiki!

# Setup-Guide
To setup VaGABfS, follow the instructions below:
1. Create a linux server. The code is adapted to Ubuntu 22.04 LTS. If you want to use a different OS, you need to pay attention to wich operating systhems are supportet by signal-cli (currently: Debian 11, Ubuntu 22.04 and Arch Linux). Our code should work for all of them.
2. Run `curl https://github.com/The-Bug-Bashers/VaGABfS/blob/9321e44862063926bf8bd67dc342d1296af6c432/setup.sh | bash -` on the server. This starts installing and downloading things. To see which commands get executed during this process, see [here](https://github.com/The-Bug-Bashers/VaGABfS/blob/9321e44862063926bf8bd67dc342d1296af6c432/setup.sh).
3. Activate and configure signal-cli. To see how this works, go to the [Quickstart guide for signal-cli](https://github.com/AsamK/signal-cli/wiki/Quickstart).
4. Execute `bash VaGABfS.sh` to start VaGABfS.

Please note that VaGABfS.sh must always be running in order for VaGABfS to be active.

# Command structure
## Executing a command
To execute a command, you have to mention the bot followed by the command you want to execute.

## Rights to execute a command
There are three levels of permissions: users, moderators and admins.
* Every group member is a user per default, users can execute simple commands like `whoAreYou`, `vote` or `voteInfo`.
* Moderators can execute most commands (including for example `voting`)
* Admins can execute every command (including for example `stopBot`)

# Manual
## User commands
User commands are commands that everyone can execute.

### whoAreYou
Sends this message: https://github.com/The-Bug-Bashers/VaGABfS/issues/2#issuecomment-1944608547

**-m / --mention** 

`-m` or `--mention` is used to specify to which user VaGABfS should reply. The `-m` or `--mention` attribute can only be used by moderators or admins.

**-p / --private**

`-p` or `--private` is used to send the whoAreYou message via a private chat.

### whatRoleIs
Shows the role of the specified user

**-u / --user**

`-u` or `--user` is used to specify the user. If the command is executed without the attribute, the role of the author will be returnend.

### help
Displays a message to provide help with using VaGABfS.

### vote
Give your opinion to one of the currently running votings.

### voteInfo
Have a summary of all running votings and see the current state of the results.

## admin commands
Admin commands are commands that only admins can execute.

### addMember
Adds a user to a group. The target user should be specified using the `-u` or `--user` attribute followed by the telephone number starting with the country-code. (example: `addMember -u +491234567890`)

### removeMember
Removes a user from a group. The target user should be specified using the `-u` or `--user` attribute followed by the telephone number starting with the country-code. (example: `removeMember -u +491234567890`)

### makeAdmin
Grants a user from a group administrator rights. The target user should be specified using the `-u` or `--user` attribute followed by the telephone number starting with the country-code. (example: `makeAdmin -u +491234567890`)

### revokeAdmin
Revokes the administrator rights from a user of a group. The target user should be specified using the `-u` or `--user` attribute followed by the telephone number starting with the country-code. (example: `revokeAdmin -u +491234567890`) 

### changeGroupName
Changes the name of a group. (example: `changeGroupName <new group name>`)

### changeGroupDescription
Changes the description of a group. (example: `changeGroupDescription <new group description>`)

### logNewMessages
Logs the new messages from the last ~10 seconds to the selected signal chat.

### stopBot
Stops the bot (To reactivate it, you have to restart the file in the command line). Once you execute `stopBot` you will get prompted to enshure you realy want to stop VaGABvS, you have to respond within two minutes with `stopBot yes` to stop VaGABfS.

### logUpcomingActions
Logs the UpcomingActions arrays to the signal chat.

### deleteUpcomingAction
Deletes one upcoming action. The command should be executed like this: `deleteUpcomingAction <number of upcomingAction that should be deleted>`

### addUpcomingAction
Adds an upcoming action. The command should be executed like this: `addUpcomingAction "<argument 1> <argument 2> <argument 3> <argument 4> <argument 5> <argument 6> <argument 7> <argument 8>"`

## More commands will be added soon.