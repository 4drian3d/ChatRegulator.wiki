Check the configuration options that you can modify and their functions.

## Flood Module

#### flood.limit

Sets the limit of repeated identical characters for the message to be considered as flood.

#### flood.warning-type

Sets the warning format to be sent. Valid formats: `title`, `message` and `actionbar`.

In the case of title, if you want to send title and subtitle, you must place a separator of ";". If this separator is not set, only a subtitle will be sent.

#### flood.messages.warning

Sets the flood warning message to be sent to the player who has been detected.

#### flood.messages.alert

Set the alert message to send to staff who have `chatregulator.notifications` permission.

#### flood.messages.reset

Sets the message to send when resetting flood warning statistics to a player with the `/chatregulator reset <player> flood` command.

#### flood.commands.execute-command 

If the value is set to true, it will send the configured messages when the flood violation limit is reached.

#### flood.commands.violations-required

Sets how many flood violations are necessary for the commands to be executed.

#### flood.commands.commands-to-execute

Sets the commands to be executed

## Regular Infractions

#### infractions.warning-type

Sets the warning format to be sent. Valid formats: `title`, `message` and `actionbar`.

In the case of title, if you want to send title and subtitle, you must place a separator of ";". If this separator is not set, only a subtitle will be sent.

#### infractions.messages.warning

Sets the regular infraction warning message to be sent to the player who has been detected.

#### infractions.messages.alert

Set the alert message to send to staff who have `chatregulator.notifications` permission.

#### infractions.messages.reset

Sets the message to send when resetting regular infractions warning statistics to a player with the `/chatregulator reset <player> regular` command.

#### infractions.commands.execute-command 

If the value is set to true, it will send the configured messages when the regular infraction limit is reached.

#### infractions.commands.violations-required

Sets how many regular infractions are necessary for the commands to be executed.

#### infractions.commands.commands-to-execute

Sets the commands to be executed

## Spam Module

#### spam.warning-type

Sets the warning format to be sent. Valid formats: `title`, `message` and `actionbar`.

In the case of title, if you want to send title and subtitle, you must place a separator of ";". If this separator is not set, only a subtitle will be sent.

#### spam.messages.warning

Sets the spam warning message to be sent to the player who has been detected.

#### spam.messages.alert

Set the alert message to send to staff who have `chatregulator.notifications` permission.

#### spam.messages.reset

Sets the message to send when resetting spam warning statistics to a player with the `/chatregulator reset <player> spam` command.

#### spam.commands.execute-command 

If the value is set to true, it will send the configured messages when the spam limit is reached.

#### spam.commands.violations-required

Sets how many spam infractions are necessary for the commands to be executed.

#### spam.commands.commands-to-execute

Sets the commands to be executed

## General

#### commands-checked

Sets the commands to be checked for violations. Normally messaging commands should go here: /tell, /msg, etc.

#### general.debug

Activate debug mode

#### general.limit-tab-complete

The limit of players displayed by autocomplete. If the limit is exceeded, it will show the connected players instead of the offending players.

#### general.messages.player-not-found

Sets the message to display if the required player is not available.

#### general.messages.unknown-command

Sets the message to send if the subcommand does not exist.

#### general.messages.stats

Sets the message of the `/chatregulator stats` command. This command shows you the global statistics of infractions.

#### general.messages.no-argument

Sets the command to send when using `/chatregulator reset` or `/chatregulator player` but without entering the player's argument

#### general.messages.all-reset

Sets the message to send when restarting all infractions of a player

#### general.messages.player

Sets the message to send when using `/chatregulator player <player>` which shows you a player's information.