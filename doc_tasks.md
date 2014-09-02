# Tasks interpreted by the game
- **GUI**
  - Menu
    - addMenu
    - removeMenu
    - modifyMenu
  - Element
    - addElement
    - removeElement
    - modifyElement
- **Level**
- **Settings**
- **Resources**

# GUI
## Menus

***

### addMenu
To create a new Menu you simply create a task:

``gui addMenu {menuName}``

where ``{menuName}`` is a unique name that later on identifies your new menu

Example: ``pushTask("gui","addMenu","myMenu") --create the menu 'myMenu'``

***

### removeMenu
To remove an existing Menu you simply create a task:

``gui removeMenu {menuName}``

where ``{menuName}`` is the unique name that was specified at the initialisation

Example: ``pushTask("gui","removeMenu","myMenu") --removes the menu 'myMenu'``

***

### modifyMenu
To modify an existing Menu you simply create a task:

``gui modifyMenu {menuName} {property} {value}``

where ``{menuName}`` is the unique name that was specified at the initialisation

and ``{property}`` one of this list

and ``{value}`` the new value the property is set to

Example: ``pushTask("gui","modifyMenu","myMenu","width","50") --sets the width of the menu to 50``