Maple supports custom themes to personalize virtually every aspect of the interface. Color themes affect specific token types in the syntax highlighter as well as other UI elements like the footer, command line, and gutter.

## Colors

Colors are set according to C# [ConsoleColors](https://docs.microsoft.com/en-us/dotnet/api/system.consolecolor?view=net-5.0). This is intuitive if you're familiar with C#, but if not there are a few key things to note:
  - Purple is called `Magenta`
  - Colors are specified as `Yellow` or `DarkYellow`, rather than `Yellow` or `BrightYellow` as in some terminal emulators
    - You can think of basic colors like `Yellow` as being bright

## Color categories

**Syntax Colors**

Syntax colors have the same category as the syntax rules. For example, syntax rule `stringLiteral` is colored with category `stringLiteral`.

**Basic Colors**
- **`text`:** the default text color
- **`accent`:** the accent color, used to style the footer and a few other elements
- **`error`:** the color of error outputs across the UI
- **`gutter`:** the color of the gutter
- **`selection`:** the *background* color of selected text
  - The foreground color of selected text will always be `DarkGray`

**CLI Colors**
- **`cliInputDefault`:** the default color of cli input (used when cli highlighting is disabled)
- **`cliOutputInfo`:** the color of command output marked `Info`
- **`cliOutputError`:** the color of command output marked `Error`
- **`cliOutputSuccess`:** the color of command output marked `Success`
- **`cliPrompt`:** the color of the prompt on the left of the command input
- **`cliCommandValid`:** the highlight color of a valid command/alias
- **`cliCommandInvalid`:** the highlight color of an invalid command/alias
- **`cliSwitch`:** the highlight color of a switch in command input
- **`cliString`:** the highlight color of a string in command input

**Footer Colors**
- **`footerVanity`:** the color of the footer vanity string
- **`footerSeparator`:** the color of separators in the footer
- **`footerFilepath`:** the color of the filepath in the footer
- **`footerLnCol`:** the color of cursor coordinates in the footer
- **`footerSelection`:** the color of selection coordinates in the footer
- **`footerIndicator`:** the color of indicators in the footer (like `{readonly}`)