
An AutoUpdates-Module defines the data, the Raid-CLT should fetch automatic updates for this mod from.  
Be aware that having multiple AutoUpdate-Modules defined is obsolete!
If you want to provide auto updates for your assets, just put another mod.xml with an AutoUpdates-Module and the 3 basic attributes into the `assets/mod_overrides/MyMod/` folder as well. Yes it's that simple! :)

### Declaration
```xml
<auto_updates />
```

### Basic attributes

- `provider` (string) - Needs to be `modworkshop` [REQUIRED/OPTIONAL]  
_Only [OPTIONAL] when being replaced by [`custom_provider`](AutoUpdates-Module#custom_provider-element-untested) element. (untested)_

- `id` (string) - The unique paydaymods manager or modworkshop submission id of this mod [REQUIRED]  

- `version` (string) - The version, that is used to match the online version with. [REQUIRED/OPTIONAL]  
_Only [OPTIONAL] when `provider` is `paydaymods`, in this case hashing will be used instead_

### Basic examples

```xml
<auto_updates
        provider="modworkshop"
        id="12345"
        version="1.0"/>
```

### Other attributes

- `important` (boolean) default: false - Forces a notification popup while checking for updates at startup before enabling other mods, when there is an update available [OPTIONAL]  
_This is meant for the Raid-BLT's lua base, and should not be used by regular mods_

- `post_init_clbk` (string) - Callback, which is called when `HooksModule:post_init()` is called. [OPTIONAL]  
_format: "table:function"_  

_`BLTModExtended:PostInitModules()` bubbles down to each module's `:post_init()`. See [mod.xml's advanced-attributes](Mod-Definition-File-(mod.xml)#advanced-attributes) for more information_  

### Untested attributes

These are basically obsolete, just use multiple mod.xml files instead, as described on top of this site.  

- `use_local_dir` (boolean) default: true [OPTIONAL]  

- `use_local_path` (boolean) default: true [OPTIONAL]  

- `folder_name` (string) [OPTIONAL]  

- `install_directory` (string) [OPTIONAL]  

- `version_file` (string) [OPTIONAL]  

- `manual_check` (boolean) default: false [OPTIONAL]  

- `dont_delete` (boolean) default: false [OPTIONAL]  

### Obsolete attributes

- ~~`is_standalone` (boolean) default: true~~ _Does effectively nothing_  
