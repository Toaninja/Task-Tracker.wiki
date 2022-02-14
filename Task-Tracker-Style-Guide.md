# C# and XAML Style Guide
(Borrowed in part from the Google C# Style guide found [here](https://github.com/google/styleguide/blob/gh-pages/csharp-style.md))
***

## Formatting Guidelines

Rules Summary:

### Code: 
* Names of classes, methods, enumerations, public fields, public properties, namespaces: `PascalCase`
* Names of local variables, parameters: `camelCase`.
* Names of private, protected, internal and protected internal fields and properties: `_camelCase`.
* Naming convention is unaffected by modifiers such as const, static, readonly, etc.
* For casing, a "word" is anything written without internal spaces, including acronyms. For example, `MyRpc` instead of `MyRPC`.
* Names of interfaces start with I, e.g. `IInterface`.

### Files:
* Names should be descriptive of what the file is
* Names of pages should be what it is + Page: `CalendarPage`
* Names of services should start with Service: `ServiceGroupBuilder`
* Preferably files should be named after the main class in the file
* In general, files should be kept to one core class per

## Organization

* Files go into the corresponding folder, eg Pages into the Views folder and Services in the Services folder
* Namespace `using` declarations go at the type before any namespaces. `using` import order should be alphabetical, except for `system` imports which should go first

## Whitespace

* Maximum of one statement per line
* Maximum of one assignment per line
* No more than 200 characters per line
* Include a line break before the opening brace
* Include a line break after the closing brace before the else
* No space after an opening parenthesis or before a closing parenthesis.



