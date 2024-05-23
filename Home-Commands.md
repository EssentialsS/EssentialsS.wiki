# Home Commands

Set personal teleport locations for your use only

## Create

This allows you to create a home for yourself or for another player

``/home create [player] [world] [x] [y] [z] <Home name>``

### Permissions

This command has two permissions attached, the first is required to use the command while the second gives you ability to create a home for another player.

- ``essentialss.home.create.self``
- ``essentialss.home.create.other``

## Teleport

This allows you to teleport to a home for yourself or for another player

``/home teleport [player] [home name]``

this command is used by default on the home root, therefore you can use the command ``/home [player] [home name]`` for a quick command.

The ``home name`` argument is optional as if one is not provided then it will teleport you to the closest home you own

### Permissions 

This command has two permissions attached, the first is required to use the command while the second gives you ability to teleport a player to one of their homes.

- ``essentialss.home.teleport.self``
- ``essentialss.home.teleport.other``

## Remove

Simply removes a home from the player

``/home remove [player] <home name>``

### Permissions 

This command has two permissions attached, the first is required to use the command while the second gives you ability to remove a player's home.

- ``essentialss.home.remove.self``
- ``essentialss.home.remove.other``

## Homes

Simply lists all homes the player owns

``/homes [player] [page]``

If the ``page`` argument is not specified then page 1 is used

### Permissions 

This command has two permissions attached, the first is required to use the command while the second gives you ability to list another players homes.

- ``essentialss.home.list.self``
- ``essentialss.home.list.other``




