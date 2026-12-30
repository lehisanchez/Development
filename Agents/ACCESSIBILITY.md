# Accessibility

Rules for agents building Ruby on Rails 8 web applications with Hotwire, Tailwind CSS 4 and `maquina-components`. They apply to any change in what people see or operate: views, components, forms, mailers, CSS, Stimulus controllers, and the responses Turbo renders.

The target is WCAG 2.2 level AA, and the rules cover the [A11Y Project checklist](https://www.a11yproject.com/checklist/). A change is finished when every rule that applies to the elements it adds or alters holds, and the checks in [Verify](#verify) pass for them.

Statements about library behavior were checked against `turbo-rails` 2.0.23 (Turbo 8.0.23) and `maquina-components` 0.8.3. If `Gemfile.lock` has a different version, confirm a statement in the gem's source before relying on it.

## App-wide setup

Later sections depend on these four pieces. Before changing any UI, check that the app has each one, and add those that are missing.

**Layout.** `lang` tells screen readers how to pronounce the page. The skip link lets keyboard users jump past the navigation. The empty `status` element announces changes that Turbo makes without loading a page.

```erb
<%# app/views/layouts/application.html.erb %>
<html lang="<%= I18n.locale %>">
  <head>
    <title><%= [ content_for(:title), "App name" ].compact_blank.join(" · ") %></title>
    <%# ... %>
  </head>
  <body>
    <a href="#main" data-turbo="false" class="sr-only focus:not-sr-only focus:fixed focus:top-2 focus:left-2 focus:z-50 focus:bg-background focus:px-4 focus:py-2 focus:text-foreground focus:underline"><%= t(".skip_link") %></a>
    <%# header and navigation %>
    <main id="main" tabindex="-1">
      <%= yield %>
    </main>
    <div id="status" role="status" class="sr-only"></div>
  </body>
</html>
```

**Focus after navigation.** Turbo Drive swaps the body, which leaves focus on `<body>`, and screen readers say nothing. Moving focus to the new page's heading announces it. By default Turbo also disables the submit button during a request, which loses the user's place when the same page comes back; `aria-disabled` blocks double submits without that.

```javascript
// app/javascript/application.js
import { Turbo } from "@hotwired/turbo-rails"
import "controllers"

Turbo.config.forms.submitter = "aria-disabled"

let visited = false
document.addEventListener("turbo:visit", () => { visited = true })
document.addEventListener("turbo:load", () => {
  if (!visited || document.activeElement !== document.body) return

  const heading = document.querySelector("main h1")
  if (!heading) return

  heading.tabIndex = -1
  heading.focus({ preventScroll: true })
})
```

**Focus on new content.** The error summary in [Forms](#forms) uses this controller.

```javascript
// app/javascript/controllers/focus_controller.js
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  connect() { this.focus() }

  focus() { this.element.focus() }
}
```

**Reduced motion.** `maquina-components` animates drawers, menus and toasts, and has no reduced-motion rules of its own.

```css
/* app/assets/tailwind/application.css */
@layer base {
  @media (prefers-reduced-motion: reduce) {
    *, ::before, ::after, ::backdrop {
      animation-duration: 0.01ms !important;
      animation-iteration-count: 1 !important;
      transition-duration: 0.01ms !important;
      scroll-behavior: auto !important;
    }
  }
}
```

## Page structure

- Set `content_for :title` in every view, naming the page or record: "Edit appointment", not "Edit".
- Give each page one `<h1>` that states its purpose, not the app's name. Nest headings without skipping a level. Preflight removes heading styles, so choose the level for the outline and set the size with utilities.
- Put content inside landmarks: `<header>`, `<nav>`, `<main>`, `<footer>`. When a page has several `<nav>` elements, give each an `aria-label`.
- Mark up any set of similar items as `<ul>`, `<ol>` or `<dl>`, including card grids. Preflight removes the bullets, and Safari then stops announcing the list, so add `role="list"` to an unstyled `<ul>` or `<ol>`.
- Keep the DOM in reading order. `order-*`, `flex-row-reverse` and grid placement move things on screen but not in the tab order.
- Keep ids unique, because labels and ARIA attributes point at them. In collections use `dom_id(record, :part)`, and pass `namespace:` to `form_with` when a form repeats on a page.
- Put recurring elements in the same place on every page, and related things close together, such as an error beside its field: someone using a screen magnifier sees only a small part of the page.

## Controls

- Use `link_to` for navigation and `button_to` or `<button type="button">` for actions. A `link_to` with `data-turbo-method` is still announced as a link, so use `button_to` for anything that isn't a GET.
- Make names specific enough to make sense in a list of links: "Edit Ann's appointment", not "Edit" on every row. Add the missing words in a `sr-only` span when the design has no room.
- Give icon-only controls an `aria-label`. `icon_for` accepts only `class`, `stroke_width` and `data`, so the name goes on the control, not on the icon.
- Put names and hints in visible text or `aria-label`. A `title:` tooltip never appears for touch or keyboard users; its one good use is naming an `<iframe>`.
- Underline links inside text. Preflight removes the underline, and color alone isn't enough.
- Open links in the same tab. If one has to open a new tab, say so in its text.
- Use `tabindex` only as `-1`, on elements that receive focus from code.
- Reach for a native element before writing a widget: `<details>`, `<dialog>`, `popover`, `<select>`. A custom widget needs the roles and keys of its [ARIA pattern](https://www.w3.org/WAI/ARIA/apg/patterns/).

### Dialogs

Use a native `<dialog>` opened with `showModal()`. It keeps focus inside, closes on Escape and returns focus to the button that opened it. Name it with `aria-labelledby`.

Give it an `id` and `data-turbo-permanent`. Without that attribute, a page refresh that morphs (from a broadcast, or a form that redirects back) hides an open dialog but leaves it modal, and nothing on the page can be clicked. Close it on `turbo:before-cache`, so that the Back button doesn't restore it open.

## Forms

Every field has a visible `<label>`; a placeholder isn't one. Hints and errors are tied to the field through `aria-describedby`:

```erb
<% invalid = f.object.errors.include?(:email) %>
<div data-form-part="group">
  <%= f.label :email, data: { component: "label" } %>
  <%= f.email_field :email, autocomplete: "email", data: { component: "input" },
        aria: { invalid: invalid, describedby: [ f.field_id(:email, :hint), (f.field_id(:email, :error) if invalid) ] } %>
  <p id="<%= f.field_id(:email, :hint) %>" data-form-part="description"><%= t(".email_hint") %></p>
  <% if invalid %>
    <p id="<%= f.field_id(:email, :error) %>" data-form-part="error"><%= f.object.errors[:email].to_sentence %></p>
  <% end %>
</div>
```

Above the fields, render a summary that takes focus and links to each invalid field:

```erb
<%# app/views/shared/_error_summary.html.erb %>
<%# locals: (form:) %>
<% if form.object.errors.any? %>
  <%= render "components/alert", variant: :destructive, id: "error_summary", role: "group", tabindex: -1,
        "aria-labelledby": "error_summary_title",
        data: { controller: "focus", action: "turbo:morph@document->focus#focus" } do %>
    <h2 id="error_summary_title" data-alert-part="title"><%= t("shared.error_summary.title") %></h2>
    <ul role="list">
      <% form.object.errors.each do |error| %>
        <li>
          <% if error.attribute == :base %>
            <%= error.full_message %>
          <% else %>
            <%= link_to error.full_message, "##{form.field_id(error.attribute)}", data: { turbo: false }, class: "underline" %>
          <% end %>
        </li>
      <% end %>
    </ul>
  <% end %>
<% end %>
```

- Move focus to the summary with the `focus` controller, not `autofocus`. In an app that sets `turbo_refreshes_with method: :morph`, Turbo also renders a 422 response by morphing, and `autofocus` then works for the first failed submit only. The `turbo:morph` action covers the later ones.
- Group radio buttons, checkboxes and multi-part values in a `<fieldset>` with a `<legend>`. No element has a radio group's plain id, so give the fieldset `id="<%= f.field_id(:plan) %>"` and `tabindex="-1"` for the summary link to reach.
- Set `autocomplete` on fields about the user: `name`, `email`, `tel`, `street-address`, `current-password`, `new-password`, `one-time-code`.
- Say that a field is required in its label as well as with `required: true`.
- If sessions expire, warn before it happens and let people extend them.

## Tables, images and media

- Use tables for data, not layout. Pass `caption:` to `simple_table`, or render `components/table/caption`. Column heads get `scope="col"` from the component; for a row's heading cell render `components/table/head` with `scope: "row"`.
- Pass `alt:` to every `image_tag`, because Rails adds nothing when it's missing. Describe what the image tells the reader, include any text it shows, and use `alt: ""` for decoration.
- Give charts, maps and diagrams a text equivalent on the page: the main point and the data, usually as a table.
- When people upload images that others will see, ask for alt text in the upload form and store it.
- Let people start audio and video themselves. Provide captions for video and a transcript for audio. Use the browser's `controls`; a custom player needs a pause button, `aria-pressed` on mute, and `<input type="range">` for volume. Background video needs a pause button too. Nothing may flash more than three times a second.

## maquina-components

The gem covers most roles and keyboard behavior. These are the parts it leaves to you:

| Component | What to add |
|---|---|
| `card/title`, `alert/title` | They render a `<div>`. Put a heading in the block: `render("components/card/title") { tag.h2(title) }`. |
| `empty_state`, `empty/title` | The title is always an `<h3>`. Where that skips a level, build it from the partials and pass `"aria-level": 2` to `empty/title`. |
| `alert` | It has `role="alert"`, which interrupts the user. Pass `role: nil` for content that is there when the page loads, or `role: "status"` for news that can wait. |
| `toast` | It disappears after 5 seconds, and only hovering pauses it. Show errors and anything with an action on the page, or set `duration: 0`. `toast_flash_messages` has no duration option; use `exclude: [ :alert ]` and render the alert yourself. |
| `dropdown_menu` | Name an icon-only trigger with `"aria-label":`. An `aria: { label: }` hash replaces the trigger's `aria-haspopup` and `aria-expanded`. |
| `combobox` | The trigger has no name. Pass it `id: f.field_id(:city)` and render `f.label :city`. Give the search input an `"aria-label"`. For a short list use `f.select`. |
| `date_picker` | The trigger's name is only the date. Pass `role: "group"` and `"aria-labelledby":` with the id of a visible label. Prefer `f.date_field` unless you need ranges or disabled dates. |
| `toggle_group` | Pass `"aria-label":` to the group, and `aria_label:` to icon-only items. |
| `drawer` | Set `aria_label:`. The header's close button has no name: pass `show_close: false` and render `components/drawer/close` with an `"aria-label"`. Tab can leave an open drawer, so use a `<dialog>` for anything that must be answered first. |
| `sidebar` | It renders an `<aside>`. Pass `role: "navigation"` and `"aria-label":` to `sidebar/content`. `sidebar/inset` renders `<main>`, so remove the layout's and move its `id` and `tabindex` there. |

Menu items and combobox options show keyboard focus only as an `accent` background, which with the gem's default palette is about 1.1:1 against the menu in light mode, and disappears in forced colors. Pass them `css_classes: "focus:outline-2 focus:outline-solid focus:-outline-offset-2 focus:outline-ring"`.

The gem's built-in labels, such as "Pagination" and "Toggle Sidebar", are mostly hard-coded in English.

## Hotwire

After every update, ask two questions: where is the focus now, and how would someone who can't see the change learn about it?

**In-page links.** Turbo treats a link to `#something` on the same page as a visit: it requests the page again and discards whatever the user typed. Put `data: { turbo: false }` on skip links, error summary links and tables of contents.

**Frames.** Replacing a frame removes the link or button that was just used, and its focus with it. Put `autofocus` on the element to continue from, which Turbo honors in frame responses. For inline editing, that is the first field in the edit view and the edit link in the show view:

```erb
<%= link_to t(".edit_name"), edit_person_path(@person), autofocus: turbo_frame_request? %>
```

`turbo_frame_request?` keeps the link from taking focus on a full page load. Use `autofocus` only in frame and stream responses.

**Streams.**

- Announce changes that happen away from the user's focus by adding a line to the response: `turbo_stream.update("status", t(".removed"))`. A live region has to exist before its text changes, so always update the layout's `status` element instead of inserting a new one.
- Turbo restores focus after a stream if the focused element had an `id` and the new content has the same one. Give controls inside replaced content stable ids.
- After removing the element that had focus, focus drops to `<body>`. Include a replacement in the same response with `autofocus`, such as the list's heading with `tabindex="-1"`.

**Broadcasts.** Updates from other people arrive while someone is reading or typing. Leave focus alone, and announce only what matters to them; a busy live region talks over everything else.

**Stimulus.** ARIA attributes that a controller sets are client-side state, so a morph resets them to the server's values without reconnecting the controller. Set `aria-expanded`, `aria-pressed` and similar in the same value-changed callback that updates the page. Where the state has to survive a morph, give the element an `id` and `data-turbo-permanent`. Bind keys to the element that uses them, not to the window, and leave Space alone outside controls because it scrolls the page.

## Tailwind and CSS

- **Focus.** Every control shows a visible `focus-visible` style. Apart from the menu items noted above, the gem's components have one. When you replace an outline, use `outline-hidden`, which still shows in Windows High Contrast; `outline-none` removes it there too.
- **Hiding.** `hidden`, `invisible` and the `inert` attribute take content out of the tab order. `opacity-0`, `sr-only` and off-screen transforms don't, so closed menus and panels need one of the first three. A control that appears on hover also needs `focus-visible:` and `pointer-coarse:` counterparts.
- **Zoom and reflow.** Text must survive 200% zoom, and pages must work at 320px wide without sideways scrolling. Use `min-h-*` instead of `h-*` around text, and rem-based sizes instead of pixels. Wide tables may scroll inside their container. Leave the viewport tag without `maximum-scale` or `user-scalable`, and the PWA manifest without `orientation`.
- **Targets.** Clickable areas are at least 24×24px, with space between them. The gem's `sm` buttons are 32px high; for main actions on touch screens aim for 44px with `pointer-coarse:min-h-11`.
- **Motion.** Keep animation short. The reduced-motion rule above covers CSS; check `matchMedia("(prefers-reduced-motion: reduce)")` before animating from JavaScript.
- **Forced colors.** Backgrounds and shadows disappear in high contrast modes. Give anything outlined only by those a border, `border-transparent` if it shouldn't normally show.
- **Alignment.** Set running text with `text-start`, not centered or justified.

### Color contrast

Text needs 4.5:1 against its background, or 3:1 from 24px (or 18.66px bold). Icons, field borders and focus rings need 3:1. `::selection` text needs the text ratios. Text over an image needs a solid or dark overlay behind it.

The default palette that the `maquina-components` installer writes to `app/assets/tailwind/application.css` falls short for these pairs. A row applies while the app still has the default values:

| Pair | Light | Dark | Needs | Passes with |
|---|---|---|---|---|
| `primary-foreground` on `primary` (primary buttons; `sidebar-primary` has the same values) | 3.41 | 6.94 | 4.5 | light `primary` lightness ≤ 0.56 |
| `primary` as text on `background` | 3.75 | 6.93 | 4.5 | light `primary` lightness ≤ 0.59 |
| `muted-foreground` on `muted` or `secondary` | 4.34 | 5.83 | 4.5 | light `muted-foreground` lightness ≤ 0.545 |
| `muted-foreground` on `accent` | 4.34 | 4.01 | 4.5 | the same, and dark ≥ 0.74 |
| `input` border on `card` | 1.26 | 1.57 | 3 | light lightness ≤ 0.665, dark alpha ≥ 33% |
| `ring` on `card` | 3.75 | 2.26 | 3 | dark lightness ≥ 0.525, or ≥ 0.565 to pass on `popover` too |

The gem also draws the focus ring of text fields at half strength (2.14 light on `background`); setting `--focus-ring-color: var(--ring)` in `:root` makes it full strength.

The fix for these belongs in the light and `.dark` color tokens and changes the app's look, so raise it with the user instead of overriding colors in a view. Until a token is fixed, put `muted-foreground` text only on `background` or `card`, and use `foreground` with an underline for links.

## Content

- Write for a reading level of about 8th grade, in literal language without idioms.
- Pair color with text, an icon or a pattern wherever it carries meaning, such as errors, status badges and chart series.
- Refer to things by name: "Select **Save**", not "the button on the right" or "the green one".
- Set `lang:` on text in another language than the page's.
- Give `app/views/layouts/mailer.html.erb` a `lang` too, and emails the same headings, alt text and link names as pages.

## Verify

Test behavior that a later change could break without anyone noticing: where focus goes, and what a control is called. For example, in system tests:

```ruby
test "a failed submit moves focus to the error summary every time" do
  visit new_appointment_path

  2.times do
    click_button "Save" # with input the browser accepts and the server rejects
    assert_selector "#error_summary:focus"
  end
end

test "row actions are named" do
  visit appointments_path

  assert_equal "Actions for Ann", find("#actions_menu button").native.accessible_name
end
```

Then check the page you changed in a browser, scripted or by hand:

1. **Keyboard:** Tab through it and use every control. Focus stays visible, follows the layout, never lands on something hidden, and is somewhere sensible after each action.
2. **Narrow and zoomed:** at 320px wide, `document.documentElement.scrollWidth` is no larger than `window.innerWidth`. At 200% zoom, no text is cut off.
3. **Modes:** look at it in light, dark, forced colors and reduced motion. In a system test on Chrome, `page.driver.browser.execute_cdp("Emulation.setEmulatedMedia", features: [ { name: "forced-colors", value: "active" } ])` switches modes, and `Emulation.setDeviceMetricsOverride` sets the width.
4. **Contrast:** calculate the ratio of each new color pair from its token values, blending transparent colors with their background first. Don't judge it by eye.

None of this shows how a screen reader reads the page. For new interaction patterns, a person should try VoiceOver or NVDA; when you report the work, say whether that has been done.
