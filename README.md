# Clove Hair Salon landing page slice

HTML and CSS recreation of the [Clove Beauty & Hair Salon Figma template](https://figmatemplify.net/component/clove-beauty-hair-salon-figma-landing-page-free-template). This is a slicing practice assignment: turn the design into a working page without CSS Display.

> [!NOTE]
> Work in progress. Header, hero, marquee, services, ritual, and team sections are done. Charity, FAQ, visit, and footer are next.

## Assignment constraints

- External stylesheet, linked from `index.html`.
- No `display` property for layout. No flexbox, no grid.
- Layout with `position`, `margin`, and `padding`.
- No obsolete HTML tags or attributes such as `<center>`, `<font>`, or `align`.

## Project structure

```
koda-b11-html5/
├── index.html                      page markup
├── style.css                       all styles
├── assets/                         decorations and logo exported from Figma
└── Hair Salon Website's Page.png   reference snapshot
```

## Layout approach

Every section follows the same pattern:

1. The section gets `position: relative` and becomes the positioning context.
2. Anything that sits beside something else gets `position: absolute` with `left`, `right`, `top`, or `bottom`.
3. Gaps between columns come from margins. Pinning a card with both `left` and `right` and adding side margins gives equal-width columns`.

Centering uses auto margins. For example, `top: 0; bottom: 0; margin: auto` with a fixed height centers the header nav.

## Units

- `rem` for font sizes, padding, and margins. `html { font-size: 62.5%; }` makes `1rem` equal `10px`.
- `%` for column and card widths.
- `px` for borders and box shadows.

## Assets

All ten files in `assets/` were exported from the Figma file: two hero plants, the services icon, five stylist icons, the FAQ plant, and the footer logo.

## Reference

![Design Reference](reference.png)
