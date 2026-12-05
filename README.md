# Amelia's Stocking (for Andrew)

A Christmas wish list that Amelia sends to her brother Andrew. A red velvet stocking hangs on a green argyle background. The items drop into it one by one, then fly out into a list of cards with prices and links.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The whole page: HTML, CSS and JavaScript in one file. |
| `argyle.jpg` | The repeating argyle background tile. |
| `stocking.webp` | The stocking cutout. |
| `toolbox.webp`, `sweatpants.webp`, `candle.webp` | Cutout product photos for each item. |

## Editing the list

The items live in the `ITEMS` array near the top of the script in `index.html`. Each item has:

- `name`, `note`, `price`, `store`, `url`
- `img`, the cutout photo, plus `ar`, its width divided by its height
- `w`, `spot`, `tilt` and `z`, which set the item's size, where it drops in the stocking, its angle and its layer

## Animation

The drop and the fly-out use GSAP 3.12.5, loaded from cdnjs. If GSAP doesn't load, or the viewer has reduced motion turned on, the page skips the animation and opens straight to the list.

The "Got it" checkboxes save in each viewer's own browser.
