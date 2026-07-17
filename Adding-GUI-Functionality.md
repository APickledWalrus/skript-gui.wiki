# Getting Started

Now that we have created a GUI, the next step is to give it some functionality.
The `make gui slot` effect/section can be used to accomplish that:
```applescript
(make|format) [the] next gui [slot] (with|to) [[re]mov[e]able|stealable] %itemtype%
(make|format) gui [slot[s]] %integers/texts% (with|to) [[re]mov[e]able|stealable] %itemtype%
```

> [!TIP]
> Curious about why GUI slots can be text? \
> [Click here](https://github.com/APickledWalrus/skript-gui/wiki/GUI-Properties#layout) to read about custom layouts!

> [!TIP]
> What does it mean for an item to be removable? \
> [Click here](https://github.com/APickledWalrus/skript-gui/wiki/GUI-Properties#lock-status-stealable-items) to read about a GUI's lock status!

# Adding an Item

When used as an effect, `make gui slot` can be used to add items to the GUI.
By default, items cannot be removed from a GUI.

For example, we can taunt the player with a diamond:
```applescript
make the next gui slot with a diamond named "<blue>Try and steal me!"
```
<img width="678" height="640" alt="image" src="https://github.com/user-attachments/assets/31bc1eac-be92-4e53-a3c8-718f23718d16" />


# Adding an Item with Functionality

When used as a section, `make gui slot` can be used to add items to the GUI that run code when clicked.
By adding a colon to turn the line into a section, any code within that section will be run when the item is clicked:
```applescript
format the next gui slot with a cherry button named "<pink>Press me!":
	give the player a diamond
```
https://github.com/user-attachments/assets/b5bb3224-3f2c-4a00-992a-7a680f25feee

# Removing an Item

It's also possible to remove items (and their associated actions) by unformatting a slot.
This is done using the `unmake gui slot` effect:
```applescript
(un(make|format)|remove) [the] (next|last) gui slot
(un(make|format)|remove) gui [slot[s]] %integers/texts%
(un(make|format)|remove) [all [[of] the]|the] gui [slots]
```

For example, by nesting this within a `make gui slot` section, we can add an item that removes all items in the GUI when clicked:
```applescript
format the next gui slot with a potion of invisibility named "<purple>Magician's Potion":
	unformat all of the gui slots
```
https://github.com/user-attachments/assets/e1494804-7ec6-4aaf-80c4-686acbd848ce

> [!TIP]
> Wondering what else you can listen for in a GUI? \
> [Click here]() to view the other GUI events that can be used!

# Full Code

Now, our full code looks something like this:
```applescript
create a gui with a virtual chest inventory named "<rainbow>My Awesome GUI" with 3 rows:
	make the next gui slot with a diamond named "<blue>Try and steal me!"
	format the next gui slot with a cherry button named "<pink>Press me!":
		give the player a diamond
	format the next gui slot with a potion of invisibility named "<purple>Magician's Potion":
		unformat all gui slots
	open the last created gui for the player
```