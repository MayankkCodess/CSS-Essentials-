#############CSS Flexbox Complete Cheat Sheet##############

This guide covers all Flexbox properties with simple one-line meanings.
Perfect for revision + GitHub documentation.

## 📌 1. display: flex

Turns an element into a flex container and its children into flex items.

display: flex;  /* enables flexbox layout */

## 📌 2. Flex Direction (flex-direction)

Controls the main axis direction (where items flow).

Property	Meaning
flex-direction: row;	Items flow left → right (default)
flex-direction: row-reverse;	Items flow right → left
flex-direction: column;	Items flow top → bottom
flex-direction: column-reverse;	Items flow bottom → top
## 📌 3. Flex Wrap (flex-wrap)

Controls whether items stay in one line or wrap to next.

Property	Meaning
flex-wrap: nowrap;	No wrapping, items shrink to fit
flex-wrap: wrap;	Items wrap to next line normally
flex-wrap: wrap-reverse;	Items wrap to next line in reverse cross-axis direction
## 📌 4. Flex Flow (flex-flow)

Shorthand for direction + wrap.

flex-flow: row wrap;   /* main axis left→right + wrap lines */

## 📌 5. Main Axis Alignment (justify-content)

Controls spacing along main axis.

Property	Meaning
justify-content: flex-start;	Items at start of main axis
justify-content: flex-end;	Items at end of main axis
justify-content: center;	Items centered on main axis
justify-content: space-between;	Space between items only
justify-content: space-around;	Space around items (edges half)
justify-content: space-evenly;	Equal space everywhere
## 📌 6. Cross Axis Alignment (align-items)

Aligns items individually along the cross axis.

Property	Meaning
align-items: flex-start;	Items align at top/left of cross axis
align-items: flex-end;	Items align at bottom/right
align-items: center;	Items centered on cross axis
align-items: stretch;	Items stretch to fill cross axis
align-items: baseline;	Items align by text baseline
## 📌 7. Multi-Line Alignment (align-content)

Works only when flex-wrap creates multiple rows/columns.

Property	Meaning
align-content: flex-start;	Rows packed at start of cross axis
align-content: flex-end;	Rows at end
align-content: center;	Rows centered
align-content: space-between;	Equal space between rows
align-content: space-around;	Space around rows
align-content: space-evenly;	Equal spacing top–middle–bottom
align-content: stretch;	Rows stretch to fill container
## 📌 8. Individual Item Alignment (align-self)

Overrides align-items for a single item.

Property	Meaning
align-self: auto;	Follow parent align-items
align-self: flex-start;	Move item to start
align-self: flex-end;	Move item to end
align-self: center;	Center this item only
align-self: baseline;	Align by text baseline
align-self: stretch;	Stretch only this item
## 📌 9. Flex Sizing (flex-grow, flex-shrink, flex-basis)
### 🟦 flex-grow

Controls how much an item expands when space is available.

flex-grow: 1;   // item grows to fill space

### 🟥 flex-shrink

Controls how much an item shrinks when space is limited.

flex-shrink: 0;  // item will NOT shrink

### 🟩 flex-basis

Sets the item’s initial size before growing/shrinking.

flex-basis: 200px;  // starting width or height

## 📌 10. Flex Shorthand (flex)

Sets grow, shrink, and basis together.

flex: 1 1 200px;  /* grow shrink basis */

Common shortcuts:
flex: 1;         /* flex: 1 1 0;  equal growth for all items */
flex: auto;      /* flex: 1 1 auto; */
flex: none;      /* flex: 0 0 auto; no grow, no shrink */

## 📌 11. Gap Properties

Spacing between flex items (not edges).

gap: 20px;
row-gap: 10px;
column-gap: 10px;

🎉 Flexbox Master Formula (Quick Memory)
flex-direction   → sets main axis direction
justify-content  → aligns along main axis
align-items      → aligns items on cross axis
align-content    → aligns WRAPPED lines on cross axis
align-self       → aligns one item individually
flex-grow        → item expands
flex-shrink      → item compresses
flex-basis       → item’s starting size
flex-wrap        → allow wrapping or not