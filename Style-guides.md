
TypeScript follows the [Angular Style Guide](https://angular.io/guide/styleguide). This is opinionated not only about things like file name conventions but also file and folder structure.

We use [Prettier](https://prettier.io/) with a pre-commit hook.

Microsoft .NET library [design guidelines](https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/).

In Scripture Forge TypeScript files, consider following this order in a class:
1. public static fields
1. @Input, @Output, and @ViewChild fields
1. public fields, private fields
1. constructor
1. getters and setters
1. public methods
1. private methods

