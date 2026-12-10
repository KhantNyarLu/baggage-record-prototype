# Bag record prototype: fix log

Every fix made to the prototype, newest version first.

- **Prototype:** https://claude.ai/artifact/NyD38cvDJkZC1KL11g3EAF
- **Built from:** the App Solution Site Map (Figma) and the team palette

To add a fix, copy the template at the bottom and fill it in under the right version.

---

## Version 8: more side padding
**Published:** 10 Dec 2026, 3:32 pm

| # | Problem | Fix | Where |
|---|---|---|---|
| 24 | Content sat too close to the left and right edges, especially in a narrow window or side panel. | Increased the side padding from 16–40px to 24–96px, depending on screen width. The maximum page width grew from 1120px to 1200px, so the content area on big screens stays about the same. | Every page |

---

## Version 7: hero section on My bags
**Published:** 4 Dec 2026, 5:50 pm

| # | Problem | Fix | Where |
|---|---|---|---|
| 21 | The button said "Document a bag", which sounds less personal. | Renamed it "Document my bag". The form it opens has the same title. | My bags, Document my bag |
| 22 | Nothing on the home page drew people to the main action. | Added a hero section at the top: the headline "Photograph your bag before you check it in", one line on why it matters, the "Document my bag" button and the team's suitcase illustration (`hero.webp`). Clicking the suitcases also opens the form. On phones the picture sits on top and the button fills the width. | My bags |
| 23 | The "My bags" title and count competed with the new hero. | They moved to a smaller heading just above the search box. | My bags |

---

## Version 6: light and dark mode
**Published:** 4 Dec 2026, 4:33 pm

| # | Problem | Fix | Where |
|---|---|---|---|
| 17 | The site only had a dark mode. | Added a light mode with a pure white (#FFFFFF) background, light grey (#F3F3F5) cards and fields, and navy text. (It first used Cloud Cream, #F8F3D5, and was switched to white at the team's request.) A sun/moon button in the header switches modes. The site starts in your device's mode and remembers your choice. | Header, every page |
| 18 | Pink links and red error text were hard to read on a light background. | Light mode uses a deeper pink (#B3306B) for links, back buttons and focus outlines, and a darker red (#A8202A) for errors and the Delete button. Dark mode keeps the original colours. | All links, forms, Delete bag |
| 19 | The damage report would blend into the light background. | In light mode the report is white with a thin grey border and a soft shadow. | Damage report preview |
| 20 | Some colours were fixed to dark mode: the header, pop-ups, messages at the bottom of the screen, the selected filter button and the calendar icon. | All of them now switch with the mode. | Header, pop-ups, messages, My bags filters, Document a bag |

---

## Version 5: delete a bag
**Published:** 4 Dec 2026, 4:00 pm

| # | Problem | Fix | Where |
|---|---|---|---|
| 14 | There was no way to delete a documented bag. | Added a "Delete bag" button (red outline) under the pickup outcome. It asks you to confirm first. After deleting, an Undo button shows for 6 seconds. | Bag record |
| 15 | With one bag, the count read "1 bags documented". | It now says "1 bag" or "2 bags", whichever fits. | My bags |
| 16 | The note said "the two bags above are samples" even after a bag was deleted. Deleting every bag also showed "No bags match that search". | The note no longer says how many bags there are. When no bags are left, the page says "No bags yet. Document a bag before you check it in." | My bags |

---

## Version 4: logo placeholder
**Published:** 4 Dec 2026, 3:52 pm

| # | Problem | Fix | Where |
|---|---|---|---|
| 13 | The header showed a made-up "Bag record" name and suitcase icon, but the product's name and logo aren't decided yet. | Replaced them with a box outlined in grey dashes that says "Logo". It still takes you back to My bags when clicked. | Header, every page |

---

## Version 3: consistent form fields
**Published:** 4 Dec 2026, 3:50 pm

| # | Problem | Fix | Where |
|---|---|---|---|
| 11 | Dropdowns used the browser's built-in style. They were shorter, with sharper corners and a thinner border than the text fields. | Turned the built-in style off. Every dropdown and text field is now 52px tall, with the same corners, border and background. Dropdowns get a matching grey arrow. | Document a bag, Airline profile, Compare airlines, Compare photos |
| 12 | The date field looked slightly different from the others, with a dark calendar icon. | Matched the date field to the other fields. The calendar icon is now light and sits at the right edge. | Document a bag |

---

## Version 2: responsive website
**Published:** 4 Dec 2026, 3:40 pm

| # | Problem | Fix | Where |
|---|---|---|---|
| 5 | The prototype sat inside a phone frame, so it wasn't a real website on desktop. | Rebuilt as a responsive site. On desktop there's a header at the top with the "My bags" and "Airlines" links. Under 760px the links move to a bottom tab bar. | Whole site |
| 6 | On desktop every screen stayed in one narrow column. | The bag record and airline profile split into two columns at 900px and wider. Forms and reports are capped at 680px wide, and lists at 820px. | Bag record, Airline profile, forms |
| 7 | Pop-ups only worked as phone-style sheets that slide up from the bottom. | On desktop they open as dialogs in the centre of the screen. Photos open full screen. | Take photo, Enlarge photo, Received in good condition |
| 8 | On phones the bottom tab bar appeared at the top of the screen. | Turned off the header's blur effect on mobile. It was trapping the tab bar inside the header. | Navigation (mobile) |
| 9 | On phones the bag cards dropped to one column. | Two columns under 600px wide. | My bags |
| 10 | The desktop intro text beside the phone no longer fit the layout. | Removed it. The note about sample data and resetting on reload moved under the bags on the home screen. | My bags |

---

## Version 1: first build
**Published:** 4 Dec 2026, 3:37 pm

These were fixed during testing, before version 1 was published.

| # | Problem | Fix | Where |
|---|---|---|---|
| 1 | Typing in a search box replayed the screen's slide-in animation on every key press. | The animation now only plays when you move to a new screen. | Search on My bags and Airlines |
| 2 | Adding a photo erased everything already typed into the form. | Form entries are kept when the photo pop-up opens, and also when a save fails because a field is missing. | Document a bag |
| 3 | The page around the phone ignored light/dark mode. | It now follows the theme, and the app stays dark. (Replaced in version 2.) | Page background |
| 4 | A new screen opened partway down, at the last screen's scroll position. | Every new screen now opens at the top. | All screens |

---

## Known limitations (not bugs)

- **No PDF download or sharing.** The artifact viewer blocks downloads, so "Download PDF" and "Share PDF" are replaced with **Copy report text**.
- **Changes don't save.** Anything added or deleted resets when the page reloads.
- **Sample data.** Traveller ratings, desk locations and phone numbers are made up, and are labelled as samples in the prototype. The U.S. DOT figures (American, United and Delta, Jan–Jun 2026) are real. Air Canada isn't in the DOT report because it only covers U.S. airlines.
- **Camera.** "Take photo" uses the phone's own camera or file picker. "Use a sample photo" is there for demos on a laptop.

---

## Template

```
| # | Problem | Fix | Where |
|---|---|---|---|
| 11 | What was wrong, from the user's point of view | What changed | Screen or feature |
```
