# General contribution rules

1. Make sure that there is a corresponding issue for your change first. If there is none, create one.
2. Create a fork in GitHub.
3. Create a branch off the master branch. Name it something that makes sense (for example issue1). This makes it easy for everyone to figure out what the branch is used for.
4. Commit your changes and push your changes to GitHub.
5. Create a pull request against the origin's master branch.

# C# Coding Style

The general rule we follow is "Visual Studio defaults".

1. We use Allman style braces, where each brace begins on a new line. A single line statement block can go without braces but the block must be properly indented on its own line and it must not be nested in other statement blocks that use.
2. We use four spaces of indentation (no tabs).
3. We use _camelCase private members and use readonly where possible. We DO NOT use prefixes for instance fields.
4. We always specify the visibility, even if it's the default (i.e. private string foo not string foo).
5. Namespace imports should be specified at the top of the file, outside of namespace declarations and should be sorted alphabetically, with `System. namespaces at the top and blank lines between different top level groups.
6. Avoid more than one empty line at any time. For example, do not have two blank lines between members of a type.
7. If a file happens to differ in style from these guidelines we will ask you to correct it.
8. We only use var when it's obvious what the variable type is (i.e. var stream = new FileStream(...) not var stream = OpenStandardInput()). But we generally prefer using strongly typed variables.
9. We use language keywords instead of BCL types (i.e. int, string, float instead of Int32, String, Single, etc) for type references. For method calls we use the BCL types (i.e. Int32.Parse instead of int32.Parse). 
10. We use PascalCasing to name all our constant local variables and fields. The only exception is for interop code where the constant value should exactly match the name and value of the code you are calling via interop.
11. We have provided a Visual Studio 2013 vssettings file (corefx.vssettings) at the root of the corefx repository, enabling C# auto-formatting conforming to the above guidelines. Note that rules 7 and 8 are not covered by the vssettings, since these are not rules currently supported by VS formatting.