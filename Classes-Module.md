
A Classes-Module registers custom classes at the Raid-BLT.  
It is an array of Class-Elements.  

### Declaration
```xml
<classes />
```

### Basic attributes

- `directory` (string) - Directory/path relative to the mods directory which contains all the lua class files [REQUIRED]  

### Basic example

```xml
<classes directory="Classes/">
    ... class-element declarations go here ...
</classes>
```

## Class-Element

### Declaration

```xml
<class />
```

### Attributes

- `file` (string) - The path to your Lua class file to run. This is relative to your mod folder [REQUIRED]  

### Example

```xml
<class file="MyCustomType.lua" />
```

## Full Example

```xml
<classes directory="Classes/">
    <class file="MyCustomType.lua" />
    <class file="MyCustomType2.lua" />
</localization>
```
