---
name: unslop-ui
description: Use when writing, refactoring, or reviewing a web or app UI, to find and remove common details that make an interface look AI-generated: colored left borders, extra explanatory text, nested modals, cute copy, decorative stat cards, badges on every row, layout shift, rows that are not fully clickable, mechanically stacked checkout pages, and skeletons that try to match a complex layout.
---

# Unslop your UI

An AI-generated interface is rarely wrong in one place. It is a pile of decorations that look like design: colored borders, helper sentences, badges, welcome lines. This skill turns the 10 details from the video *How to unslop your UI, part 1* into rules you can apply. The goal is not one visual style. It is to remove things that carry no information and still make the screen look generated.

Use it when starting a page, revising an existing screen, reviewing before delivery, or asking an agent to check a UI it just generated.

## 1. No colored left borders

**Before:** Every card or list item has a thick colored bar on the left, cycling through blue, yellow, green, orange, and purple. In "Today's orders", each order gets a different color.

**After:** Remove the colored left borders. Separate items with ordinary spacing, or with a very thin light horizontal divider when a line is needed.

**Notes:**
- If a color has no meaning, it should not be there. The left bar marks neither status nor group.
- The author later clarified that this is mainly about colored left borders on cards or rounded elements. Ordinary row dividers are fine.
- Before: a thick vertical stripe of a different color on the left of each order card.
- After: items separated only by space, or by a faint horizontal line.

## 2. Delete extra text

**Before:** The title, the submit button, and every field have a small explanatory sentence underneath. In the "Export transactions" form, Account, Dates, and Format each have a helper line, and so does the button.

**After:** Delete the redundant explanations. Keep the necessary labels and the primary action.

**Notes:**
- Do not repeat in a sentence what the label already says.
- Keep a note only when the user can realistically get it wrong and needs to know the consequence first.
- Before: "Choose the account you would like to export transactions from." under Account.
- After: only Account, Dates, Format, and Export transactions.

## 3. Never nest modals

**Before:** A modal opens another modal, which opens a third, which then opens a confirmation. "New event" opens "Add guests", which opens "Create group", which triggers "Discard this group?".

**After:** Flatten it to one layer. Do the side task inside the original form, for example with an inline multi-select for guests.

**Notes:**
- At most one modal layer on screen at a time.
- A secondary choice, such as picking people or a group, belongs in the current form, not in a new layer.
- Before: modal, then modal, then modal, then a confirmation.
- After: still inside "New event", guests are added with one multi-select.

## 4. Write plain copy

**Before:** Settings or a dashboard uses overly personified, jokey copy. The title is "Your files, finally free". The rows are "Room to breathe", "Sleep well tonight", "Better together, not apart", and "Goodbye, clutter!".

**After:** Use plain, standard names for the features.

**Notes:**
- Navigation and settings exist so people can find a feature, not to tell a joke.
- Before → after:
  - "Your files, finally free" → "Files"
  - "Room to breathe" → "Storage"
  - "Sleep well tonight" → "Backups"
  - "Better together, not apart" → "Shared folders"
  - "Goodbye, clutter!" → "Deleted files"

## 5. Critique it, then delete more

**Before:** The top of the page is a greeting and decorative stats. On "Bookings", "Welcome back, Sam..." sits above three stat cards (Bookings, Occupancy, Rating) that take half the screen, and the real list is pushed down.

**After:** Remove the welcome line and the decorative stat cards. Start with the tab navigation and the list.

**Notes:**
- After the first pass, ask again: if this block were gone, what would the user no longer know? If the answer is nothing, delete it.
- A welcome line almost never helps the current task.
- Keep stat cards only when the user came to this page to read those numbers.
- Before: greeting + three large stat cards + a list pushed below the fold.
- After: tabs + the booking list, with the vertical space left for the data.

## 6. Badges are for exceptions

**Before:** Every row in a list carries a colored status badge, including normal states. A freight list shows green "Delivered" and blue "On time" on ordinary rows.

**After:** Normal, expected states become plain text, or are left unmarked. Only an exception keeps a colored badge, so it can warn.

**Notes:**
- A badge interrupts scanning and points at the row that needs attention. If every row has one, none of them is pointed at.
- Before: Delivered and On time are both colored badges.
- After: Delivered and On time are plain text. Only the red "Delayed" keeps a badge.

## 7. No layout shift

**Before:** Expanding a control pushes the primary button and the helper text below it. On a hotel booking card, opening the date area shoves "Book room" and "Free cancellation until Feb 4" downward.

**After:** Move the helper text above "Book room", and keep the primary button fixed at the bottom of the card so it does not move during the interaction.

**Notes:**
- A button the user is about to press must not move while they are interacting.
- If expanded content needs space, let it use the area above the button instead of pushing the button.
- Before: after the date area opens, "Book room" sits lower than before.
- After: the note is above the button, and the button stays at the bottom of the card.

## 8. Make the full row clickable

**Before:** Each row ends with its own small "View" button, and only that button performs the action. A patients list puts "View" at the right of every row.

**After:** Remove the separate "View" button. End the row with a light chevron (`>`). Hovering highlights the whole row in light gray, and the whole row is the hit target.

**Notes:**
- If a row has one destination, do not add a button whose only job is to open it.
- The chevron already means "this opens". It does not need the word View.
- Before: a small View button at the end of the row; clicking the rest of the row does nothing.
- After: a chevron at the end, a light gray hover across the row, and a click anywhere on the row opens it.

## 9. Study real apps

**Before:** A checkout page is stacked in the order it was generated: "Total" at the top, form fields in the middle, "Place order" at the bottom.

**After:** Follow the checkout layout of mature mobile apps. Group the fields clearly, and put "Total" and "Place order" together in a sticky bottom bar.

**Notes:**
- Do not place things in the order they came to mind. Look at where similar products put the amount and the primary action.
- The amount and the submit button should stay visible while the form is being filled, not sit one at the top and one at the bottom.
- Before: Total at the top, fields in the middle, Place order at the very bottom.
- After: grouped fields, with Total and Place order together in a bottom bar.

## 10. Use one skeleton

**Before:** The loading state is four large rectangles in a 2×2 grid, trying to match a complex layout.

**After:** Use one simple, consistent skeleton of horizontal gray bars. When loading finishes, transition smoothly to the real content.

**Notes:**
- A skeleton only needs to say that content is on the way. It does not need to rehearse the final layout.
- Several different large blocks make the end of loading feel more jumpy.
- Before: a loading placeholder made of four large blocks.
- After: a few horizontal gray bars, then a smooth change to the real screen.

## Checklist before delivery

- [ ] Are colored left borders gone from cards and rounded elements? Are items separated by spacing or a thin horizontal line?
- [ ] Is there any helper text under a title, field, or button that only repeats the label?
- [ ] Are any modals nested? Has a secondary choice been moved back into the current layer?
- [ ] Are navigation and settings labels plain feature names, rather than personified or jokey phrases?
- [ ] After removing the welcome line and decorative stat cards, does the real content start sooner?
- [ ] Are normal states free of colored badges? Are badges kept only for exceptions?
- [ ] Does a primary button stay put when a date picker or similar control expands?
- [ ] Is the whole list row clickable, instead of only a small View button?
- [ ] On a checkout or submit page, are the amount and the primary action kept together and visible, the way mature apps do it?
- [ ] Does the loading state use one simple horizontal skeleton, rather than large blocks that mimic the layout?

## Source

- Original video and post: gokhan ([@gkurttech](https://x.com/gkurttech)), [How to unslop your UI, part 1](https://x.com/gkurttech/status/2136014514784989589)
- The note on colored left borders comes from the author's reply under that post: it mainly concerns left borders on cards or rounded elements; ordinary row dividers are fine.
