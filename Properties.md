One of maple's design goals is to be as customizable as possible so that nearly every default editor behavior can be edited. These user preferences are stored in `properties/properties.xml`.

## Switches

These are properties which are simply toggled on or off.

- **`quickCli`:** pressing <kbd>esc</kbd> always toggles to the command prompt, even if there is output
- **`debugTokens`:** render the document with extra highlighting and information to debug syntax rules
- **`noHighlight`:** completely skip the tokenizer and syntax highlighter
  - Some commands, like `find --here` rely on token data, and may have unexpected behavior in this mode
- **`cliNoHighlight`:** skip the command line tokenizer and syntax highlighter
- **`relativePath`:** set maple's directory to the current directory rather than the location of the executable
  - This will impact the way that internal documents, like theme and syntax files, are loaded.
  - `log.txt` will always be generated in the executable folder
- **`navigatePastTabs`:** when moving right, skip past groups of spaces that are the size of a tab
- **`deleteEntireTabs`:** when deleting text, remove groups of spaces that are the size of a tab all at once
- **`readOnly`:** launch maple in read-only mode by default
- **`enableLogging`:** log errors and other internal status in `log.txt`
  - Because logging begins even before properties are loaded, a sparse log file will still be generated
- **`summarizeLog`:** present a summary of important log events when maple closes
- **`saveOnClose`:** always save the current file when `close` is called.
- **`preserveIndentOnEnter`:** when pressing <kbd>Enter</kbd>, indent the new line to match the old line.
- **`shiftSelect`:** toggle ["Shift Select"](https://github.com/matthewd673/maple/wiki/Ergonomics#shift-select) functionality.
- **`shiftDeindent`:** toggle ["Shift De-indent"](https://github.com/matthewd673/maple/wiki/Ergonomics#shift-de-indent) functionality.
- **`clearOutputOnToggle`:** clear the output line when the user toggles to command input
- **`colorOutputBackground`:** render the output color as the background (if false, it will be the foreground color)

## Arguments

These are properties which can be assigned a custom value.

- **`themeDirectory`:** the directory that maple will load theme files from
  - `{mapledir}` will be replaced with maple's executing directory (affected by `relativePath`)
- **`themeFile`:** the name of the theme file to load
- **`syntaxDirectory`:** the directory that maple will load syntax files from
  - Syntax files are always loaded according to file extension (for example: `*.cs` files will always attempt to load `cs.xml`)
  - The syntax rules can be manually override with the `syntax` command after the document has been loaded
- **`tabSpacesCount`:** the number of spaces representing a tab
- **`scrollYIncrement`:** the number of lines to scroll vertically when reaching the top or bottom of the screen
  - `half`: scroll half of the screen height
  - `full`: scroll the entire screen height
- **`scrollXIncrement`:** the number of lines to scroll horizontally when reaching the left or right of the screen

## Launch options

Most of the switches in the properties file can be **enabled** with launch options. The current implementation of launch options is not robust and will likely change in the future.

**Supported launch options**
- `--quick-cli`
- `--debug-tokens`
- `--no-highlight`
- `--cli-no-highlight`
- `--relative-path`
- `--readonly` / `-ro`
- `--enable-logging` / `-log`
- `--summarize-log`