Check the configuration options that you can modify and their functions.

## General

#### `commands-checked`

Sets the commands to be checked for violations. Normally messaging commands should go here: /tell, /msg, etc.

#### `general.debug`

Activate debug mode

#### `general.limit-tab-complete`

The limit of players displayed by autocomplete. If the limit is exceeded, it will show the connected players instead of the offending players.

#### `general.delete-users-after`

Sets the interval at which each user's violation data will be deleted.

## Flood Module

#### `flood.enabled`

Sets the module as enabled or disabled.

#### `flood.limit`

Sets the limit of repeated identical characters for the message to be considered as flood.

#### `flood.warning-type`

Sets the warning format to be sent. Valid formats: `TITLE`, `MESSAGE` and `ACTIONBAR`.

In the case of title, if you want to send title and subtitle, you must place a separator of ";". If this separator is not set, only a subtitle will be sent.

#### `flood.commands.execute-command`

If the value is set to true, it will send the configured messages when the flood violation limit is reached.

#### `flood.commands.violations-required`

Sets how many flood violations are necessary for the commands to be executed.

#### `flood.commands.commands-to-execute`

Sets the commands to be executed

## Regular Infractions

#### `infractions.enabled`

Sets the module as enabled or disabled.

#### `infractions.warning-type`

Sets the warning format to be sent. Valid formats: `TITLE`, `MESSAGE` and `ACTIONBAR`.

In the case of title, if you want to send title and subtitle, you must place a separator of ";". If this separator is not set, only a subtitle will be sent.

#### `infractions.commands.execute-command`

If the value is set to true, it will send the configured messages when the regular infraction limit is reached.

#### `infractions.commands.violations-required`

Sets how many regular infractions are necessary for the commands to be executed.

#### `infractions.commands.commands-to-execute`

Sets the commands to be executed

## Spam Module

#### `spam.enabled`

Sets the module as enabled or disabled.

#### `spam.warning-type`

Sets the warning format to be sent. Valid formats: `TITLE`, `MESSAGE` and `ACTIONBAR`.

In the case of title, if you want to send title and subtitle, you must place a separator of ";". If this separator is not set, only a subtitle will be sent.

#### `spam.commands.execute-command`

If the value is set to true, it will send the configured messages when the spam limit is reached.

#### `spam.commands.violations-required`

Sets how many spam infractions are necessary for the commands to be executed.

#### `spam.commands.commands-to-execute`

Sets the commands to be executed

## Blocked Commands Module

#### `blocked-commands.warning-type`

Sets the warning format to be sent. Valid formats: `TITLE`, `MESSAGE` and `ACTIONBAR`.

In the case of title, if you want to send title and subtitle, you must place a separator of ";". If this separator is not set, only a subtitle will be sent.

#### `blocked-commands.commands.execute-command`

If the value is set to true, it will send the configured messages when the blocked commands executed limit is reached.

#### `blocked-commands.commands.violations-required`

Sets how many blocked commands executed are necessary for the commands to be executed.

#### `blocked-commands.commands.commands-to-execute`

Sets the commands to be executed

## Format Module

#### `format.enabled`

Sets the module as enabled or disabled.

#### `format.set-final-dot`

Activates the concatenation of a last dot in chat messages

#### `format.set-first-letter-uppercase`

Sets whether the first letter of each chat must be capitalized or not
