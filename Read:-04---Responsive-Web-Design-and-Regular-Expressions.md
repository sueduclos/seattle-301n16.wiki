**CSS Grid Layout (aka "Grid")**, is a two-dimensional grid-based layout system. Source order does NOT matter.

`display:grid`  define a container element as a grid

`grid-template-columns` sets the column size

`grid-template-rows` sets the row size

`grid-column` places child elements

`grid-row` places child elements

**Terminology**

`**Grid Container**`
The element on which display: grid is applied. It's the direct parent of all the grid items. 

`**Grid Item**`
The children (i.e. direct descendants) of the grid container. 

`**Grid Line**`
The dividing lines that make up the structure of the grid. They can be either vertical ("column grid lines") or horizontal ("row grid lines") and reside on either side of a row or column. 

`**Grid Track**`
The space between two adjacent grid lines. You can think of them like the columns or rows of the grid. 

`**Grid Cell**`
The space between two adjacent row and two adjacent column grid lines. It's a single "unit" of the grid.

`**Grid Area**`
The total space surrounded by four grid lines. A grid area may be comprised of any number of grid cells.

Resources: [CSS Tricks ](https://css-tricks.com/snippets/css/complete-guide-grid/#grid-introduction)