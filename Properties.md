One of maple's design goals is to be as customizable as possible so that nearly every default editor behavior can be edited. These user preferences are stored in `properties/properties.xml`.

## Switches

These are properties which are simply toggled on or off.

| Property | Description |
|---|---|
|`quickCli` | Pressing <kbd>esc</kbd> always toggles to the command prompt, even if there is output.
|`debugTokens` | Render the document with extra highlighting and information to debug syntax rules.
|`noHighlight` | Disable all syntax highlighting in both the document and the command line.
|`noTokenize` | Completely skip the document tokenizer. Syntax rules will be loaded but ignored, and document syntax highlighting will be disabled. Some commands, like `find --here` and `url` rely on token data, and may have unexpected behavior.
|`cliNoHighlight` | Skip the command line tokenizer and syntax highlighter.
|`relativePath` | Load internal files (like properties and themes) from the current directory rather than the location of the executable. NOTE: `log.txt` will always be generated in the executable folder.
|`navigatePastTabs` | When moving right, skip past groups of spaces that are the size of a tab.
|`deleteEntireTabs` | When deleting text, remove groups of spaces that are the size of a tab all at once.
|`readOnly` | Launch maple in read-only mode by default.
|`enableLogging` | Log errors and other internal status in `log.txt`. Because logging begins before properties are loaded, a log file will be generated and deleted even if `enableLogging` is `False`.
|`summarizeLog` | Present a summary of important log events when maple closes.
|`saveOnClose` | Always save changes to the current file when `close` is called.
|`preserveIndentOnEnter` | When pressing <kbd>Enter</kbd>, indent the new line to match the old line.
|`shiftSelect` | Toggle ["Shift Select"](https://github.com/matthewd673/maple/wiki/Ergonomics#shift-select) functionality.
|`shiftDeindent` | Toggle ["Shift De-indent"](https://github.com/matthewd673/maple/wiki/Ergonomics#shift-de-indent) functionality.
|`arrowsDeselect` | Pressing an arrow key while text is selected will deselect the text and move the cursor.
|`clearOutputOnToggle` | Clear the command output line when the user toggles to command input.
|`colorOutputBackground` | Render the command output line with a background color (if `False`, it will be rendered with a foreground color).
|`suppressCancelEvent` | If `true`, the editor will ignore cancel (<kbd>Ctrl</kbd>+<kbd>C</kbd>) events.
|`highlightTrailingWhitespace` | If `true`, the editor will highlight trailing whitespace with a custom background color.
|`autocomplete` | When autocomplete is enabled, typing a character defined in `autocompletePairings` will also insert its designated pairing.
|`autoResize` | When auto-resize is enabled, resizing the console window will cause maple to automatically redraw.

## Arguments

These are properties which can be assigned a custom value.

| Property | Description |
|---|---|
|`themeDirectory` | The directory that maple will load theme files from. `{mapledir}` will be replaced with maple's directory (and will be affected by `relativePath`).
|`themeFile` | The name of the theme file to load.
|`syntaxDirectory` | The directory that maple will load syntax files from. Syntax files are always loaded according to file extension; however, the syntax rules can be loaded manually with the `syntax` command from within the editor.
|`tabSpacesCount` | The number of spaces representing a tab.
|`scrollYIncrement` | The number of lines to scroll vertically when reaching the top or bottom of the screen. Use `half` for half of the screen height and `full` for the entire screen height.
|`scrollXIncrement` | The number of columns to scroll horizontally when reaching the left or right of the screen. `half` and `full` are also valid.
|`defaultEncoding` | The encoding to use when saving files, either `utf8` or `ascii`.

## Editor Customizations

Editor customizations are pieces of text or other visual elements within the editor. These properties do not change behavior, only appearance.

| Property | Description |
|---|---|
|`vanityFooter` | A custom string that can be displayed in the footer.
|`footerFormat` | A string describing the layout of the footer. More information is available below.
|`footerSeparator` | The string to render as a separator (`{-}`) element in the footer.
|`gutterLeftPad` | A single character which will be used to left-pad the numbers in the gutter.
|`gutterBarrier` | A single character to be rendered between the gutter and the document contents.
|`overflowIndicator` | A single character which will be rendered to the right of lines that overflow horizontally.
|`autocompletePairings` | Define opening and closing characters for autocomplete pairings (for example: `()` autocompletes `(` with `)`). Must contain an even number of characters.

### Footer Format

The `footerFormat` string is used to describe the layout of the footer. The footer layout can consist of plain text or footer tokens which will automatically be populated with relevant information. Some footer tokens will be empty in certain situations, so the separator token (`{-}`) will render only when it is surrounded by text on both sides. The appearance of the separator token can be customized with the `footerSeparator` property.

**Footer Tokens**
| Token | Description |
|---|---|
|`{vanity}` | The string described by `vanityFooter`.
|`{filepath}` | The full path of the file currently open in the editor.
|`{lncol}` | The line and column coordinates of the cursor.
|`{selection}` | The boundaries of the current selection.
|`{readonly}` | An indicator that is visible when the editor is in read-only mode.
|`{-}` | The separator, renders only when it is surrounded by text on both sides.

## Launch options

Most of the switches in the properties file can be **enabled** with launch options. The current implementation of launch options is not robust and will likely change in the future.

**Supported launch options**
- `--quick-cli`
- `--debug-tokens`
- `--no-highlight`
- `--no-tokenize`
- `--cli-no-highlight`
- `--relative-path`
- `--readonly` / `-ro`
- `--enable-logging` / `-log`
- `--summarize-log`