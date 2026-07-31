---
name: customize-template
description: Implement or customize PSD/design-based pages in an existing HTML, SCSS, and JavaScript website template. Use when building a homepage or inner page from a PSD, visual design, or supplied image while enforcing the project's file split, layout, semantics, responsive behavior, Swiper, and non-Base64 asset rules.
---

# Customize Template

## Overview

Turn supplied PSDs or designs into maintainable template pages while preserving the site's existing structure and conventions. Treat the existing project as the source of truth when it conflicts with this skill; flag material conflicts before implementing.

## Inspect Before Editing

1. Identify the page type and its existing HTML, SCSS, CSS, and JavaScript entry points.
2. Read `style.css` and `style.scss`; inspect `:root` and reuse its variables without adding, deleting, or changing them.
3. Before adding JavaScript, read `style.js`, `home.js`, and `page.js` (and the page script when one exists). Extend compatible behavior; avoid duplicate handlers and conflicts.
4. Inspect the existing build conventions. Edit SCSS only; do not hand-edit generated CSS.
5. Read the design with the supplied PSD tooling without requesting, emitting, or retaining layer-image encodings or Base64. Inspect image metadata normally. Use supplied images when available; Export required raster slices as WebP at 90 quality where practical. Use existing iconfont for icons, and do not generate new icon assets unless explicitly requested. Avoid using the `<i>` tag in the page as much as possible; use the `<em>` tag for icons instead.

## Resolve Design Ambiguities

Use a `1920px` maximum page canvas and this exact, single-purpose `.l-wrap` rule unless the existing project or the user explicitly specifies a different value:

```scss
.l-wrap {
  width: 100%;
  max-width: 1920px;
  padding: 0 50px;
  margin: 0 auto;
}

@media (max-width: 1024px) {
  .l-wrap { padding: 0 15px; }
}
```

If requirements specify both `1920px` and another maximum width, stop and ask which one governs rather than silently mixing values.

## Build the Page

### Structure and naming

- Use `section > .l-wrap` for every non-banner module. Let `.l-wrap` handle only the shared page width, padding, and centering.
- Do not use the `button` tag to achieve click interactions.
- Do not use inline styles or custom `data-*` attributes or `arial-*` attributes. Prefer Flexbox for main layout.
- Use only lowercase hyphenated class names—never underscores. Prefix all page classes with the page name: `home-*` for homepage blocks; otherwise use `xxx-module1`, `xxx-module2`, and so on.
- Avoid redundant same-class wrappers. Scope styles through the outer page/module class instead of isolated utility-like selectors.
- Do not set fixed heights.

### Semantics

- For inner pages, count only content modules: exclude header, footer, and banner.
- Add no more than one heading per content module, and only when it is that module's primary title. Use no headings for supporting text.
- Make heading levels non-increasing from `h2` through `h5`; do not return to `h2`–`h4` after `h5`. With many modules, repeat `h4` or `h5` as needed.

### Styles and spacing

- Put shared styles in the project's `style` files, homepage styles in `home`, and inner-page styles in `page`; follow the same split for JavaScript.
- Reuse `:root` variables wherever applicable. Extract genuine shared component styles to avoid duplication.
- Prefer percentage-based widths when setting content widths; use fixed widths only when the design or component behavior requires them.
- Determine whether every module uses a background color or image before styling it. For adjacent modules with the same color, keep visual separation without doubled vertical padding—usually remove the next module's top padding. For different backgrounds, preserve reasonable padding on both sides. Keep equivalent modules visually consistent.
- Set base and responsive typography to at least `16px`; verify `1440`, `1280`, `1024`, `768`, and `500` widths. Allow text to wrap naturally and prevent image overflow.

### Interactive behavior

- Check whether the design calls for a carousel or horizontal sliding list. Use the project's Swiper implementation when it does, with responsive `slidesPerView` settings.
- When a Swiper uses pagination, apply `padding-bottom: 40px` to the Swiper container—not the pagination element.
- For homepage animation, inspect the scripts already loaded (such as AOS or WOW) and use an available library without loading it again. Keep motion optional and unobtrusive.

## Review Before Delivery

1. Compare every module against the design, then simplify selectors, remove duplication, and tune spacing and responsive behavior.
2. Verify no generated CSS was edited, `:root` was untouched, and no inline styles, custom `data-*`, `arial-*`, underscores, fixed heights, or headings used for non-primary text remain.
3. Verify all non-banner sections begin with `.l-wrap`, class prefixes and file placement are correct, and JavaScript does not conflict with the existing shared, homepage, or inner-page scripts.
4. Verify backgrounds, padding transitions, headings, Flexbox behavior, mobile wrapping, font sizes, Swiper, and animations against the rules above.
5. Perform final visual validation using Playwright, without generating or including image encodings/Base64 data.
