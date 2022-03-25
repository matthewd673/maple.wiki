Maple features an internal command line to perform tasks like saving, loading, and more advanced document editing/navigation.

## Using the command line

**The command line can be toggled with <kbd>esc</kbd>**, and appears in the footer. Hit `Enter` to execute a command.

The command line stores all commands in the history, which can be navigated with <kbd>Up</kbd> and <kbd>Down</kbd>.

Some commands may result in an output message. Output is displayed in the footer and is colored as either `Info`, `Error`, or `Success`. By default, pressing <kbd>esc</kbd> while there is output will clear the output and display the footer, rather than immediately toggling to the command input.

## Commands

Execute commands from within maple by toggling to command input with the <kbd>esc</kbd> key.

**`help all`:** display a list of maple commands

**`help [command]`:** get help for a specific command

**`close`:** close maple without saving

**`save [filename]`:** save the currently open file *(optional filename for "save-as")*

**`load [filename]`:** load a new file into the editor *(changes to existing file not saved)*

**`new [filename]`:** create a new file *(changes to existing file not saved)*

**`top`:** move the cursor to the first line of the document

**`bot`:** move the cursor to the last line of the document

**`goto [line number]`:** move the cursor to the given line

**`find [query] [switches]`:** search the document for a given word/phrase
  * The query can contain spaces without surrounding it in quotes
  * Run `find` to continue searching with the previous parameters
  * **`--first`/`-f`:** start at the first occurrence
  * **`--last`/`-l`:** start at the last occurrence
  * **`--up`/`-u`:** step upwards through the occurrences
  * **`--count`/`-ct`:** return the number of occurrences
  * **`--case`/`-c`:** case sensitive search
  * **`--here`/`-h`:** search for the text at the cursor position
    * `--here` selects text from the nearest token as determined by the current syntax rules

**`cls`:** clear previous command output

**`deindent`:** deindent the current line or selection

**`selectin`:** mark the beginning of a selection

**`selectout`:** mark the end of a selection

**`deselect`:** deselect the current selection

**`readonly`:** toggle editor readonly mode

**`redraw`:** force a full redraw of the editor, usually fixes any rendering errors

**`syntax`:** render the current file with the syntax rules defined for [extension] files

**`alias [command]`:** view all aliases for a given command

**`url`:** if the cursor is currently hovered on a url, open it in the browser

## Aliases

Maple supports custom aliases for commands to make them easier to remember and faster to type. Each alias corresponds to a single maple command, but a single command can have multiple aliases. Aliases are stored in `properties/aliases.xml`, which comes with a few preset aliases by default. The `alias` command is helpful to keep track of these.

## Shortcuts

Maple supports custom keyboard shortcuts which automatically enter commands. Shortcuts can also be configured to automatically execute their commands. Shortcuts are stored in `properties/shortcuts.xml` and includes some common shortcuts like <kbd>Ctrl</kbd> + <kbd>S</kbd> for `save`. Note that this shortcut executes immediately because in the XML file it is marked with `execute="True"`, while a shortcut like <kbd>Ctrl</kbd> + <kbd>F</kbd> simply fills the command input with `find `, allowing the user to enter their query more quickly.

**NOTE:** Shortcut keys are always assumed to be used with the <kbd>Ctrl</kbd> key. Modifiers <kbd>Shift</kbd> and <kbd>Alt</kbd> are unsupported currently. Windows Terminal includes keyboard shortcuts which use <kbd>Ctrl</kbd> + <kbd>Shift</kbd>. Some keys, like <kbd>C</kbd> should not be assigned to a shortcut, since they correspond with `SIGINT`, etc.