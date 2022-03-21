Syntax rules are at the core of maple's syntax highlighter, although they are used by a few other features as well. Rules are defined "naively" using Regular Expressions. While this limits the amount of detail possible in some syntax rules, it makes it trivial to add support for new languages.

## Writing syntax rules

The list of syntax categories is consistently expanding with each release of maple, though this will slow over time as it becomes more "complete". As of right now, it is not possible to define any custom categories, though syntax files can certainly omit unimportant categories.

It is also important to note that there are no restrictions on the RegEx inside syntax categories. This means that syntax files have complete freedom regarding what counts as a `booleanLiteral` or `function`. It also means that the quality and performance of the lexer can vary from language to language, since there is no guarantee that syntax files are accurate in all edge cases nor that they use the most efficient RegEx possible. That said, **any syntax file included in the repo has been tested in real-world use and are considered accurate and performant**.

**NOTE:** The order in which syntax rules are defined determines their order of priority when parsed. For example, in `cs.xml` `booleanLiteral` is defined after `alphabetical` so that "true" and "false" are matched as booleans, not standard alphabetical tokens. `stringLiteral` is automatically prioritized above other rules.

Syntax rules are defined in `[extension].xml` files and are loaded automatically according to the file extension. For example, `*.cs` files will always load `cs.xml`. A simple example of a syntax rule is as follows:

`<syntax type="hexLiteral" insensitive="true">0x[0-9a-f]+</syntax>`

The category of syntax is set by the `type` property, and each syntax rule must have a valid property. In this case, the RegEx has been marked case insensitive with `insensitive`, though this is not true for all rules. The RegEx is then contained within the XML element.

**NOTE:** Certain characters, like `<` and `>` are not allowed within XML elements and must be replaced by ampersand codes. So, performing a look-behind in RegEx would look like this: `?&lt;=a` rather than `?<=a`. The most common codes for writing RegEx are `&lt;`, `&gt;`, and `&amp;`.

## Keywords

Keywords are also supported within syntax files. Keywords are defined as simple strings and the Lexer will turn `Alphabetical` tokens into `Keyword` tokens if the text matches. A block of keywords will appear as follows:
```
<keywords>
    <keyword>public</keyword>
    <keyword>static</keyword>
    ...
</keywords>
```

**NOTE:** `Keyword` is a token category just like any other, and can be defined with RegEx as well.

## Syntax categories

- numberLiteral
- stringLiteral
- characterLiteral
- hexLiteral
- booleanLiteral
- alphabetical
- break
- grouping
- comment
- operator
- url
- function
- keyword
- specialChar