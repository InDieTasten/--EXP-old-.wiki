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
{menuName} -> Unique name of the menu the element is deleted from
{elemName} -> Unique name of the element to be removed
{property} -> Property to be modified (See this list)
{value}    -> Value the property gets set to
```