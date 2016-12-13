## Overview

Hoctable is a library of high order components built with react. The goal of the library is to provide developers with a set of re-usable components for foundational UX elements they will likely need. Examples include:

* Tables
* Dropdown Menus
* Search Inputs

In many cases, to make these components as generic as possible, they must allow the developer to "customize" their contents. To do so, the library relies on a concept called "[high order programming](https://en.wikipedia.org/wiki/Higher-order_programming)". 

## Contents


#### Components

| Name | Description | Module |
| ---- | ---- | ---- |
| [Action Menu]() | Button that opens a Popup | [`hoctable/hoc/action_menu`](https://github.com/dadleyy/hoctable/blob/master/src/hoctable/hoc/action_menu.tsx) |
| Select | Button + Popup with selectable options | [`hoctable/hoc/select`](https://github.com/dadleyy/hoctable/blob/master/src/hoctable/hoc/select.tsx) |
| Multi Select | Button + Popup with toggle-able options | [`hoctable/hoc/multi_select`](https://github.com/dadleyy/hoctable/blob/master/src/hoctable/hoc/multi_select.tsx) |
| Table | Table with pagination + sorting | [`hoctable/hoc/table`](https://github.com/dadleyy/hoctable/blob/master/src/hoctable/hoc/table.tsx) |

#### Services

1. `hoctable/services/window`
2. `hoctable/services/popups`
