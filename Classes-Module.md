
A Classes-Module registers custom classes at the Raid-BLT.  
It is an array of Class-Elements.  

Each of these class files will be run one single time, at initialization time of your mod. while parsing the xml, to be exact. Therefore you should put them BEFORE your hook-declarations.
This gives you basically the same functionality as putting dofile() lines at the beginning of your hook-files, but in a better way to maintain and keep an eye on.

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
