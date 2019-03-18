A mod definition file is the main interface to register a new mod at the Raid-BLT.  
It's an xml-file in your root directory of your mod.  
To begin with you Raid-BLT mod, simply create a text file, called `mod.xml` in your mods root directory as explained below.  

## Base Mod Table

The base definition for your mod.  
Contains the basic information of your mod as attributes, and is a list of Modules. 

### Declaration

`<table />`

### Basic attributes

- `name` (string) - The name of your mod

- `description` (string) - A description of your mod

- `author` (string) - You, your collaborators, anybody who worked on the mod.  
_do not use `\n` etc. here!_

- `contact` (string) - Some form of contact details for your users to contact you from

- `version` (string) - A version number that will be displayed in the mods list  
_will be overwritten by the AutoUpdates module, if used._

### Basic example

```
<table
        name="MyBasicMod"
        description="This is my basic mod for Raid WW2!"
        author="MyName"
        contact="my@mail.com"
        version="1.0">
    ... module declarations go here ...
</table>
```

### Advanced attributes

- `color` (color) - The color of this mod's tile in the mods list.  
_example with white: `Color('ffffff')`_

- `priority` (number) default: 0 - An integer up to 1000, that determines the order in which mods load. This should only be used for mods which act as dependencies for other mods.  
_A higher number means earlier loading. The Raid-BLT itself has a priority of 1001, which is why you can't get any higher. You can load later than mods with a priority of 0, by using negative numbers, though. The only limit here is lua's number limit. If two mods have the same priority, the alphabetic order of the mod names decides, or eventually randomness_

- `min_blt_version`  (number) default: 0 - If set, set mod will keep disabled until the installed Raid-BLT is updated

- `global_key` (string) - Raid-BLT will use this name to register your BLTModExtended instance under this global variable, if not existing.  
_If existing, see below!_

- `merge_global` (boolean) default: false - If set to true, the Raid-BLT will assume the above defined already existing variable is a table, and will then merge this mod instance **with all its functions** into it.  
_Depends on `global_key`_

- `save_path`  (string) - This path will only be used by the Options-Module, if set.  
_Does not affect `SavePath`!_

- ~~`image` (string) - A path to a .png, .tga, or .dds file to be used as the image for this mod, relative to your mod folder~~  
_not working for now_

- ~~`dependencies`~~  
_are these actually working in mod.xml? If yes, how to define a xml attribute so it gets parsed as table?_

### Advanced example:

```
<table
        name="MyAdvancedMod"
        description="This is my advanced mod for Raid WW2!"
        author="MyName"
        contact="my@mail.com"
        version="1.0"
        color="Color('ffffff')"
        priority="100"
        min_blt_version="1.35"
        global_key="MyAdvancedMod"
        merge_global="true">
    ... module declarations go here ...
</table>
```

### Other attributes

These attributes are used by the Baid-BLT itself, and should not be used by mod developers in most cases.

- `cannot_be_disabled` (boolean) default: false - If set to true, the mod cannot be disabled.
- `auto_post_init`  (boolean) default: true - If set to true, the Raid-BLT will automatically call BLTModExtended:PostInitModules() with no params, while loading the mod.
- `early_init`  (boolean) default: false - If set to true, the all modules will be loaded while actually loading the mod.  
_Virtually forces `cannot_be_disabled` to true by design, in some situations. Depends a manual call of BLTModExtended:PostInitModules(ignored_modules) or auto_post_init being kept true. ignored_modules must be a table of strings or just nil_

# Modules
- [Classes](Classes-Module)
- [Hooks](Hooks-Module)
- [Keybinds](Keybinds-Module)
- [Localization](Localization-Module)
- [Menu](Menu-Module)
- [Options](Options-Module)
- [AutoUpdates](AutoUpdates-Module)
