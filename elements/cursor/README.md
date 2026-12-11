# Cursor

One small mark that turns into the control under it.

## How it behaves

| Where the pointer is | What the cursor does |
|---|---|
| Nowhere in particular | A 10px dot that inverts whatever is under it, so it shows on light and dark alike |
| On a button or other small control | Fills the control's box exactly and takes its corners: round on round, square on square. It draws no outline, so the control keeps its one border |
| On a plain text link | Wraps the words with the same margin on every side |
| On a control that already changes colour on hover | Stays out of the way and shrinks to a 4px dot |
| On a large clickable area, such as a card | The dot grows a little and nothing else |
| On a text field | A thin bar |
| Pressed | The fill gets a little stronger and the dot a little smaller |

Position, size and corners move together on one easing, so nothing lags behind anything else. It switches itself off on touch screens and makes its changes instantly when the visitor has asked for reduced motion.

## Install

Add one line before `</body>`:

```html
<script src="https://cdn.jsdelivr.net/gh/bananatruck/design-memory@main/elements/cursor/cursor.js" defer></script>
```

Or copy [`cursor.js`](cursor.js) into your project and point the tag at your copy:

```html
<script src="/cursor.js" defer></script>
```

There is nothing else to set up. It needs no stylesheet, no framework and no build step.

### Next.js

```tsx
import Script from "next/script";

<Script src="/cursor.js" strategy="afterInteractive" />
```

Put `cursor.js` in `public/` and add the tag once, in the root layout.

## Adjust

- `data-cursor="self"` on a control (or any parent) tells the cursor to leave it alone and show the small dot. Use it for controls that have their own hover effect.
- `data-cursor="fill"` forces the fill on a control the cursor would otherwise skip.
- The numbers at the top of the file set the sizes: `DOT` (idle dot), `BIG` (over large areas), `PAD_X` and `PAD_Y` (margin around a text link), and `TAU` (how quickly it moves, in milliseconds).
- What counts as clickable is the `CLICKABLE` selector on the first lines. Add your own selectors there.

## Remove

Delete the script tag. The cursor hides the system pointer only while it is running, so nothing else needs undoing.

## Notes

- It works by reading each control's own shape, so it suits any design: sharp corners, pills and circles all get the right fill.
- It skips controls whose own `:hover` rule paints a background, because inverting a fill that is already there would cancel it out.
- Try it by opening [`demo.html`](demo.html) in a browser.

From [keshavjindal.dev](https://keshavjindal.dev). MIT licence.
