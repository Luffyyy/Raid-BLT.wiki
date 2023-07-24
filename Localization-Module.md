
A Localization-Module defines the languages, your mod provides json-files for.  
It is an array of Loc-Elements.

### Declaration
```xml
<localization />
```

### Basic attributes

- `directory` (string) - Directory/path relative to the mods directory which contains all the hooked files [REQUIRED]  

- `default` (string) - Defines the default file to use as fallback, when there are missing translations requested [OPTIONAL]  
_Defaults to the very first one defined, if not set_

### Basic example

```xml
<localization directory="Loc/" default="english.json">
    ... loc-element declarations go here ...
</localization>
```

## Loc-Element

### Declaration

```xml
<loc />
```
or
```xml
<localization />
```
_(works too, but still has to be nested inside another <localization /> module as described above!)_

### Attributes

- `language` (string) - The RAIDWW2 script file to run the script in `file` after. [REQUIRED]  

- `file` (string) - The path to your Lua script to run. This is relative to your mod folder [REQUIRED]  

### Example

```xml
<loc language="german" file="german.json" />
```

## Full Example

```xml
<localization directory="Loc/" default="english.json">
	<loc file="chinese_simplified.json" language="chinese_simplified"/>
	<loc file="english.json" language="english"/>
	<loc file="french.json" language="french"/>
	<loc file="german.json" language="german"/>
	<loc file="italian.json" language="italian"/>
	<loc file="russian.json" language="russian"/>
	<loc file="spanish.json" language="spanish"/>
</localization>
```
