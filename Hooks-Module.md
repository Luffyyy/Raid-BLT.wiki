
A Hooks-Module defines the RaidWW2 files to hook and run a specified lua script after.  
It is an array of Hook-Elements.  

### Declaration
```xml
<hooks />
```

### Basic attributes

- `directory` (string) - Directory/path relative to the mods directory which contains all the hooked files. [OPTIONAL]  

### Basic example

```xml
<hooks directory="Hooks/">
    ... hook element declarations go here ...
</hooks>
```

### Advanced attributes

- `post_init_clbk` (string) - Callback, which is called when `HooksModule:post_init()` is called. [OPTIONAL]  
_format: "table:function"_  

_`BLTModExtended:PostInitModules()` bubbles down to each module's `:post_init()`. See [mod.xml's advanced-attributes](Mod-Definition-File-(mod.xml)#advanced-attributes) for more information_  

### Advanced example

```xml
<hooks directory="Hooks/" post_init_clbk="MyMod:PostInit">
    ... hook element declarations go here ...
</hooks>
```

## Hook Element

### Declaration

```xml
<hook />
```

### Attributes

- `source_file` (string) - The RAIDWW2 script file to run the script in `file` after. [REQUIRED]  
_Wildcard: `*`_  
_Legacy alias: `hook_id`_  

- `file` (string) - The path to your Lua script to run. This is relative to your mod folder [REQUIRED]  
_Legacy alias: `script_path`_  

- `type` (string) - Set to "pre", if you want your `file` to run **before** the vanilla script [OPTIONAL]  
_Virtually defaults to a "post" behaviour if unset_

### Examples

```xml
<hook source_file="lib/setups/gamesetup" file="PreGameSetup.lua" type="pre" />
<hook source_file="lib/managers/menu/blackmarketgui" file="BlackMarketGUIStuff.lua" />
```

## PersistScripts

PersistScripts are deprecated.
You should be able to work around this, using hook wildcards or [mod.xml advanced-attributes](Mod-Definition-File-(mod.xml)#advanced-attributes) instead.

## Full Example

```xml
<hooks>
    <hook source_file="lib/setups/gamesetup" file="Lua/PreGameSetup.lua" type="pre" />
    <hook source_file="lib/managers/menu/blackmarketgui" file="Lua/BlackMarketGUIStuff.lua" />
</hooks>
```
