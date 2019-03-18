In Raid the menu system has changed, the menu items from payday 2 are not used anymore and menu nodes are now just one in every menu making the old system of menu building broken.  

so in Raid BLT we had to rework the custom menu creation.  

# BLTMenu and RaidMenuHelper
to create menus in Raid BLT you'll need to first of all hook into the script "lib/managers/menu/menucomponentmanager" in your mod.xml like so:  

```xml
<table name="some mod name">
    <hooks>
        <hook source_file="lib/managers/menu/menucomponentmanager" file="MyMenu.lua" />
    </hook>
</table>
```

Of course don't forget to create the script which is in our case 'MyMenu.lua'  

Here's a template we will go over:  

```lua
MyMenu = MyMenu or class(BLTMenu)

function MyMenu:Init(root, args) 
    --do something
end

Hooks:Add("MenuComponentManagerInitialize", "MyMenu.MenuComponentManagerInitialize", function(self)
    RaidMenuHelper:CreateMenu({
        name = "my_menu",
        name_id = "my_menu_name_id",
        inject_menu = "blt_options",
        class = MyMenu,
    })
end)
```

Rundown of the script:  

```lua 
MyMenu = MyMenu or class(BLTMenu)
```

We inherit the BLTMenu class so we can use functions to create the items and that the menu will be easy to setup in general.  

```lua
function MyMenu:Init(root, args)
    --do something
end
```

The function where you would create your items, can be removed if you create the items using your mod.xml file  

**Other possible functions:**

```lua
function MyMenu:Close()
    --do something
end
```

The function will be called whenever the menu gets closed(be careful in this stage the menu items are destroyed)  

For advanced developers, there are also the Sort() and Align() functions, which can be overriden, as you can see in base/res/ui/BLTMenusBase.lua.  

In regular cases, it should be enough, to just leave the inherited default implementation, though.  
If you don't know what that means, it's all good. Just forget about it.  

```lua
Hooks:Add("MenuComponentManagerInitialize", "MyMenu.MenuComponentManagerInitialize", function(self)
    RaidMenuHelper:CreateMenu({
        name = "my_menu",
        name_id = "my_menu_name_id",
        inject_menu = "blt_options",
        class = MyMenu,
    })
end)
```

The most important part, without this the game has no idea what your class is for.
In this part we hook into menu component manager(important class for menus) init function and in the function itself we create our menu.

If you want to have dynamically generated sub-menus, bear in mind that each and every menu must have its own BLTMenu inheriting class! Otherwise each of your menus will appear in each other one, recursively.

## RaidMenuHelper:CreateMenu(parameters)

### Basic parameters

- `name` (string) - Name of your menu, will be used to open the menu using managers.raid_menu:open_menu function  

- `name_id` (string) - Localization key of the text that will be used on the button of your menu  

- `inject_menu` (string) - The menu name that the button of the menu should be injected to, if you create an options menu, you should keep it blt_options.  

- `class` (BLTMenu) The class we made at the beginning, we have to define it so the game can initialize the class and that our items would be created.  

## Advanced parameters

- `args` (table) - An arguments table, which gets passed as second parameter to `Init()` while creating the menu. you can pass whatever you want in this.  

- `inject_list` (boolean) default: false - Used to inject the button into a list(like in main menu or options menu start, blt_options for example is injected into 'raid_menu_left_options')  

- `inject_after` (string) - Used by `inject_list` to determine after which button should the button be injected  

## Full advanced example

```lua
MyMenu = MyMenu or class(BLTMenu)

function MyMenu:Init(root, args)
    local menu_id = args.menu_id
    local data = args.data
    -- create menu items
end

function MyMenu:Close() 
    -- save options
end

Hooks:Add("MenuComponentManagerInitialize", "MyMenu.MenuComponentManagerInitialize", function(self)
    local menu_id = "my_menu"
    local other_data = 1
    RaidMenuHelper:CreateMenu({
        name = menu_id,
        name_id = "my_menu_name_id",
        inject_menu = "blt_options",
        class = MyMenu,
        args = {menu_id = menu_id, data = other_data}
    })
end)
```

## Obsolete parameters

- ~~`back_callback`~~ Use 'Close()' callback instead.  

- ~~`focus_changed_callback`~~ Not implemented, bind dynamically created functions to your items at creation time for callbacks on value change instead. It's not the same, but should cover the same purpose.
