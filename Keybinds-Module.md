
A Keybinds-Module defines the keybinds, your mod provides lua-scripts **or** functions for.  
It is an array of Keybind-Elements.

### Declaration
```xml
<keybinds />
```

### Example

```xml
<keybinds>
    ... keybind-element declarations go here ...
</keybinds>
```

## Keybind-Element

### Declaration

```xml
<keybind />
```

### Attributes

- `keybind_id` (string) - A unique id of your choice [REQUIRED]  

- `name` (string) - The name of your keybind, shown in the options menu [REQUIRED]  
_Can be localized, by setting `localized` to true_

- `script_path` (string) - Path to your lua file, that gets run on key press. relative to your mod directory [REQUIRED]  

### Example

```xml
<keybind keybind_id="my_mod_hotkey1_id"
        name="My Hotkey!"
        script_path="keybinds/RestartHotkey.lua" />
```

### Advanced attributes

- `run_in_paused_game` (boolean) default: false - Should be self-explanatory [OPTIONAL]  

- `localized` (boolean) default: false - Decides if `name` will be localized, as defined in Localization-Module [OPTIONAL]  

- `desc` (string) - The description of your keybind, shown in the options menu [REQUIRED]  
_Can be localized, by setting `localize_desc` to true_

- `localize_desc` (boolean) default: false - Decides if `desc` will be localized, as defined in Localization-Module [OPTIONAL] 

```xml
<keybind
        keybind_id="my_mod_hotkey1"
        name="my_mod_hotkey1_name"
        localized="true"
        run_in_paused_game="true"
        script_path="keybinds/HotKey1.lua" />
```

### Obsolete attributes

- ~~`callback` (string)~~ _Would optionally replace `script_path`, but can't be defined in an xml for now_  

- ~~`run_in_menu` (boolean) default: true~~ _Does effectively nothing, and will be force set to true_  

- ~~`run_in_game` (boolean) default: true~~ _Does effectively nothing, and will be force set to true_  

## Full Example  

```xml
<keybinds>
    <keybind keybind_id="my_mod_hotkey1"
            name="my_mod_hotkey1_name"
            localized="true"
            run_in_paused_game="true"
            script_path="keybinds/HotKey1.lua" />
</keybinds>
```
