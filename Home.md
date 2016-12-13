## Overview

Hoctable is a library of high order components built with react. The goal of the library is to provide developers with a set of re-usable components for foundational UX elements they will likely need; things like tables and menus. These components are responsible for doing the "grunt-work" of their station: opening popups in the correct location when clicked, adding column headers with events to control sorting, etc...

In many cases, to make these components as generic as possible, they must allow the developer to "customize" their contents. To do so, the library relies on a concept called "[high order programming](https://en.wikipedia.org/wiki/Higher-order_programming)". This means that the majority of the component modules define functions accepting components that return a component smart about the use of the component parameters. For example, the library's `Table` component accepts a `Row` component:

```javascript
const CustomTable = hoctable.hoc.Table(CustomRow);
```

The result is a table that will use the `CustomRow` component as it's contents when rendering out it's `tbody` contents.

Providing these "composable" components is only half the battle; the other is allowing the user to define how they behave. For this, the library relies on "delegate" interfaces provided to instances of the composed components. These delegates define how the component behaves - things like what data to render rows with or what options to display in a menu. By abstracting all of this behavior away from the component itself, developers can write meaningful tests without needing to interact with the DOM at all.

#### Async Rendering

Possibly the most significant benefit provided by this library is the asynchronous nature through which it loads in data from it's delegate interfaces to render.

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
