Welcome to the VaGABfS wiki!

# Setup-Guide
To setup VaGABfS, follow the instructions below:
1. Create a linux server. The code is adapted to Ubuntu 22.04 LTS. If you want to use a different OS, you need to pay attention to wich operating systhems are supportet by signal-cli (currently: Debian 11, Ubuntu 22.04 and Arch Linux). Our code should work for all of them.
2. Run `curl https://github.com/The-Bug-Bashers/VaGABfS/blob/dev/setup.sh | bash -` on the server. This starts installing and downloading things. To see which commands get executed during this process, go to [setup.sh](https://github.com/The-Bug-Bashers/VaGABfS/blob/9321e44862063926bf8bd67dc342d1296af6c432/setup.sh) on our repository.
3. Activate and configure signal-cli. To see how this works, go to the [Quickstart guide for signal-cli](https://github.com/AsamK/signal-cli/wiki/Quickstart).


# Command structure
## Executing a command
To execute a command in the private chat with VaGABfS you just need to send the command.
To execute a command in a group with VaGABfS you need to mention VaGABfS followed by the command.

## Rights to execute a command
There are three levels of permissions: users, moderators and admins.
* Every group member is a user per default, users can execute simple commands like `whoAreYou`, `vote` or `voteInfo`.
* Moderators can execute most commands (including for example `voting`)
* Admins can execute every command (including for example `stopBot`)

Note: if you are not in at least one group with VaGABfS, you are not allowed to execute any commands.


# Manual
> [!CAUTION]
> All commands marked as a **Warning**
> are not implemented jet due to the codebase getting rewritten



 ## User commands
User commands are commands that everyone can execute.

> [!WARNING]
> ### whoAreYou
Sends this message: https://github.com/The-Bug-Bashers/VaGABfS/issues/2#issuecomment-1944608547

**-m / --mention** 

`-m` or `--mention` is used to specify to which user VaGABfS should reply. The `-m` or `--mention` attribute can only be used by moderators or admins.

**-p / --private**

`-p` or `--private` is used to send the whoAreYou message via a private chat.

> [!WARNING]
> ### whatRoleIs
Shows the role of the specified user

**-u / --user**

`-u` or `--user` is used to specify the user. If the command is executed without the attribute, the role of the author will be returnend.

> [!WARNING]
> ### help
Displays a message to provide help with using VaGABfS.

## Moderator commands
Moderator commands are commands that normal users can not execute because there is a potential for exploitation

> [!WARNING]
> ### takeControl
Removes all signal group admins exept the bot itself, sets the send messages permition to everyone, the change group details permition to ownly admins, the add members permition to ownly admins, disables the join link and disables dissapearing messages.

## admin commands
Admin commands are commands that only admins can execute. admins have full control over the group and bot behavior.

> [!WARNING]
> ### addMember
Adds a user to a group. The target user should be specified using the `-u` or `--user` attribute followed by the telephone number starting with the country-code. (example: `addMember -u +491234567890`)

> [!WARNING]
> ### removeMember
Removes a user from a group. The target user should be specified using the `-u` or `--user` attribute followed by the telephone number starting with the country-code. (example: `removeMember -u +491234567890`)

> [!WARNING]
> ### makeAdmin
Grants a user from a group administrator rights. The target user should be specified using the `-u` or `--user` attribute followed by the telephone number starting with the country-code. (example: `makeAdmin -u +491234567890`)

> [!WARNING]
> ### revokeAdmin
Revokes the administrator rights from a user of a group. The target user should be specified using the `-u` or `--user` attribute followed by the telephone number starting with the country-code. (example: `revokeAdmin -u +491234567890`) 

> [!WARNING]
> ### changeGroupName
Changes the name of a group. (example: `changeGroupName <new group name>`)

> [!WARNING]
> ### changeGroupDescription
Changes the description of a group. (example: `changeGroupDescription <new group description>`)

> [!WARNING]
> ### logNewMessages
Logs the new messages from the last ~10 seconds to the selected signal chat.

> [!WARNING]
> ### stopBot
Stops VaGABfS (To reactivate it, you have to restart the file in the command line). Once you execute `stopBot` you will get prompted to enshure you realy want to stop VaGABvS, you have to respond within two minutes with `stopBot yes` to stop VaGABfS.

> [!WARNING]
> ### logUpcomingActions
Logs the UpcomingActions arrays to the signal chat.

> [!WARNING]
> ### deleteUpcomingAction
Deletes one upcoming action. The command should be executed like this: `deleteUpcomingAction <number of upcomingAction that should be deleted>`

> [!WARNING]
> ### addUpcomingAction
Adds an upcoming action. The command should be executed like this: `addUpcomingAction "<argument 1> <argument 2> <argument 3> <argument 4> <argument 5> <argument 6> <argument 7> <argument 8>"`

> [!WARNING]
> ### changeRole
Changes the role of an User.

**-u / --user**

`-u` or `--user` is used to specify the user.

**--member / --moderator / --admin**

`--member`, `--moderator` or `--admin` are used to specify the role to wich the user should get set.

> [!WARNING]
> ### execute
executes the command specifyed in the CLI of the server FaGABfS is running on. Exemple: `execute "whoami"`

## More commands will be added soon.


# Upcoming actions
upcoming actions are 8 arrays in wich the bot stores actions it should perform in the future.

## structure
`upcomingActions1` storres the associated command.

`upcomingActions2` storres the timestamp of the initiating message.

`upcomingActions3` storres the Author of the initiating message.

`upcomingActions4` storres the reply address for further actions. The reply adress is the telephonenumber of the initiating message author in a private chat or `-g` followed by the group code in a group.

`upcomingActions5` storres the time then the action should be performed in UNIX in ms.

`upcomingActions6` (optional) storres the first spetial parameter (if existing).

`upcomingActions7` (optional) storres the seacond spetial parameter (if existing).

`upcomingActions8` (optional) storres the third spetial parameter (if existing).

## Associated commands

> [!WARNING]
> ### stopBot
indicates that the user got prompted to verrify, that he realy wants to stop VaGABfS.

- **1:** "stopBot".
- **2:** initiating message timestamp.
- **3:** initiating message author.
- **4:** chat in wich the user got prompted to verrify, that he realy wants to stop VaGABfS.
- **5:** time of creation plus 2 minutes.

> [!WARNING]
> ### timeout
Indicates, that one of the auto-reply funktions is on cooldown and the bot shoulden't reply to the accociated trigger message.

- **1:** "timeout".
- **2:** initiating message timestamp.
- **3:** initiating message author.
- **4:** chat in wich the cooldown should apply.
- **5:** time of creation plus the time the cooldown should last for. The time changes depending on the reply that is on cooldown.
- **6:** name of the reply.

> [!WARNING]
> ### send
sends a message.

- **1:** "send".
- **2:** "automation" information not required.
- **3:** "automation" information not required.
- **4:** chat to wich the message should get send.
- **5:** time at wich the message should be send. If the providet time is in the oast, the message wil get send immediately.
- **6:** message that should get send in signal-cli syntax. (exemple `-mthisIsAnExemple` will output: thisIsAnExemple). No spaces are allowed.
- **7:** (optional) time interval in wich the message should be send again (endlesly) `-m1` for one minute, `-h1` for one hour,`-d1` for one day.


# Auto-reply
Auto-reply is a funktion that lets VaGABfS automaticly reply to certain trigger-messages or times.

## trigger messages
trigger messages trigger a reply if there currently is no timeout for the reply in the chat the trigger message got send and if existing every condition is met.

> [!WARNING]
> ### " nein ", " nö ", " ne "
- **timeout:** 30 seconds
- **reply:** "Doch‼"
- **contition:** 1/5 chance

> [!WARNING]
> ### "guten morgen"
- **timeout:** 30 minutes
- **reply:** "Guten Morgen‼👋"

> [!WARNING]
> ### "🦦"
- **timeout:** 12 hours
- **reply:** "Süßer Otter 🦦 😍"

> [!WARNING]
> ### "allo"
- **timeout:** 30 minutes
- **reply:** "hallo"

> [!WARNING]
> ### "gute nacht"
- **timeout:** 15 minutes
- **reply:** "Gute Nacht💤"
- **contition:** not send by "+4915255665313"

> [!WARNING]
> ### "gute nacht"
- **timeout:** 5 hours
- **reply:** "Sleep well in your Bettgestell🛏️"
- **contition:** send by "+4915255665313"


## trigger times

> [!WARNING]
> ### wednesday 00:00 AM
- **reply:** "[it is wednesday my dudes](https://d2j6dbq0eux0bg.cloudfront.net/images/77605319/3165655054.jpg)"