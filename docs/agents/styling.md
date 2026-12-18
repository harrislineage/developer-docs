---
title: "WikiTree Styling"
description: "User interface styling, typography, layout, forms, buttons, navigation, and visual conventions for WikiTree applications."
audience: "AI coding agents"
---

> **Documentation Index**
>
> Retrieve the [documentation index](README.md) to identify additional documentation relevant to the current task.

# WikiTree Styling

## WikiTree Style Guide

The [WikiTree Style Guide](https://www.wikitree.com/css/guide/) is the authoritative reference for WikiTree user interface design and component usage.

When creating or modifying a user interface, retrieve and review the relevant Style Guide sections and their HTML examples before implementation.

Reuse the demonstrated components, markup, CSS classes, and visual conventions. Do not merely load the WikiTree stylesheets and then create an independent visual design.

## CSS Framework

WikiTree uses Bootstrap 5.3 with additional WikiTree-specific stylesheets.

Use existing Bootstrap and WikiTree CSS classes where appropriate rather than recreating equivalent styles.

## WikiTree Stylesheets

WikiTree stylesheets are available under:

`https://www.wikitree.com/css/`

The following stylesheets provide shared styling for WikiTree interfaces.

| Stylesheet | Purpose |
| --- | --- |
| `wt-stylesheet.css` | General WikiTree styling |
| `wt-fonts.css` | Typography and font styling |
| `wt-forms.css` | Form controls and layouts |
| `wt-buttons.css` | Buttons and associated styles |
| `wt-links.css` | Links and link states |
| `wt-icons.css` | Icons |
| `wt-navigation.css` | Navigation components |
| `wt-header.css` | Header components |
| `wt-footer.css` | Footer components |
| `wt-components.css` | Shared interface components |
| `wt-content.css` | Content presentation |
| `wt-tree.css` | Genealogical tree components |
| `wt-avatars.css` | Profile avatars |
| `wt-privacy.css` | Privacy-related styling |

Retrieve the relevant stylesheet definitions before using WikiTree-specific classes.

Do not invent WikiTree CSS classes or assume that a class exists based on its name.

## Typography

Use Roboto as the primary interface font.

Roboto Mono is the secondary monospace font, available through the `mono` class.

Use small Roboto Mono text where appropriate for dates and numeric information.

```html
<span class="mono"><small>21 Apr 1926</small></span>
```

Use the `small` element for fine print rather than as the default presentation for genealogical dates.

### Headings

Use a single H1 for the page title.

| Heading | Capitalization |
| --- | --- |
| H1 | Headline Case |
| H2 | Headline Case |
| H3 and below | Sentence case |

The `h6.cat` element is reserved for category headings. Do not use it as a general-purpose section heading or field label.

### Links

Use the established WikiTree link colors.

| State | Color |
| --- | --- |
| Unvisited | `#008000` |
| Visited | `#800080` |

Prefer the existing link styles rather than explicitly assigning these colors to individual elements.

## Layout

Use the Bootstrap 12-column responsive grid.

Use the `lg` breakpoint (992px) as the preferred breakpoint for transitioning between stacked and multi-column layouts where appropriate.

Example:

```html
<div class="container">
    <div class="row">
        <div class="col-12 col-lg-8">
            Main content
        </div>
        <div class="col-12 col-lg-4">
            Supporting content
        </div>
    </div>
</div>
```

Use Bootstrap spacing and alignment utilities rather than introducing unnecessary custom CSS.

Account for smaller screens when presenting genealogical charts, tables, forms, and application controls.

## Forms

Use Bootstrap form controls with WikiTree form styling.

Use the established Bootstrap classes for labels, text inputs, select controls, checkboxes, and radio buttons.

Use `mb-4` for spacing between form groups and `mt-3` where appropriate for spacing before submission controls.

Example:

```html
<div class="mb-4">
    <label for="wikiTreeId" class="form-label">WikiTree ID</label>
    <input type="text" class="form-control" id="wikiTreeId" name="wikiTreeId">
</div>
```

## Buttons

WikiTree distinguishes between primary buttons, secondary buttons, and utility links.

| Control | Usage |
| --- | --- |
| Primary button | Form submission. |
| Secondary button | Secondary forms, application actions, and functions. |
| Utility link | Smaller supporting actions. |

Do not use primary buttons simply to emphasize unrelated application actions.

Use lowercase text for utility action links.

Example:

```html
<button type="submit" class="btn btn-primary">Search</button>
<button type="button" class="btn btn-secondary">Reset</button>
```

## Navigation

Use existing Bootstrap and WikiTree navigation components where appropriate.

Use tabs for related views or sections rather than introducing a separate navigation system for each feature.

## Icons and Images

Reuse existing WikiTree icons and image assets where suitable.

## Custom Styles

Prefer existing CSS classes and variables over duplicated style definitions.

Do not redefine established WikiTree colors, typography, buttons, links, form controls, or navigation components when existing styles provide the required presentation.

Introduce custom styles only when the existing framework does not provide the required presentation, such as specialized genealogical charts and visualizations.

Custom styles must remain visually consistent with the WikiTree Style Guide.

Scope custom styles to the relevant application or component.

Do not modify shared WikiTree stylesheets to implement functionality specific to an individual application.