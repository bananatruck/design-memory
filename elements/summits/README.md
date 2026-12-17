# Summits

A footer drawn as a mountain range, with four of its peaks named.

## How it behaves

| Where or when | What the footer does |
|---|---|
| At rest | One range in ink runs along the foot of the page, edge to edge. Four names stand on one line, evenly spaced, each with a hairline down to its own summit. No two mountains are the same |
| On light or dark | The range, the hairlines and the names all take the text colour around them |
| On a wide screen | The long drawing sits in the middle and carries on past both edges. It fades out on screens wider than 2560px |
| Between 600 and 1120px | Everything scales down together, so the names stay over their peaks |
| On a phone | A second, shorter drawing spans the screen |
| Pointer on a name | The word is underlined and nothing else moves |
| Keyboard on a name | A 2px outline inside the target |
| Touch | Every link has a target at least 44px wide and tall |

There is no animation, so reduced motion has nothing to switch off.

## Install

Add one line to the `<head>`. Both drawings are inside the stylesheet, so there are no image files.

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/bananatruck/design-memory@main/elements/summits/summits.css">
```

Or copy [`summits.css`](summits.css) into your project and point the line at your copy:

```html
<link rel="stylesheet" href="/summits.css">
```

Then put this at the end of the page:

```html
<footer class="summits">
  <div class="summits-view">
    <div class="summits-range" aria-hidden="true"></div>
    <ul>
      <li><a href="mailto:you@example.com">email</a></li>
      <li><a href="https://github.com/you">github</a></li>
      <li><a href="https://www.linkedin.com/in/you">linkedin</a></li>
      <li><span>2026</span></li>
    </ul>
  </div>
</footer>
```

It needs no script and no framework. If your site is built by code, fill the year in from the code so it never goes stale.

## Adjust

- Colour: set `color` on `.summits` or on anything around it.
- Type: set `--summits-font` on `.summits`.
- Names: change the words and links. Keep four items, since each one stands over a summit.
- Other mountains: `python3 range.py summits.css 8` redraws both ranges into the stylesheet. Any other number gives another range. It needs `numpy`, `scipy` and `pillow`.
- Moving a summit: change it in the `wide` and `narrow` lists at the end of [`range.py`](range.py), run the script, then change its `--x` and `--h` in `summits.css` to match.
- A floating button in the bottom right corner: the names stay above it if it is no taller than 72px from the foot of the page.

## Remove

Delete the footer and the stylesheet line.

## Notes

- It uses CSS masks and container queries, so it needs a browser from 2023 or later.
- The drawing is original. `range.py` makes it from a height field, so there is no picture to license.
- Try it by opening [`demo.html`](demo.html) in a browser.

From [keshavjindal.dev](https://keshavjindal.dev). MIT licence.
