
An AutoUpdates-Module defines the data, the Raid-CLT should fetch automatic updates for this mod from.  
Be aware that having multiple AutoUpdate-Modules defined is obsolete!
If you want to provide auto updates for your assets, just put another mod.xml with an AutoUpdates-Module and the 3 basic attributes into the `assets/mod_overrides/MyMod/` folder as well. Yes it's that simple! :)

### Declaration
`<auto_updates />`

### Basic attributes

- `provider` (string) - Can either be `modworkshop` or `paydaymods` [REQ/OPT]  
_Only [OPT] when being replaced by [`custom_provider`](AutoUpdates-Module#custom_provider-element-untested) element. (untested)_

- `id` (string) - The unique paydaymods manager or modworkshop submission id of this mod [REQ]  

- `version` (string) - The version, that is used to match the online version with. [REQ/OPT]  
_Only [OPT] when `provider` is `paydaymods`, in this case hashing will be used instead_

### Basic examples

```
<auto_updates
        provider="modworkshop"
        id="12345"
        version="1.0"/>
```

```
<auto_updates
        provider="paydaymods"
        id="my_mod"/>
```

### Other attributes

- `hash_file` (string) -  [OPT/REQ]  
_This attribute may be required, when using "paydaymods" provider in an assets/mod_overrides/ subfolder. Should be relative to the RaidWW2 root folder. (untested)_

- `important` (boolean) default: false - Forces a notification popup while checking for updates at startup before enabling other mods, when there is an update available [OPT]  
_This is meant for the Raid-BLT's lua base, and should not be used by regular mods_

- `post_init_clbk` (string) - Callback, which is called when `HooksModule:post_init()` is called. [OPT]  
_format: "table:function"_  

_`BLTModExtended:PostInitModules()` bubbles down to each module's `:post_init()`. See [mod.xml's advanced-attributes](Mod-Definition-File-(mod.xml)#advanced-attributes) for more information_  

### Obsolete attributes

- `is_standalone` (boolean) default: true - Does effectively nothing. [OPT]  

### Untested attributes

These are basically obsolete as well, just use multiple mod.xml files instead, as described on top of this site.  

- `use_local_dir` (boolean) default: true -  [OPT]  

- `use_local_path` (boolean) default: true -  [OPT]  

- `folder_name` (string) -  [OPT]  

- `install_directory` (string) -  [OPT]  

- `version_file` (string) -  [OPT]  

- `manual_check` (boolean) default: false -  [OPT]  

- `dont_delete` (boolean) default: false  -  [OPT]  

## custom_provider element (untested)

### Declaration
`<custom_provider />`

### Attributes

- `check_func` (string) - Callback [OPT]  
_Format: "Table:Function"_  

- `download_file_func` (string) - Callback [OPT]  
_Format: "Table:Function"_  

- `check_url` (string) -  [OPT]  

- `version_api_url` (string) -  [OPT]  

- `get_files_url` (string) -  [OPT]  

- `download_file_func` (string) -  [OPT]  

- `page_url` (string) -  [OPT]  

- `download_url` (string) -  [OPT]  

### Example

```
<auto_updates
        id="12345"
        version="1.0">
    <custom_provider .../>
</auto_updates>
```
