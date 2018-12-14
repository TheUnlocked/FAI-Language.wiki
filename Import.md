# Syntax

## Import

`import <name>` where `<name>` is a string containing a relative or absolute path to the desired import. The file extension is implied if only one importable file with that name exists at the chosen path.

# Importers
```
NOTE:
Much of the following section is specific to the .NET Core implementation. 
```
## .fai Files
Any valid FAI file (of extension .fai) may be imported to bring all global members of that file into the global scope.*

\* No exiting implementation currently supports importing .fai files.

## .NET Core Assemblies

By importing a .NET Core assembly (of extension .dll), all methods in the assembly with the `FAIMethodAttribute` attribute which conform to the signature of the `ExternalFunction` delegate will be brought into the global scope.

## Custom Importers

A custom importer may be created by implementing `IImporter` and loading the importer through `FAI.Instance.LoadImporters`.

***

Note that this feature is still in early development and cannot be relied on to work consistently or according to specification.