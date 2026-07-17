The easiest way to create a GUI is using the `virtual inventory` expression, which allows creating an inventory of any type with any name.

# Creating a Virtual Inventory

skript-gui provides a simple expression for creating inventories of any type:
```applescript
virtual %inventorytype% [with size %-number%] [(named|with (name|title)) %-textcomponent%]
virtual %inventorytype% [with %-number% row[s]] [(named|with (name|title)) %-textcomponent%]
virtual %inventorytype% [(named|with (name|title)) %-textcomponent%] with size %-number%
virtual %inventorytype% [(named|with (name|title)) %-textcomponent%] with %-number% row[s]
```
Simply, you create a GUI using an [inventory type](https://docs.skriptlang.org/docs.html?search=#inventorytype), and optionally a `name` and `size`. Note that `size` is only applicable for chest inventories, and it represents the number of rows the chest has (between `1` and `6`). A [text component](https://docs.skriptlang.org/docs.html?search=#textcomponent) is a string with formatting, such as colors and decorations. You can read more about text formatting on Skript's documentation site [by clicking here](https://beta-docs.skriptlang.org/scripting/text/).

In this example, we create a simple chest inventory that we can later use for a GUI:
```applescript
a virtual chest inventory named "<rainbow>My Awesome GUI" with 3 rows
```

> [!IMPORTANT]
> A virtual inventory, as you may be able to tell from the name, is not a real inventory. \
> For example, a `virtual furnace inventory` cannot actually be used to smelt items. \
> If you need to create a GUI using a *real*, working inventory, see the [experimental menu type GUI]().

# Creating a GUI

You can create a GUI using any kind of inventory, which is why the `virtual inventory` expression explained above is provided. The syntax for creating a GUI is:
```applescript
create [a] [new] gui [[with id[entifier]] %-string%] with [a] %inventory% [(and|with) ([re]mov[e]able|stealable) items] [(and|with) (layout|shape) %-strings%]
```

While there are a few different GUI properties available to specify in this syntax, we are only focusing on one for now: the inventory the GUI will use.

> [!TIP]
> Curious about the other GUI properties? [Click here](https://github.com/APickledWalrus/skript-gui/wiki/GUI-Properties) to read more about them!

Now, we can combine this syntax with the `virtual inventory` expression from above to create a GUI:
```applescript
create a gui with a virtual chest inventory named "<rainbow>My Awesome GUI" with 3 rows
```

## Using a Created GUI

When that statement runs, the GUI will be created and ready to use. It can be accessed using the `last created gui` expression:
```applescript
[the] (last[ly] [created|edited]|created|edited) gui
```
As the name implies, it returns the last gui created (in that trigger) using a `create a gui` statement.

# Opening a GUI

Opening a GUI is simple: there's no special syntax. You can open a GUI using Skript's regular '[open inventory](https://docs.skriptlang.org/docs.html?search=#EffOpenInventory)' effect. Again, we can access the created gui using the `last created gui` expression. So, our full trigger looks like this:
```applescript
create a gui with a virtual chest inventory named "<rainbow>My Awesome GUI" with 3 rows
open the last created gui for the player
```

Running it in-game, we can see the full results:

<img width="674" height="644" alt="image" src="https://github.com/user-attachments/assets/aa62f494-2ceb-4d63-8fc3-67b030a8e07c" />
