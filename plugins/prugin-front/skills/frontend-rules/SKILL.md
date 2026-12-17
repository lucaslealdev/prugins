---
name: frontend-rules
description: Front-end design and interaction rules. Use whenever generating or editing a web page, landing page, dashboard, admin panel, web system UI, or standalone HTML artifact. Covers motion budget and reduced motion, light focus styles, buttons and toggles, menus, modals, lists, toasts, skeleton loading, form errors, selection, disabled states, destructive actions, empty states, scroll restoration and line length. A demo of every rule is in demo.html next to this file.
---

# Front-end Design Rules

Read this file before generating any web page, dashboard, panel, system UI, or HTML artifact.

## How to apply

- **Apply what fits.** A rule is mandatory when its component or situation exists on the page (no modal → no need to invent one for "stage the focus"). Do not decorate a page with motion it does not call for.
- **Default stack:** plain CSS + vanilla JS, no animation libraries, for standalone HTML. In an existing project, follow the stack it already uses.
- **Durations and easings below are defaults.** Adjust them to the context, but do not drift far without a reason.
- **Reduced motion is mandatory** (see section 0).

---

## 0. Foundations

### Motion budget by frequency of use
The more often something is used, the less it should animate (or the faster).

| Tier | Examples | Motion |
|---|---|---|
| Constant | buttons, toggles, tabs, menus, dropdowns, list rows | 100–200ms, no bounce, subtle |
| Occasional | modals, toasts, drawers, detail expansion, drag & drop | 200–300ms, no bounce, richer choreography allowed |
| Rare | onboarding, first-run, empty-state illustration, final success, celebratory moments | up to ~500ms, bounce/overshoot allowed |

- **No bounce on everyday UI.** Confirm dialogs never jiggle. Save bounce/overshoot for the rare tier.
- **Make exits shorter than entrances.** Exit ≈ 40–50% of the entrance (e.g. enter 250ms, exit 100–120ms). Nobody wants to watch something leave.
- Suggested easings: enter `cubic-bezier(0.16, 1, 0.3, 1)`; exit `cubic-bezier(0.2, 0.8, 0.3, 1)` (never a plain ease-in: it lingers on screen before dropping, so the exit feels slower than it is); overshoot (rare tier only) `cubic-bezier(0.34, 1.56, 0.64, 1)`.
- Animate only `transform`, `opacity`, `clip-path`, `filter`. Avoid animating layout properties when `transform` or grid-template tricks can do it.

### Reduced motion (mandatory)
Every animation must respect `prefers-reduced-motion: reduce`. Replace movement, stretch, tilt, parallax, and magnetic effects with an instant change or a short (≤120ms) opacity fade. Keep state changes visible even with no motion.

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; }
}
```
Magnetic/pointer-following effects must be disabled in JS too (check `matchMedia`).

### Focus indication (keep it light)
- **No heavy focus outlines.** Never use thick (2px+), saturated, or full-accent outlines/rings. Focus must stay visible but quiet: a thin translucent ring (e.g. `outline: 2px solid` at ~30% accent opacity with `outline-offset: 1px`, or a soft `box-shadow: 0 0 0 3px` at ~20% opacity) or a subtle background tint.
- Use `:focus-visible` only, so mouse clicks show nothing.
- **Never move focus programmatically to the first item of a dropdown/menu/popover on a mouse or touch open.** It highlights an option for no reason. Focus the container (`tabindex="-1"`, no outline) and let arrow keys move focus. Only focus the first item when opened by keyboard.
- Items inside menus and lists show focus with a background tint, not an outline box.

### Laws that guide layout
- **Fitts's law:** a big close/target button placed near where the user's attention already is beats a tiny "X" far away. Give close/confirm targets generous hit areas (≥ 44×44px on touch).
- **Hick's law:** every extra choice slows people down. Keep menus short and tidy; group or hide secondary options.

---

## 1. Controls and micro-interactions

- **Toggle squash:** the knob stretches along its travel while sliding, then returns to round at rest.
- **Hold to confirm:** for destructive actions, the button fills while held; releasing early drains the fill back out. This is the default for destructive actions and replaces confirm dialogs.
- **Magnetic button (use sparingly, primary CTAs only):** the button leans a few px toward the cursor; the label inside leans further (roughly 1.5–2× the button's offset). Max offset ≈ 6–8px. Disable on touch and with reduced motion.
- **Tap pill glide:** in a pill/segmented selector, when moving to another option the leading edge of the highlight moves first and the trailing edge catches up slightly later (stretchy glide, not a plain slide).
- **Button to progress:** the button itself becomes the loading/upload bar, and returns to a normal button when finished. Do not spawn a separate spinner/bar.
- **Search expand:** clicking the search icon unrolls the input out of the icon in a sliding motion (width/clip-path), with focus moved into the input.
- **Liquid icon:** icons with active/inactive states fill internally like liquid being poured (animated mask/clip-path fill), instead of swapping colors instantly.
- **Crossfade icons:** when an icon changes (play→pause, menu→close), cross-fade with a slight blur (~2–4px) instead of a hard swap.
- **Pulse to confirm:** pulse the button once to confirm success so the user feels it (a single soft scale/ring pulse, not a loop).

## 2. Containers, overlays and lists

- **Origin-aware menu:** menus, popovers and dropdowns grow from the element the user clicked (set `transform-origin` to the trigger), never from a random direction.
- **Stage the focus:** when a modal opens, dim and blur the content beneath (backdrop dim + `backdrop-filter: blur`) so focus goes to the modal.
- **Expand the same element:** to show details, grow the clicked element in place instead of swapping it for another, so the eye never loses it.
- **Follow-through:** when a card slides in, the container moves first and its content catches up slightly later (a small stagger/delay of 30–60ms), as if separate objects in a box.
- **Drag lift:** on drag start the card grows slightly (~1.03×) and tilts a little (1–2°), its shadow grows, and the other items in the list part around it to open a slot.
- **Delete collapse:** a deleted row folds/collapses (height → 0 with fade) and the list closes the gap smoothly. Never let the list jump.
- **Avatar fan-out:** stacked avatars spread apart with animation when hover starts, and return when it ends.
- **Toast stack:** notifications pile up compactly; on click/hover the stack spreads apart to show all of them.
- **Reveal with masks:** fades are fine, but for real entrances prefer a wipe (`clip-path` / mask reveal).
- **Skeleton handoff:** the shimmer itself reveals the real content (the loading gradient sweeps away to uncover it). No hard swap from skeleton to content.

## 3. Feedback, states and content

### Errors and validation
- **Easy error fixing:** error messages must explain the fix: "Enter a valid e-mail, like name@example.com" instead of "Invalid email". Say what is wrong and how to fix it, next to the field.

### Selection and disabled states
- **Obvious selection:** selected state must never rely on color alone. Use a checkmark plus a border (or equivalent shape/weight change).
- **Explain disabled:** when a disabled button is clicked, tell the user why through a toast, tooltip, or inline label. Use `aria-disabled` (not the native `disabled` attribute) when the click must still be caught, and keep the reason available to screen readers.

### Destructive actions
- **Hold to confirm first** (see section 1). When a dialog is truly needed (e.g. to explain consequences):
  - **Separate destructive:** the destructive/confirm button is visually distinct (danger color), and sits on the right; the cancel button sits at the far left of the card. Leave a large gap between them so a mis-tap is unlikely.
  - Prefer reversible actions with an "Undo" toast over a dialog when the action can be undone.

### Empty states
- **Empty teaches:** an empty state teaches what to do next (clear message + primary action), never just "No results".
- **Not-searched ≠ no results:** a screen where the user has not searched yet is different from a search with zero results.
  - *Not searched yet:* teach how to search and filter (examples, suggested filters, recent items).
  - *Zero results:* say what was searched, suggest loosening filters or alternate terms, offer a clear-filters action.

### Navigation and reading
- **Preserve scroll position:** going back (list → detail → back, tab switches, closing a drawer) returns to the exact position the user left, including list scroll, filters and expanded state. For SPAs, store and restore scroll per route.
- **Short lines:** for long text, prefer short lines and more height: about 45–75 characters per line (`max-width: 65ch`), `line-height` 1.5–1.7, without breaking the design structure. The cap must be on the text itself, because a card that is already narrow doesn't count as following the rule. In a wide container, keep the text in a column of `65ch` and use the remaining space for related content (side panel, table of contents, key facts) or center the column; never let paragraphs stretch edge to edge. Check that the lines in the rendered page really are ~65 characters, not just that the CSS has the property.

---

## Quick checklist before delivering

- [ ] Motion tier matches how often each component is used; no bounce on everyday UI
- [ ] Exits shorter than entrances
- [ ] `prefers-reduced-motion` handled in CSS and JS
- [ ] Focus is light (thin translucent ring or tint), no heavy outlines, no auto-highlighted first menu item
- [ ] Selected states use checkmark + border, not color alone
- [ ] Error messages say how to fix; disabled buttons explain themselves
- [ ] Destructive actions: hold-to-confirm, or dialog with cancel far left / destructive right
- [ ] Empty, not-searched and zero-result states each teach the next step
- [ ] Menus/popovers originate from their trigger; modals dim and blur the background
- [ ] Scroll position preserved on back navigation
- [ ] Long text kept to ~65ch lines

---

A live demo of every rule above is in `demo.html`, in this skill's directory. Open it in a browser to see the intended behaviour and copy the implementation patterns.
