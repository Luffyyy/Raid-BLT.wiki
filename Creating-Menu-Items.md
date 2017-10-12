Read this before beginning reading: https://github.com/ModWorkshop/Raid-BLT/wiki/Creating-Menus

There multiple ways to create items, we will focus on the lua method, Json is really similar in the item creation, you can learn here what each parameter does, just remember that in Json/XML callbacks and value setting is different.

I'll probably create examples for Json and XML.

# Before we begin
There are parameters that most items have we will list them here:

 \* - Not all items

* `name` The name of the item
* `text` The text of the item.
* `localize` Should the text that was given be localized, true or false[true by default]
* `callback` A function(not a string like in pd2) that would be called after the item was pressed/got value changed/etc with two arguments: value and item.
* `x_offset` X offset of the item, this will add to the x position that item is set to.
* `y_offset` Same as X offset just for Y.
* `index` The position in the menu of the item, 1 is first[default is always last item]
* `ignore_align` Should the Align function ignore this item(this would allow you to set a custom position for the item using the x and y parameters)
* `x` X position
* `y` Y position
* `w` Width of the item*
* `h` Height of the item*
* `alpha` The opacity of the item, 0 to 1.
* `visible` Visibility of the item, true or false
* `enabled` Should the item be enabled, if disabled the item will not do anything, true or false*
* `background_color` background color of the item*

# Buttons
there are a few buttons which are all called by self:[ButtonName] : `Button`, `RoundedButton` `LongRoundedButton` `RoundedButton2` `LongRoundedButton2`
1st rounded buttons are the ones without a background and 2nd are with.

Buttons mostly need a text and a callback so for example(this should be in your menu class you made in the previous guide):
```lua
    self:Button({
        name = "my_button",
        text = "button_name",
        callback = callback(self, self, "button_clbk")
    })
    self:RoundedButton({
        name = "my_button2",
        text = "button_name2",
        callback = callback(self, self, "button_clbk")
    })
    self:LongRoundedButton({
        name = "my_button3",
        text = "button_name3",
        callback = callback(self, self, "button_clbk")
    })
    self:RoundedButton2({
        name = "my_button4",
        text = "button_name4",
        callback = callback(self, self, "button_clbk")
    })
    self:LongRoundedButton2({
        name = "my_button5",
        text = "button_name5",
        callback = callback(self, self, "button_clbk")
    })
```
**callback is supposed to be in the menu's class now instead of in MenuCallbackHandler and is not a string anymore**

possible parameters:
* `color` Item's color when unhighlighted(for example Color.blue or Color(0, 0, 1))
* `highlight_color` Item's color when highlighted

# Toggle
A toggle to set a value on or off.
```lua
    self:Toggle({
        name = "my_toggle",
        text = "toggle_name",
        value = true,
        callback = callback(self, self, "toggle_clbk"),
    })
```
* `value` The value of the toggle, true or false.

# Switch
same as Toggle just a little different looking, unused by the game.

# Slider
```lua
    self:Slider({
        name = "my_cool_slider",
        text = "slider_name",
        value = 50,
        min = 0,
        max = 100,
        callback = callback(self, self, "slider_value_changed"),
    })
```
* `value` The value of the slider, a number.
* `min` The minimum value the slider can have
* `max` The maximum value the slider can have

possible parameters:
* `value_format` The format of the value, default is %.2f means numbers would have 2 floats(for example 1.00)

# MultiChoice
```lua
    self:MultiChoice({
        name = "multichoice_thingy",
        text = "multichoice_name",
        callback = function(selected, item)
            local value = selected.value
        end,
        value = "some value",
        items = {
            {text = "one", value = "some value", something_else = true},
            {text = "two", value = {"a table value!"}}
        }
    })
```
**Callback is different here just to show an example, you don't have to write it like this**

* `value` The selected value of the multichoice, has to be the exact value.
* `items` A table that has the items that the multichoice can have, each item is a table that has a text and a value.

# Labels
labels are like the divider from pd2 BLT you could say, there's `Label` `Title` and `SubTitle`
if you just want to bump an item you can simply use x and y offset values.
Example of a label
```lua
    self:Title({text = "Title!", localize = false})
    self:SubTitle({text = "Sub Title", localize = false})
    self:Label({text = "Something Something", localize = false, y_offset = 20})
```

# Tabs
