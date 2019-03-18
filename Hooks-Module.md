
A Hooks-Module defines the RaidWW2 files to hook and run a specified lua script after.  
It is an array of Hook-Elements and has no attributes at all.  

### Declaration
`<hooks />`

### Example

```
<hooks>
    ... hook element declarations go here ...
</hooks>
```

## Hook Element

### Declaration

`<hook />`

### Attributes

- `source_file` (string) - The RAIDWW2 script file to run the script in `file` after. Wildcard: `*`.  
_legacy alias: `hook_id`_  

- `file` (string) - The path to your Lua script to run. This is relative to your mod folder.  
_legacy alias: `script_path`_  

- `type` (string) - Set to "pre", if you want your `file` to run **before** the vanilla script

### Examples

```
<hook source_file="lib/setups/gamesetup" file="PreGameSetup.lua" type="pre" />
<hook source_file="lib/managers/menu/blackmarketgui" file="BlackMarketGUIStuff.lua" />
```

#### Note

PersistScripts are deprecated.
