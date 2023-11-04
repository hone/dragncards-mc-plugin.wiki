# How to Play
When you see a codeblock with the prefix "Menu:", it means to use the menu bar at the top listing each item to click through, i.e. `Menu: Menu > Clear table > Victory`
When you see a codeblock with the prefix "Prebuilt:", it means the menus in the prebuilt deck popup that can be accessed by accessing: `Menu: Menu > Load > Load prebuilt deck`.

All hotkeys can be viewed by hitting the `<Tab>` key.

## Number of Players
This will set the number of players and change the layout. The number of players are used for setting the villain health.

```
Menu: Layout > [X] Player(s)
```

Where `[X]` is the number of players playing. By default, this is set to 1 Player.

## Load player deck
The plugin has all the precons as well as loading custom decks from <marvelcdb.com>.
### Precon
```
Prebuilt: Hero Precons > [Hero]
```
Where `[Hero]` is the name of the hero.

### marvelcdb
```
Menu: Menu > Load via URL
```

In the popup, put the URL from the browser for a deck, i.e. <https://marvelcdb.com/deck/view/190778>

## Standard/Expert Modes
The game starts in Standard by default. The mode is used for setup automation including villain health.

This currently does not load the standard/expert cards into the encounter deck. These need to be loaded by hand. 

### Standard
To set the mode to standard:
```
Menu: Menu > Plugin Options > Set Standard Mode
```

To load the cards:
```
Prebuilt: Modular Sets > Core Set > Standard
```

### Expert
To set the mode to expert:
```
Menu: Menu > Plugin Options > Set Expert Mode
```

To load the cards:
```
Prebuilt: Modular Sets > Core Set > Expert
```

## Load a Modular Set
```
Prebuilt: Modular Sets > [Pack] > [Set]
```

Where `[Pack]` is the Marvel Champions product. `[Set]` is the name of the modular set to load.

## Load a Scenario
Some scenarios have automation, so it's helpful to do this last.

```
Prebuilt: Scenarios > [Pack] > [Scenario]
```

Where `[Pack]` is the Marvel Champions product. `[Scenario]` is the name of the scenario to load.

### Required Modular Sets
By default, the required modular sets for a given scenario will automatically be loaded. If you want to turn this off, there is an option for it:

```
Menu: Menu > Plugin Options > Toggle Loading Required Modular
```

## Load Campaign Cards
```
Prebuilt: Campaign > [Pack] > [Set]
```

Where `[Pack]` is the Marvel Champions product. `[Set]` is the name of the campaign set to load.

## Other Decks/Views (Groups)
If you're looking for decks or cards that you can't find, all the groups can be find in the "View" menu. These are split into global (Shared) and per player (Player) groups.

### Shared
```
Menu: View > Shared
```

### Player
```
Menu: View > Player [X]
```

### Table Buttons
In the bottom right (right of the Chat box) there are 4 buttons that are clickable that loads a vertical slice. Clicking on the same button again will remove it. These buttons are shortcuts for convenience:

* VD - Victory Display
* CAM - Campaign Cards
* OOP - Per Player Out of Play
* NEM - Per Player Nemesis Set