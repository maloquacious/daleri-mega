# Daleri Mega design

## Overview

Daleri Mega is a content-dense, fluid-width desktop template designed by Andreas Viklund in 2010. Its visual identity comes from a dark, subtly colored page background surrounding a white content panel, compact Verdana typography, blue links, gray separators, and several adjacent content and navigation columns.

The template is fluid within a desktop layout, but it is not responsive in the modern sense. It has no media queries, does not reflow columns at narrow widths, and maintains a minimum-width canvas.

## Page anatomy

```diagram
┌──────────────────────────────────────────────────────────────┐
│ Header                                                       │
│ Site title and tagline                         Skip links    │
├──────────────────────────────────────────────────────────────┤
│ White content panel                                          │
│ ┌────────┬────────┬────────┬────────┬──────────────────────┐ │
│ │ Menu 1 │ Menu 2 │ Menu 3 │ Menu 4 │ Introduction         │ │
│ └────────┴────────┴────────┴────────┴──────────────────────┘ │
│ ┌─────────────────┬────────────────────────────────────────┐ │
│ │ Sidebar (29%)   │ Main content (70%)                     │ │
│ │ ┌──────┬──────┐ │                                        │ │
│ │ │ Left │Right │ │ ┌──────────┬──────────┬──────────────┐ │ │
│ │ │ 48%  │ 48%  │ │ │ Trio 1   │ Trio 2   │ Trio 3       │ │ │
│ │ └──────┴──────┘ │ │ 31% + 2% │ 31% + 2% │ 33%          │ │ │
│ │                 │ └──────────┴──────────┴──────────────┘ │ │
│ └─────────────────┴────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────┘
┌──────────────────────────────────────────────────────────────┐
│ Footer: credits (left)                  sample links (right) │
└──────────────────────────────────────────────────────────────┘
```

The document contains four major regions:

1. `#top` contains the site title, tagline, and skip links.
2. `#wrap` is the bordered white panel containing all navigation and page content.
3. `#mainmenu` is a five-part horizontal navigation area: four equal definition-list menus and one wider introduction block.
4. `#footer` returns to the dark page background and splits credits from secondary links.

The main content appears before the sidebar in the document source. CSS floats the content right and the sidebar left to form the visual two-column layout.

## Width model

The stylesheet uses the browser's default `content-box` sizing model.

| Region                    | Declared sizing                                            | Result                                                |
|---------------------------|------------------------------------------------------------|-------------------------------------------------------|
| `#top`                    | `width: 90%`                                               | Centered fluid header                                 |
| `#wrap`                   | `width: 90%; min-width: 750px; padding: 1%; border: 1px`   | Centered fluid panel with a 750px minimum content box |
| `#mainmenu .nav`          | Four columns at `16%`, each with `0.5%` horizontal margins | About 68% in total                                    |
| `#mainmenu .introduction` | `31%` plus a `0.5%` left margin                            | Completes the menu row at about 99.5%                 |
| `#sidebar`                | `29%`                                                      | Left column                                           |
| `#content`                | `70%`                                                      | Right column, leaving roughly 1% separation           |
| `.left`, `.right`         | `48%` each                                                 | Paired subcolumns with about 4% space between them    |
| `.trio1`, `.trio2`        | `31%` width plus `2%` right padding                        | First two thirds of a three-column row                |
| `.trio3`                  | `33%`                                                      | Final third of a three-column row                     |
| `#footer`                 | `width: 90%`                                               | Centered fluid footer                                 |

Because the content panel's width and padding are percentages while its minimum width is in pixels, there are two natural sizing regimes:

- At approximately **834px and wider**, `#wrap` uses its fluid `90%` content width. Including horizontal padding and borders, its outside width is approximately `92% + 2px` of the viewport.
- Below approximately **834px**, the 750px minimum content width applies. Percentage padding and borders remain additional to that width.

The header and footer do not share the panel's minimum width, so they remain at 90% of the viewport even when the panel is held at its minimum size.

## Breakpoints and responsiveness

There are no authored CSS breakpoints. `daleri-mega.css` contains no `@media` rules.

The layout instead has behavior thresholds caused by `min-width`:

| Viewport width        | Behavior                                                                                         |
|-----------------------|--------------------------------------------------------------------------------------------------|
| About 834px and wider | Fully fluid desktop layout; all percentage columns scale with the viewport                       |
| About 768–833px       | Content panel remains at its minimum width while still fitting approximately within the viewport |
| Below about 768px     | Content panel overflows horizontally; menus and columns do not stack                             |

The page copy describes **800px and wider** as its supported range. This is desktop fluidity rather than adaptive responsiveness:

- Navigation does not collapse.
- Sidebar and content do not stack.
- Three-column content does not stack.
- Font sizes and spacing do not change by viewport.
- Nothing is conditionally hidden at narrow widths.
- `.hide` always applies `display: none`; it is not responsive behavior.

The document has no viewport metadata. Mobile browsers may therefore lay it out against a wider virtual viewport and scale the page down. The CSS itself provides no mobile-specific layout.

## Float-based layout

All columns use floats:

- The title floats left and skip links float right.
- Main-menu definition lists float left.
- `#sidebar` floats left and `#content` floats right.
- The trio blocks float left.
- Generic `.left` and `.right` classes create paired columns in the sidebar and footer.

Hidden horizontal rules with `.clear` clear these floats. They are visually suppressed with `visibility: hidden` but retain a 2px height.

## Visual language

### Color

| Role                            | Value                                                   |
|---------------------------------|---------------------------------------------------------|
| Page fallback background        | `#303030`                                               |
| Page background image           | `images/bodybg.gif`, repeated horizontally from the top |
| Content panel                   | `#fff`                                                  |
| Primary body text on panel      | `#555`                                                  |
| Primary text on dark background | `#eee`                                                  |
| Secondary header/footer text    | `#ccc` and `#ddd`                                       |
| Links in the content panel      | `#4d699d`                                               |
| Links on the dark background    | `#bacac8`                                               |
| Strong separators               | `#ccc`                                                  |
| Light menu borders/backgrounds  | `#e0e0e0`, `#eee`, `#f4f4f4`                            |

`bodybg.gif` is a 1×700px vertical color strip repeated across the x-axis. It transitions through charcoal and muted blue tones before ending at the `#303030` fallback color. Its one-pixel width is intentional.

### Typography

- Base stack: `Verdana, Arial, Tahoma, "Trebuchet MS", sans-serif`.
- Base size: `76%` of the browser default, historically about 12px when the default is 16px.
- Base line height: `1.4em`.
- Headings and emphasized introduction text use weight `700`.
- The site title is `2.4em`; its tagline is `1.3em`.
- Main content headings use compact sizing and `-1px` letter spacing.
- Text is left-aligned inside the template, while `body` uses centered text and child containers restore left alignment.

### Borders and interaction

- The white panel has a 1px `#555` border.
- Content and sidebar headings use 2px gray bottom rules.
- Menu rows use light 1px separators.
- Content links and dark-background links use dotted bottom borders rather than browser underlines.
- Hover states darken text and, for menu items, shift between light gray and white backgrounds.
- Sidebar menu anchors are block-level controls with compact padding and a full border.

## Background and imagery

The only image asset is `images/bodybg.gif`. It is decorative and applied through CSS. The rest of the visual design is rendered with colors, borders, text, and spacing; there are no content images, icons, or JavaScript-driven effects.

## Content density and intended use

The template is designed for information-rich sites. Its visual hierarchy prioritizes:

1. A broad overview in the five-part main menu.
2. Primary reading content in the wider right column.
3. Secondary navigation and notices in the narrower left sidebar.
4. Optional three-column summaries within the main content.
5. Credits and utility links in a low-emphasis footer.

Compact type and restrained spacing allow many links and sections to remain visible at once.
