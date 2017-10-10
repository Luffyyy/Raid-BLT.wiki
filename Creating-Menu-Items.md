There multiple ways to create items, we will focus on the lua method, Json is really similar in the item creation, you can learn here what each parameter does, just remember that in Json/XML callbacks and value setting is different.

I'll probably create examples for Json and XML.

# Before we begin
There are parameters that most items have we will list them here:

 \* - Not all items

* `name` The name of the item
* `text` The text of the item.
* `localize` Should the text that was given be localized, true or false,
* `callback` A function(not a string like in pd2) that would be called after the item was pressed/got value changed/etc with two arguments: value and item.
* `x_offset` X offset of the item, this will add to the x that item is set to.
* `y_offset` Same as X offset just for Y.
* `index` The position in the menu of the item, 1 is first.
* `ignore_align` Should the Align function ignore this item(this would allow you to set a custom position for the item using the x and y parameters)
* `x` X position
* `Y` Y position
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
```
    self:Button({
        name = "button",
        text = "button_name",
        callback = callback(self, self, "button_clbk")
    })

```
**callback is supposed to be in the menu's class now instead of in MenuCallbackHandler and is not a string anymore**
possible parameters:
* `color` Item's color when unhighlighted(for example Color.blue or Color(0, 0, 1))
* `highlight_color` Item's color when highlighted