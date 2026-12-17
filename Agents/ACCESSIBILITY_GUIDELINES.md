# Accessibility (a11y) Requirements
 
Source: [The A11Y Project Checklist](https://www.a11yproject.com/checklist/), which maps to WCAG. Target: **WCAG 2.2 Level AA**.
 
## When to apply this document
 
Apply these rules to **any** task that creates or changes user-facing UI, markup, styles, content, or media. Accessibility is a default requirement, not an opt-in feature. Do not wait to be asked.
 
### Trigger words
 
If a prompt contains any of these words or close variants, read this file and follow it.
 
**Explicit accessibility terms**
accessibility, accessible, a11y, WCAG, ADA, Section 508, EN 301 549, AODA, VPAT, ACR, screen reader, NVDA, JAWS, VoiceOver, TalkBack, Narrator, assistive technology, AT, ARIA, aria-*, role, alt text, alternative text, contrast, color contrast, keyboard navigation, keyboard accessible, focus, focus trap, focus ring, focus order, tab order, tabindex, skip link, landmark, semantic HTML, reduced motion, prefers-reduced-motion, high contrast, forced colors, zoom, reflow, captions, subtitles, transcript, audio description, inclusive, disability, blind, low vision, deaf, hard of hearing, motor impairment, cognitive, dyslexia, seizure, vestibular, lighthouse audit, axe, pa11y, WAVE
 
**UI build terms (apply rules even without explicit a11y mention)**
component, page, screen, view, layout, template, UI, frontend, front-end, HTML, JSX, TSX, Vue, Svelte, Angular, React, CSS, Tailwind, styling, theme, design system, dark mode, color palette, button, link, nav, navbar, menu, dropdown, select, combobox, autocomplete, modal, dialog, drawer, popover, tooltip, toast, alert, notification, banner, tabs, accordion, carousel, slider, toggle, switch, checkbox, radio, form, input, field, validation, error message, login, signup, checkout, table, data grid, list, card, icon, icon button, image, hero, video, audio, player, animation, transition, chart, graph, map, infographic, landing page, email template, mobile, responsive, touch, gesture
 
## Core principles
 
1. **Native HTML first.** Use the correct semantic element before reaching for ARIA. No ARIA is better than wrong ARIA.
2. **Everything works with a keyboard alone.**
3. **Never use color as the only signal.**
4. **Every non-text element has a text alternative.**
5. **Respect user settings:** zoom, text size, orientation, reduced motion, forced colors.
 
## Requirements by area
 
### Content
- Use plain language. Avoid idioms and complex metaphors. (SC 3.1.5)
- Make `button`, `a`, and `label` text unique and descriptive. No "Click here" or "Read more" without context. (SC 1.3.1, 2.4.4)
- Left-align LTR text; right-align RTL text. Avoid justified text. (SC 1.4.8)
 
### Global code
- Produce valid HTML. No duplicate IDs. (SC 4.1.1)
- Set `lang` on `<html>`; use `lang` on inline passages in another language. (SC 3.1.1, 3.1.2)
- Give every page/route a unique, descriptive `<title>`. Update it on SPA route change. (SC 2.4.2)
- Never disable zoom. Do not use `user-scalable=no` or `maximum-scale=1`. (SC 1.4.4)
- Use landmarks: `<header>`, `<nav>`, `<main>` (one), `<aside>`, `<footer>`. (SC 1.3.1, 4.1.2)
- Only use `tabindex="0"` or `tabindex="-1"`. Never positive values. (SC 2.4.3)
- Avoid `autofocus`. (SC 2.4.3)
- Let users extend or disable session timeouts; warn before expiry. (SC 2.2.1)
- Do not put essential information in `title` attribute tooltips. (SC 4.1.2)
 
### Keyboard
- All interactive elements are reachable and operable by keyboard. (SC 2.1.1)
- No keyboard traps. Modals trap focus intentionally but close on `Esc` and return focus to the trigger. (SC 2.1.2)
- Visible focus style on every focusable element. Never `outline: none` without a replacement. Prefer `:focus-visible`. (SC 2.4.7)
- Focus order matches visual order. Don't reorder visually with CSS in ways that break DOM order. (SC 1.3.2, 2.4.3)
- Hidden content is not focusable (`display:none`, `hidden`, or `inert`). (SC 2.4.3)
- Focused elements are not obscured by sticky headers/footers. (SC 2.4.11)
- Follow [ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/) key patterns for custom widgets (arrow keys in tabs, menus, listboxes, etc.).
 
### Images and icons
- Every `<img>` has an `alt` attribute. (SC 1.1.1)
- Decorative images: `alt=""`. Decorative inline SVG: `aria-hidden="true"`.
- Informative images: describe purpose, not appearance. Include any text shown in the image.
- Complex images (charts, graphs, maps): provide a full text alternative or data table nearby.
- Icon-only buttons/links need an accessible name (`aria-label` or visually hidden text).
 
### Headings
- Use headings to introduce sections. (SC 2.4.6, 1.3.1)
- One `<h1>` per page.
- Logical order; don't skip levels (h2 → h4). Choose level by structure, style with CSS.
 
### Lists
- Use `<ul>`, `<ol>`, `<dl>` for list content. (SC 1.3.1)
 
### Controls (links and buttons)
- Links navigate: `<a href="...">`. Buttons act: `<button type="button">`. Never `<div onclick>`. (SC 1.3.1, 4.1.2)
- Links are distinguishable by more than color (e.g., underline). (SC 1.4.1)
- Provide a skip link ("Skip to main content") as the first focusable element, visible on focus. (SC 2.4.1)
- Indicate links that open a new tab/window (text or visually hidden text). (Technique G201)
- Toggle buttons use `aria-pressed`; disclosure buttons use `aria-expanded` and `aria-controls`.
 
### Tables
- Use `<table>` for tabular data only, never layout. (SC 1.3.1)
- Use `<th>` with `scope="col"` or `scope="row"`.
- Use `<caption>` to title the table.
 
### Forms
- Every input has a programmatically associated `<label>` (`for`/`id` or wrapping). Placeholder is not a label. (SC 1.3.1, 3.3.2, 4.1.2)
- Group related inputs (radio sets, address blocks) with `<fieldset>` + `<legend>`. (SC 1.3.1)
- Use `autocomplete` tokens for personal data (`email`, `name`, `tel`, `street-address`, etc.). (SC 1.3.5)
- On submit failure, show an error summary above the form linking to each invalid field, and move focus to it. (SC 3.3.1)
- Link each error to its field with `aria-describedby`; set `aria-invalid="true"`. (SC 3.3.1)
- Error text explains how to fix the problem. (SC 3.3.3)
- Never signal error/warning/success by color alone — add text and/or icon. (SC 1.4.1)
- Mark required fields in text and with `required`/`aria-required`.
- Announce async status (saved, loading, results count) via a live region (`role="status"` / `aria-live="polite"`). (SC 4.1.3)
- Don't require re-entering info already given in the same flow. (SC 3.3.7)
- Don't require cognitive tests (e.g., puzzles, memorizing) for login without an alternative; allow paste and password managers. (SC 3.3.8)
 
### Media
- No autoplay with sound. If anything autoplays, provide pause/stop. (SC 1.4.2, 2.2.2)
- Use real, labeled controls for media players. (SC 1.3.1, 4.1.2)
- Media is pausable by keyboard, including `Space`. (SC 2.1.1)
- Video: captions for all speech and meaningful sound. (SC 1.2.2) Audio description for essential visual info. (SC 1.2.5)
- Audio: provide a transcript. (SC 1.2.1)
- No content flashing more than 3 times per second. (SC 2.3.1)
 
### Appearance and layout
- Works at 200% text size without loss of content or function. (SC 1.4.4)
- Reflows at 320 CSS px width without horizontal scrolling (except data tables, maps, etc.). (SC 1.4.10)
- Supports user text spacing overrides without clipping. (SC 1.4.12)
- Test in Windows High Contrast / `forced-colors: active` and inverted colors. Don't rely on background images for meaning.
- Keep related items grouped so proximity survives zoom. (SC 1.3.3)
- Instructions never rely solely on shape, position, color, or sound ("click the green button on the right"). (SC 1.3.3)
- Consistent navigation and component identification across pages. (SC 3.2.3, 3.2.4)
- Content shown on hover/focus is dismissible (`Esc`), hoverable, and persistent. (SC 1.4.13)
 
### Animation and motion
- Keep animations subtle; avoid flashing. (SC 2.3.1)
- Provide a pause control for background video and any motion lasting > 5 s. (SC 2.2.2)
- Respect `prefers-reduced-motion`: disable or reduce non-essential motion, parallax, and auto-scrolling. (SC 2.3.3)
 
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```
 
### Color contrast
| Element | Minimum ratio | SC |
|---|---|---|
| Normal text | 4.5:1 | 1.4.3 |
| Large text (≥ 24px, or ≥ 18.66px bold) | 3:1 | 1.4.3 |
| Icons and meaningful graphics | 3:1 | 1.4.11 |
| Input borders, focus indicators, UI component boundaries | 3:1 | 1.4.11 |
 
- Text over images/video must stay legible (use overlays or solid backgrounds).
- Check custom `::selection` colors.
- Check every theme (light, dark, high contrast) and every state (hover, focus, disabled is exempt but should still be readable).
 
### Mobile and touch
- Don't lock orientation. (SC 1.3.4)
- No horizontal scrolling for normal content. (SC 1.4.10)
- Touch targets at least 24×24 CSS px (AA, SC 2.5.8); aim for 44×44 (SC 2.5.5).
- Leave enough spacing between interactive items.
- Every gesture (swipe, pinch, drag) has a single-pointer alternative. (SC 2.5.1, 2.5.7)
 
## ARIA rules
- Don't add ARIA when a native element does the job.
- Don't change native semantics (e.g., `<h2 role="button">`).
- All interactive ARIA roles must be keyboard operable.
- Don't use `role="presentation"` or `aria-hidden="true"` on focusable elements.
- Every interactive element has an accessible name.
- Keep `aria-*` state attributes in sync with UI state.
 
## Common patterns (quick reference)
 
| Pattern | Requirements |
|---|---|
| Modal dialog | `<dialog>` or `role="dialog"` + `aria-modal="true"` + `aria-labelledby`; move focus in on open; trap focus; `Esc` closes; restore focus to trigger. |
| Dropdown menu / disclosure | `<button aria-expanded>`; `Esc` closes and returns focus. |
| Tabs | `role="tablist"/"tab"/"tabpanel"`, `aria-selected`, arrow-key navigation. |
| Toast / alert | `role="status"` (polite) or `role="alert"` (urgent); don't auto-dismiss critical messages too fast. |
| Carousel | Pause control, labeled prev/next buttons, no autoplay under reduced motion. |
| Icon button | `<button aria-label="Close">` with `aria-hidden` icon. |
| Loading state | `aria-busy` on region and/or live region announcement. |
| SPA navigation | Update `<title>`, move focus to new page heading or `<main>`, announce route change. |
 
## Agent workflow
 
1. **Before coding:** identify which sections above apply to the task.
2. **While coding:** use semantic HTML, label everything, wire keyboard support, meet contrast.
3. **After coding — verify:**
   - Tab through the entire UI. Check order, visibility of focus, no traps.
   - Run automated checks where available (axe-core, `eslint-plugin-jsx-a11y`, Lighthouse, pa11y). Automated tools catch only part of the issues; also review manually.
   - Check zoom at 200% and width at 320px.
   - Check with `prefers-reduced-motion` and forced colors.
4. **Report:** in the summary, state any accessibility gaps you could not resolve and why. Never silently ship a known a11y defect.
 
## Definition of done (checklist)
- [ ] Semantic elements and landmarks used; valid HTML
- [ ] `lang` and unique `<title>` set
- [ ] All functionality keyboard operable; visible focus; logical order
- [ ] All images/icons have correct alt or accessible names
- [ ] Headings logical, one `<h1>`
- [ ] Forms labeled, grouped, with accessible errors
- [ ] Contrast meets 4.5:1 / 3:1
- [ ] Color never the sole signal
- [ ] Works at 200% zoom and 320px width
- [ ] Reduced motion respected; no autoplay; no flashing
- [ ] Media has captions/transcripts
- [ ] Touch targets ≥ 24×24px
- [ ] Automated a11y checks pass
 
