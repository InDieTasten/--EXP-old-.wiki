# Tasks interpreted by the game
- **[GUI](https://github.com/InDieTasten/--UntitledGame--/wiki/doc_tasks#gui)**
  - [Menu](https://github.com/InDieTasten/--UntitledGame--/wiki/doc_tasks#menu)
    - [addMenu](https://github.com/InDieTasten/--UntitledGame--/wiki/doc_tasks#addmenu)
    - [removeMenu](https://github.com/InDieTasten/--UntitledGame--/wiki/doc_tasks#removemenu)
    - [modifyMenu](https://github.com/InDieTasten/--UntitledGame--/wiki/doc_tasks#modifymenu)
    - [getMenuDef](https://github.com/InDieTasten/--UntitledGame--/wiki/doc_tasks#getmenudef)
  - [Element](https://github.com/InDieTasten/--UntitledGame--/wiki/doc_tasks#element)
    - [addElement](https://github.com/InDieTasten/--UntitledGame--/wiki/doc_tasks#addelement)
    - [removeElement](https://github.com/InDieTasten/--UntitledGame--/wiki/doc_tasks#removeelement)
    - [modifyElement](https://github.com/InDieTasten/--UntitledGame--/wiki/doc_tasks#modifyelement)
    - [getElementDef](https://github.com/InDieTasten/--UntitledGame--/wiki/doc_tasks#getelementdef)
- **[Level](https://github.com/InDieTasten/--UntitledGame--/wiki/doc_tasks#level)**
- **[Settings](https://github.com/InDieTasten/--UntitledGame--/wiki/doc_tasks#settings)**
- **[Resources](https://github.com/InDieTasten/--UntitledGame--/wiki/doc_tasks#resources)**
- **[Lua-API](https://github.com/InDieTasten/--UntitledGame--/wiki/doc_tasks#lua-api)**

# GUI
## Menu
### addMenu
```lua
Task: "gui addMenu {menuName}"
with
{menuName} -> Unique name of the new menu
```

***

### removeMenu
```lua
Task: "gui removeMenu {menuName}"
with
{menuName} -> Unique name of the menu to be removed
```

***

### modifyMenu
```lua
Task: "gui modifyMenu {menuName} {property} {value}"
with
{menuName} -> Unique name of the menu to be modified
{property} -> Property to be modified (See this list)
{value}    -> Value the property gets set to
```

***

### getMenuDef
```lua
Task: "gui getMenuDef {menuName} {property}"
with
{menuName} -> Unique name of the menu requested
{property} -> Property requesting (See this list)
```

***

## Element
### addElement
```lua
Task: "gui addElement {menuName} {elemName}"
with
{menuName} -> Unique name of the menu the element is created in
{elemName} -> Unique name of the new element
```

***

### removeElement
```lua
Task: "gui removeElement {menuName} {elemName}"
with
{menuName} -> Unique name of the menu the element is deleted from
{elemName} -> Unique name of the element to be removed
```

***

### modifyElement
```lua
Task: "gui modifyElement {menuName} {elemName} {property} {value}"
with
{menuName} -> Unique name of the menu the element to be modified is located
{elemName} -> Unique name of the element to be modified
{property} -> Property to be modified (See this list)
{value}    -> Value the property gets set to
```

***

### getElementDef
```lua
Task: "gui getElementDef {menuName} {elemName} {property}"
with
{menuName} -> Unique name of the menu the element requested is located
{elemName} -> Unique name of the element requested
{property} -> Property requested (See this list)
```
#Level
#Settings
#Resources
#Lua-API