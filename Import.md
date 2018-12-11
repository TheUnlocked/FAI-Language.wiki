# Syntax

## Using

`using <name>` where `<name>` is a string containing a relative or absolute path to the desired import. The file extension is implied if only one importable file with that name exists at the chosen path.

# Importers

## .NET Core Implementation

### .NET Core Assemblies

By "using" a .NET Core assembly (of extension .dll), all methods in the assembly with the `FAIMethodAttribute` attribute which conform to the signature of the `ExternalFunction` delegate will be brought into the global scope.

### Custom Importers

A custom importer may be created by implementing `IImporter` and loading the importer through `FAI.Instance.LoadImporters`.

***

Note that this feature is still in early development and cannot be relied on to work consistently or according to specification.