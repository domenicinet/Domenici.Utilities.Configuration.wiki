# Domenici.Utilities.Configuration

## TODO List
* HIGH PRIORITY: Add a Visual Studio custom tool to generate C# classes from the settings file directly in the .NET project, so that referencing dependencies will no longer be required.
* MID PRIORITY: Add encryption with machine key so that production settings may not be viewed/tampered with. This also requires a tool to encrypt/decrypt the settings file on a given machine.
* MID PRIORITY: Create a .NET CORE version of the library.

## DONE List
* Version 1.4.0: Add `source="external"` to the `section` tag, so that every section `item` is automatically ignored at compilation time. This will save a lot of time since as of now we need to add `source="external"` to every `item` we wish to ignore.