Maple supports custom themes to personalize virtually every aspect of the interface. Color themes affect specific token types in the syntax highlighter as well as other UI elements like the footer, command line, and gutter.

## Colors

Any valid C# [ConsoleColor](https://docs.microsoft.com/en-us/dotnet/api/system.consolecolor?view=net-6.0) name is accepted. For example: `DarkYellow` and `Cyan` are accepted, `BrightRed` is not.

## Color categories

**Syntax Colors**

Syntax colors have the same category as the syntax rules. For example, syntax rule `StringLiteral` is colored with category `StringLiteral`. Additionally, there are a few categories used only in the command line:
- **`CliCommandValid`:** the highlight color of a valid command/alias
- **`CliCommandInvalid`:** the highlight color of an invalid command/alias
- **`CliSwitch`:** the highlight color of a switch in command input
- **`CliString`:** the highlight color of a string in command input

**Basic Colors**
- **`Text`:** the default text color
- **`Accent`:** the accent color, used to style the footer and a few other elements
- **`Error`:** the color of error outputs across the UI
- **`Gutter`:** the color of the gutter
- **`Selection`:** the *background* color of selected text
  - The foreground color of selected text will always be `DarkGray`
- **`CliInputDefault`:** the default color of cli input (used when cli highlighting is disabled)
- **`CliOutputInfo`:** the color of command output marked `Info`
- **`CliOutputError`:** the color of command output marked `Error`
- **`CliOutputSuccess`:** the color of command output marked `Success`
- **`CliPrompt`:** the color of the prompt on the left of the command input