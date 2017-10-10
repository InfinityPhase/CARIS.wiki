# Invoked Response

Natural Language Processing isn't perfect. As such, it may sometimes become necessary to use CARIS manually. She won't like it, but you gotta do what you gotta do. Here are the commands which will override CARIS and force her to carry out tasks, you monster.

## Syntax

Commands are run command-line style. Each one should be preceded by the prefix "==> ". This setting is customizable in the Constants file.

## Commands

Commands make CARIS do stuff. Here are some examples.

### Remind

#### Name

==> reminder - Add and delete reminders

#### Synopsis

_==> reminder_ [add] <target> <time> <title> <message>

_==> reminder_ [del] <title>

_==> reminder_ [list]

#### Description

Reminders will trigger when their timer runs out.

Using `add` will create a new reminder. `<target>` is a String (surrounded in quotes) which specifies who the reminder is meant for, and will be pasted as @target in the Discord Chat. `<time>` is formatted as a countdown, and is done in the following format: `days:0;hours:6;minutes:04`. The `<title>` and `<message>` fields are also Strings, and should be surrounded by quotes as well. The `<title>` will be formatted in the Discord chat, and is used for referencing reminders. The `<message>` field should be used to elaborate on the title, and should be left as an empty String `""` if there is none.

Using `del` will remove an existing reminder. Use `<title>` as a String to reference an existing reminider.

Using `list` will list all current reminders, in order of how close they are to being triggered.

#### Examples

**Create a new reminder**

`==> reminder add "Everyone" days:0;hours:6;minutes:04 "Match #55" "Drive team should return to the pits and prepare!"`

    _"Created reminder for **Match #55** in 6 hours and four minutes."_

**List current reminders**

`==> reminder list`

    _"Reminder in 6 hours and 4 minutes for **Match #55**."_

**Remove an existing reminder**

`==> reminder del "Match #55"`

    _"Removed reminder for **Match #55**."_
