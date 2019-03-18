
An AutoUpdates-Module defines the data, the Raid-CLT should fetch automatic updates for this mod from.  
Be aware that having multiple AutoUpdate-Modules defined is obsolete!
If you want to provide auto updates for your assets, just put another mod.xml with an AutoUpdates-Module and the 3 basic attributes into the `assets/mod_overrides/MyMod/` folder as well. Yes it's that simple! :)

### Declaration
`<auto_updates />`

### Basic attributes

- `provider` (string) - Can be `modworkshop` or `paydaymods` [REQ/OPT]  
_Only being replaced by `custom_provider` element, makes it [OPT]. (untested)_

- `id` (string) - The unique paydaymods manager or modworkshop submission id of this mod [REQ]  

- `version` (string) - The version, that is used to match the online version with. [REQ/OPT]  
_Only optional when `provider` is `paydaymods`, in this case hashing will be used instead_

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
_This attribute may be required, when used "paydaymods" provider in an assets/mod_overrides/ subfolder. Should be relative to the Raid root folder. (untested)_

- `important` (boolean) default: false - Forces a notification popup while checking for updates at startup before enabling other mods, when there is an update available [OPT]  
_This is meant for the Raid-BLT's lua base, and should not be used by regular mods_

### Obsolete attributes

- `is_standalone` (boolean) default: true - Does effectively nothing. [OPT]  

### Semi-Obsolete / Undocumented attributes

- `use_local_dir` (boolean) default: true - Should not be needed, would do untested stuff though. [OPT]  

- `use_local_path` (boolean) default: true - Should not be needed, would do untested stuff though. [OPT]  

- `folder_name` (string) - Should not be needed, would do untested stuff though. [OPT]  

- `install_directory` (string) - Should not be needed, would do untested stuff though. [OPT]  

- `version_file` (string) - Should not be needed, would do untested stuff though. [OPT]  

- `manual_check` (boolean) default: false - Should not be needed, would do untested stuff though. [OPT]  

- `dont_delete` (boolean) default: false  - Should not be needed, would do untested stuff though. [OPT]  

- `install` (function) - Should not be needed, would do untested stuff though. [OPT]  

- `failed` (function) - Should not be needed, would do untested stuff though. [OPT]  

- `done_callback` (function) - Should not be needed, would do untested stuff though. [OPT]  

- `finish` (function) - Should not be needed, would do untested stuff though. [OPT]  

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

- `has_page` (function) -  [OPT]  

- `get_info` (function) -  [OPT]  

### Example

```
<auto_updates
        id="12345"
        version="1.0">
    <custom_provider .../>
</auto_updates>
```
