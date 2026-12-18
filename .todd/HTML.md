# HTML Guidelines

Rules for every web page a person uses: dashboards, reports, admin lists, card grids, settings pages, and dialogs. JAVASCRIPT.md covers the script mechanics (escaping, timers, failed loads) and is not repeated here.

## Tables

These rules apply to data tables: dashboards, reports, admin lists, and tables nested inside an expanded row. A table counts as a data table when its rows come from data rather than being fixed page layout. A fixed legend or a layout grid follows none of them.

### Every Column Sorts

A violation is a column whose header does not sort the table when clicked, or a sort that compares numbers or dates as text. The rule is followed when clicking any header sorts by that column, clicking it again reverses the order, and the header shows ▲ or ▼ on the sorted column.

- Text columns start A to Z; number and date columns start biggest or newest first.
- Blank values sort last in both directions, so a reversed sort never opens on a screen of empty cells.
- The sort is stable: rows that tie keep the order they had before the click.

```javascript
function compareRows(left, right, column, direction) {
    const leftValue = column.sortValue(left);
    const rightValue = column.sortValue(right);
    const leftBlank = leftValue === null || leftValue === '';
    const rightBlank = rightValue === null || rightValue === '';
    if (leftBlank || rightBlank) {
        return leftBlank - rightBlank;
    }
    if (leftValue === rightValue) {
        return 0;
    }
    return (leftValue > rightValue ? 1 : -1) * direction;
}
```

Not: `rows.sort((left, right) => String(left.spend) > String(right.spend) ? 1 : -1)`, which puts `$9` above `$10`.

### Every Column Filters With Checkboxes

A violation is a column with no filter, or a filter that is a free-text box or a single-choice dropdown instead of a checkbox list. The rule is followed when every header has a filter button that opens a list of that column's values, each with a checkbox and a count, plus a search box, Select all, and Deselect all.

The filter button is a funnel icon, outlined when off and filled when on. It is never an arrow such as ▾ or ▼, which reads as a second sort arrow next to the header's own.

- Select all and Deselect all act on the values the search box currently shows, so "search `gpt`, Deselect all" removes every gpt model and nothing else.
- Each count is the number of rows with that value among the rows that pass every other filter, so the list shows what checking a box would leave.
- A cell with several values, such as a list of models, offers each value on its own; a row passes when any of its values is checked.
- An empty cell is the value `(blank)`, so blanks can be filtered like anything else.
- Number and date columns list named ranges instead of every value, such as `$0`, `under $1`, `$1 to $10`, or `today`, `last 7 days`, `older`, `never`. The range edges are named constants with a comment saying where they came from.
- A header with an active filter looks different from the others, and the page says how many filters are on.
- One control clears every filter and the search at once.

Store a filter as whichever list is shorter: the unchecked values when the user removed a few, or the checked values when the user picked a few. A value that first appears after the filter was set then follows the user's intent: shown when they were removing things, hidden when they were picking things.

```javascript
function filterFromChecks(allValues, checkedValues) {
    if (checkedValues.size === allValues.length) {
        return null;
    }
    const uncheckedValues = allValues.filter((value) => !checkedValues.has(value));
    return uncheckedValues.length < checkedValues.size
        ? {mode: 'exclude', values: uncheckedValues}
        : {mode: 'include', values: [...checkedValues]};
}
```

### One Value Per Column

A violation is a column that packs two fields into one cell, such as `$4.20 / $100.00 per 1d`, so neither field can be sorted or filtered. The rule is followed when every sortable, filterable column holds one field. A bar or a badge drawn from that one field is fine.

Bad: one `Budget` column showing spend, budget, and window together.

Good: separate `Window spend`, `Budget`, `% of budget`, and `Window` columns, with the less used ones hidden by default.

### Columns Drag To Reorder

A violation is a table whose column order cannot be changed by dragging a header. The rule is followed when dragging a header and dropping it on another moves the column there, with a visible marker showing where it will land. The columns panel offers the same reordering by drag and by up and down buttons, so it also works from the keyboard.

### Columns Hide And Come Back

A violation is a column that cannot be hidden from its header, or a hidden column that has no way back. The rule is followed when each header has a hide button and a Columns button opens a panel that lists every column, hidden ones included, with:

- a checkbox per column to show or hide it,
- drag and up and down buttons to reorder,
- Show all, and Reset to default.

The last visible column cannot be hidden. A table may start with some columns hidden when it has more than fit on one screen; the panel is how users find them.

### Remember the View

A violation is any part of the view that a copied link does not reproduce: search, filters, sort column and direction, column order, or hidden columns. The rule is followed when:

- all of it lives in the URL hash, and every change updates the hash, so a link opens exactly the view the sender saw;
- the layout is also saved in `localStorage`, keyed per table and with a version in the key, so a visit with no layout in the URL opens with the person's own last layout;
- a layout in the URL wins over the saved one, and opening a link never overwrites the saved layout until the person changes something themselves;
- state naming a column that no longer exists is ignored, and a new column appears at its default place instead of being lost.

Keep the layout short in the URL: list every column id in order and mark hidden ones, such as `cols=spend,alias,team,-window`, and leave it out entirely when it matches the default.

### Large Tables

A violation is a table that silently shows only part of the matching rows, or summary numbers computed from the shown rows only. The rule is followed when the table says how many rows match, shows a first batch with a "Show more" button for the rest, and computes every total from all matching rows.

### Controls

A violation is a sort, filter, hide, or drag control that is a bare `<span>` with a click handler, or a popup that cannot be closed without the mouse. The rule is followed when every control is a `<button>` or a labelled `<input>`, and every popup closes on Escape and on a click outside it.

### Verification

Before calling a table change done, open the page in a headless browser and drive it: sort a text, a number, and a date column both ways; filter with Select all and Deselect all under a search; drag a column; hide one and bring it back from the panel; reload and confirm the filters and layout are still there. Screenshot the result and look at it.

## Icons

### Icons, Not Emojis

A violation is an emoji or a text character such as ★, ⚙, or ☰ used as an icon, or icons taken from more than one set on the same page. The rule is followed when every icon comes from one open set, is inlined as SVG with `stroke="currentColor"` so it takes the text color, and has a `title` or `aria-label` saying what it means. The set's license file sits next to the icons.

### Free Sources

- [Lucide](https://lucide.dev) (ISC license): outline icons; the usual first choice.
- [Heroicons](https://heroicons.com) and [Tabler Icons](https://tabler.io/icons) (both MIT): outline and filled sets.
- [Iconify](https://icon-sets.iconify.design): a search across about 200 sets, Lucide, Heroicons, and Tabler among them. Each set keeps its own license, shown on its page, so check it and copy the icons from one set only.
- [Flaticon](https://www.flaticon.com): its free icons require an attribution link on the page and may not be redistributed as a set, so they do not suit an icon directory checked into a repo. Use it only when none of the open sets has the icon.

### On and Off

An on/off icon such as a star is an outline when off and filled when on, in the same color. It never changes to a second icon or a second color.

### Styling

Style icons through a class such as `.icon`. A bare `svg` or `svg circle` selector repaints every icon on the page, such as filling every circle in a globe or a clock with the logo's color.

```css
.icon { width: 16px; height: 16px; fill: none; stroke: currentColor; }
.icon.on { fill: currentColor; }
```

Not: `header svg circle { fill: #8b5cf6; }`, which was meant for the logo and also filled the globe icon on every card.

## Color

### 60-30-10

A violation is a page where the accent color is spread across many elements, such as every title, link, icon, and button, so nothing stands out. The rule is followed when the page uses three color roles in roughly a 60-30-10 split:

- **60%, base:** the background and most surfaces, plus body text in a neutral grey or near white. Most of the page is this.
- **30%, secondary:** a second, quieter color that groups or labels things, such as card titles, the selected tab, or a header band. Use it sparingly; many pages need little of it.
- **10%, accent:** the one action the page is for, such as "Create" or "Save". One accented button per view. Everything else that can be clicked, such as a star, a gear, view switches, or Cancel, is neutral and brightens on hover.

Define the three roles once as CSS variables and use only those, so a stray color is easy to spot in review. The values below are an example for a dark page, not required colors.

```css
:root {
    --color-base: #0d1117;
    --color-surface: #161b22;
    --color-text: #e6edf3;
    --color-secondary: #c9bfff;
    --color-accent: #2f81f7;
}
```

Not: the logo color reused for every title, star, and icon outline, which leaves the main button no brighter than a card title.

### Status Colors

Red, yellow, and green mean a state such as failed, warning, or passed, not decoration. They sit outside the 60-30-10 split, appear only where a state is shown, and always come with an icon or a word, so color is never the only signal. Never use saturated yellow or red text on a dark background; put the color on a badge or an icon instead.

## Buttons

### Unavailable Actions

A violation is a button that disappears while it can't be used, or one that stays clickable and then fails with an error. The rule is followed when the button stays in place, greyed out with the `disabled` attribute, and its tooltip says what would make it work, such as "Sign in to create one" or "Only the owner can delete this".

- The tooltip names the missing step or permission, not just "Unavailable".
- A disabled button keeps its place and size, so the layout doesn't shift when it turns on.
- The server still checks the permission. A greyed button is a hint, not the protection.

Not: hiding "Create" for signed-out visitors, which leaves them no way to learn that signing in would let them create one.

### Confirming Actions

A violation is a button that changes something outside the page, such as a ticket, a message, or a deletion, in one click with no question. The rule is followed when the click opens a dialog that says exactly what will happen, such as "Move ticket 123 to Done?", and the action runs only after the person confirms.

- The dialog's wording comes from the side that does the action, and the confirm button names it, such as "Delete", never "OK".
- Cancel has the focus, and Escape, a click outside, the close button, and leaving the page all cancel.
- The dialog says how far the action reaches: how many items or people it touches, and whether it can be undone, such as "Delete 3 dashboards shared with 40 people? This can't be undone."
- The confirm button disables once clicked, so a double click runs the action once.
- Small edits made one keystroke or one click at a time, such as a table cell or a pixel, and actions with an undo, such as moving to a trash, don't ask. An undoable action shows a notice with an Undo button instead.
- A change that reaches many items, such as a setting applied to every project, first shows a preview of what will change, and applies only from a separate button on that preview.
- Deleting something large that can't be restored, such as a whole project, asks the person to type its name, and the confirm button stays disabled until the name matches.

Use a `<dialog>` opened with `showModal()`, which already cancels on Escape, and close it on a click outside:

```javascript
dialog.addEventListener('click', (event) => {
    if (event.target === dialog) {
        dialog.close('cancel');
    }
});
```

Not: a "Close ticket" button on a dashboard that calls the issue tracker on click, so a stray click closes a ticket.

## Times

A violation is a time shown in the wrong form for what the reader needs, or a shortened time that hides the exact moment. The rule is followed when the form matches the use and the exact time is always one hover away.

- **Relative** ("5 minutes ago", "3 days ago") is for when something last changed or ran, such as a card's edited time.
- **Exact** (`YYYY-MM-DD HH:MM:SS`, with milliseconds when events can land in the same second) is for logs, audit trails, and anything compared across rows or systems.
- **Dates** are always `YYYY-MM-DD`, never `12/08` or `Dec 8`.
- **Hover** on any time shorter than exact, whether relative or date-only, shows the full `YYYY-MM-DD HH:MM:SS` and its zone.
- **Time zone** is named on every exact time, such as `UTC` or `-05:00`, and one page uses one zone throughout.
- **Live pages** update relative times while open, so "just now" doesn't stay on screen for an hour.

Put the exact time in the `datetime` attribute of a `<time>` element and repeat it in `title`, so hover, sorting, and copying all use the same value:

```html
<time datetime="2026-12-08T17:00:00Z" title="2026-12-08 17:00:00 UTC">5 hours ago</time>
```

Not: a log table whose Time column reads "2 hours ago" on every row, so the order of events within those two hours is lost.

## Item Lists

A violation is a page of many items, such as cards, tiles, or rows, that a reader can't narrow or fit to their screen. The rule is followed when:

- A search box matches every text field shown on the item, such as title, name, owner, and description.
- The reader can switch to a compact view and choose how many items fit per page, with the rest on numbered pages.
- The search, view, and page number go in the URL, so a copied link opens the same view, and the browser remembers the reader's last view.

Not: a grid of identical cards with no search and no compact view, so finding one item among fifty means scrolling and reading every title.

## Page Text

### Text Is About The Reader's Task

A violation is page text that describes how the page was built, what the server is doing, or a field name from the code, such as "Built with Hugo", "Processed locally in your browser", "Your upload is in the queue", or a button reading "Save as relation: known". The rule is followed when every label, heading, and help line says what the reader can see or do, in the reader's words, and build details stay in the README or an About page.

Not: a dashboard subtitle reading "Real-time React + SQLite analytics engine" above a table of budgets.

## Layout

### Every Element Has A Job

A violation is an element that tells the reader nothing, such as a small uppercase label above a heading that already says what the section is, a gradient or blurred shape behind the content, or a badge on a state that never changes. The rule is followed when every label, color, border, and animation shows state or order of importance.

- A badge such as "Live", "Synced", or "Verified" appears only for a state that is not the default, such as Disconnected, Error, or Syncing (3 left).
- Animation means work is in progress, and stops when it is done.

Not: an "01 // OVERVIEW" label above an "Overview" heading, next to a pulsing green dot that is always on.

### Space Before Boxes

A violation is content split up with a bordered box around every group, or boxes nested inside boxes. The rule is followed when groups are separated by spacing, headings, and type size first, and a card border is used only for items the reader handles one at a time, such as a grid of things to open or pick.

Not: a settings page where each field sits in its own card, inside a section card, inside a page card.

## Verification

A violation is calling a page change done without looking at it. The rule is followed when:

- Every state the change touches is rendered in a headless browser at its real size and the screenshot is looked at: hover, open menus, empty lists, and signed out and signed in.
- The page is also rendered with the worst data it can hold: the longest name, the largest number, a very long list, and an empty account. Dialogs are opened in that state too. In one project, a large number ran out of its box only with such data.
- Text and icons are checked for contrast against the background, at the sizes they appear.
- A new logo, color, or style is shown as several candidates side by side, rather than one guess.

Not: shipping a new header color after reading the CSS, without seeing that the title is now unreadable on the dark band.
