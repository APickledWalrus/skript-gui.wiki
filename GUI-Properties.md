# Name

The name of a GUI is the title that was provided during its creation.
It can be set, cleared, or reset.
You can simply use Skript's '[name](https://docs.skriptlang.org/docs.html?search=#PropExprName)' expression to obtain this:
```applescript
the name of the gui
```

> [!NOTE]
> If you create a GUI using syntax not provided by skript-gui, this value may not be available or accurate.

# Size

The size of a GUI is the number of slots it has.
It can be set or reset.
You can simply use Skript's '[size](https://docs.skriptlang.org/docs.html?search=#PropExprSize)' expression to obtain this:
```applescript
the size of the gui
```

# Layout

skript-gui supports defining custom layouts for your GUI that makes defining many slots at once a breeze.
The layout of a GUI can be specified during its creation:
```applescript
create a gui with virtual chest inventory with 3 rows named "Layout GUI" and layout "xxxxxxxxx", "x-------x", and "xxxxxxxxx"
```

The important part of the syntax here is `and layout`, with the full pattern being: `[(and|with) (layout|shape) %-texts%]`. This goes at the end of the `create a gui` statement.

The layout of a GUI is comprised of texts, where each text represents a row in the inventory, and each character in the text represents a slot. By assigning the same character to multiple slots, those slots will share the same items and behavior when formatted.

So, we can format a specific part of the layout by specifying its identifying character as the slot:
```applescript
create a gui with virtual chest inventory with 3 rows named "Layout GUI" and layout "xxxxxxxxx", "x-------x", and "xxxxxxxxx":
	make gui slot "x" with gold ingot named "<gold>Treasure"
	open last gui to player
```

In-game, we can view the result:

<img width="668" height="278" alt="image" src="https://github.com/user-attachments/assets/5b2dc4f2-8032-43a3-9478-68d22909d75a" />

## Layout Expression

The layout of a GUI can also be obtained or change using the `gui layout` expression:
```applescript
[gui] (layout|shape)[s] of %guis%
%guis%'[s] [gui] (layout|shape)[s]
```

For example, we could edit the GUI to invert the shape when the treasure is clicked:
```applescript
create a gui with virtual chest inventory with 3 rows named "Layout GUI" and layout "xxxxxxxxx", "x-------x", and "xxxxxxxxx":
	make gui slot "x" with gold ingot named "<gold>Treasure":
		if the gui's layout starts with "x":
			set the gui's layout to "---------", "-xxxxxxx-", and "---------"
		else:
			set the gui's layout to "xxxxxxxxx", "x-------x", and "xxxxxxxxx"
open last gui to player
```

https://github.com/user-attachments/assets/335d3abf-42ae-4925-9c57-1376ce8d4168

# Lock Status (Stealable Items)

> [!Caution]
> Coming Soon
