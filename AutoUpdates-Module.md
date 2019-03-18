
An AutoUpdates-Module defines the data, the Raid-CLT should fetch automatic updates for this mod from.  
Be aware that having multiple AutoUpdate-Modules defined is obsolete!
If you want to provide auto updates for your assets, just put another mod.xml with an AutoUpdates-Module and the 3 basic attributes into the `assets/mod_overrides/MyMod/` folder as well. Yes it's that simple! :)

### Declaration
`<auto_updates />`

### Basic attributes

- `provider` (string) - Can be `modworkshop` or `paydaymods` [REQ/OPT]  
_Only being replaced by `custom_provider` element, makes it [OPT]_

- `id` (string) - The unique paydaymods manager or modworkshop submission id of this mod [REQ]  

- `version` (string) - The version, that is used to match the online version with. [REQ/OPT]  
_Only optional when `provider` is `paydaymods`, in this case hashing will be used instead_

### Basic example

```
<auto_updates
        provider="modworkshop"
        id="12345"
        version="1.0"/>
```

### Advanced attributes

- `use_local_dir` (boolean) default: true -  [OPT]  

- `use_local_path` (boolean) default: true -  [OPT]  

- `folder_name` (string) -  [OPT]  

- `install_directory` (string) -  [OPT]  

- `version_file` (string) -  [OPT]  

- `hash_file` (string) -  [OPT]  

- `manual_check` (boolean) default: false -  [OPT]  

- `important` (boolean) default: false -  [OPT]  

- `dont_delete` (boolean) default: false  -  [OPT]  

- `install` (function) -  [OPT]  

- `failed` (function) -  [OPT]  

- `done_callback` (function) -  [OPT]  

- `finish` (function) -  [OPT]  

- ~~`is_standalone` (boolean) default: true~~ - Obsolete [OPT]  
