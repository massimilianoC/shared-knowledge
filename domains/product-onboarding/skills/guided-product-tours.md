---
name: guided-product-tours
description: Use when adding or reviewing an in-app guided tour, product walkthrough, first-use onboarding, welcome popup, quick guide or help page in a web app. Also for tours that point at the wrong element, cover the page, start while someone is typing, or fail with a keyboard or screen reader. Italian triggers - tutorial guidato, tour, primo uso, guida rapida, pagina di aiuto.
---

# Skill: Guided Product Tours

## Description

Adds short, accessible tours to a web interface. **Core rule: the tour shows, the person acts.** It never types, sends, pays, publishes or deletes, and it always leaves the page as it found it.

Reply and write the tour in the language of the person and the product. Follow the project's own rules where they differ, and say so.

## Expected inputs

- The page, its real button labels in every language, and the one task a new user must complete.
- Whether users have accounts, and whether the site has a Content Security Policy.

## Produced outputs

- Tour content as data, one runner, stable targets in the markup, a visible way to reopen the tour, and tests.

## Steps / Procedure

1. **Choose one task per tour.** Write 3 to 6 steps. If it needs more, make two tours.
2. **Mark the targets.** Add `data-tour="name"` to each element. Each name appears exactly once in the page. CSS classes and text break at the next redesign.
3. **Write content as data**, separate from code, with the same step ids in every language. Give it a `revision` number.
4. **Use one runner** for the whole product (below). Driver.js is MIT licensed. Check the current licence of any alternative before commercial use: Intro.js and Shepherd.js have offered AGPL or paid terms. Serve the files from your own site, with a pinned version.
5. **Declare what a step may open.** Only free, reversible navigation, such as a tab or side menu. The product supplies `begin`, `apply` and `restore`; `restore` puts back the open tab and the scroll position, including inner scrolling panels.
6. **Start politely.** Start automatically once per revision, only if no dialog is open and no field has focus. Always offer a "Help" entry, in the same place on every page, that reopens the tour.
7. **Save little:** tour id, revision, `seen`, `skipped` or `completed`, date. Write `seen` when an automatic tour starts, so a reload does not repeat it. Do not save `failed`: report it to the developer. With accounts, save it on the server. Without, use first-party `localStorage`, and mention it in the privacy notice.
8. **Run the checks** below.

### Step text

| Part | Rule |
|---|---|
| Title | 2 to 5 words |
| Body | One action, one or two sentences, starting with a verb |
| Controls | Exact label as shown on screen; never "click here" or "the blue button on the right" |
| First step | How many steps there are, and that Esc closes the tour |
| Last step | Where to find the tour again |
| Costly action | Say that it is real, and that the tour will not press it |

### Runner

Driver.js writes titles and descriptions as HTML, so convert text first. Check all targets before starting: a tour that stops half-way is worse than none.

```js
const esc = (s) => s.replace(/[&<>"']/g, (c) => `&#${c.charCodeAt(0)};`)
const find = (name) => document.querySelectorAll(`[data-tour="${CSS.escape(name)}"]`)
let active = null

// stage: { begin(), apply(action) -> boolean, restore() }, supplied by the product.
export function startTour({ tour, labels, stage, driver, onEnd, onError }) {
  if (active) return false
  const bad = tour.steps.filter((s) => s.target && find(s.target).length !== 1)
  if (bad.length) { onError(`Tour ${tour.id}: missing or duplicate ${bad.map((s) => s.target)}`); return false }
  const origin = document.activeElement
  let state = 'skipped'
  stage.begin()
  // disableActiveInteraction stops the pointer only: without inert, Enter could press the highlighted Send button.
  const locked = tour.steps.filter((s) => s.target).map((s) => find(s.target)[0]).filter((el) => !el.inert)
  locked.forEach((el) => { el.inert = true })
  const finish = () => {
    if (!active) return
    active = null
    locked.forEach((el) => { el.inert = false })
    stage.restore()
    origin?.focus?.({ preventScroll: true })
    onEnd({ id: tour.id, revision: tour.revision, state })
  }
  const show = (i) => {
    const step = tour.steps[i]
    if (step.action && !stage.apply(step.action)) {
      state = 'failed'
      onError(`Tour ${tour.id}: cannot show ${step.id}`)
      active.destroy()
      finish() // destroy() does not call onDestroyed if nothing was shown yet
      return
    }
    requestAnimationFrame(() => active?.drive(i))
  }
  active = driver({
    animate: !matchMedia('(prefers-reduced-motion: reduce)').matches,
    showProgress: true, disableActiveInteraction: true,
    nextBtnText: esc(labels.next), prevBtnText: esc(labels.back), doneBtnText: esc(labels.done),
    progressText: labels.progress, // "{{current}} of {{total}}"
    onPopoverRender: (p) => p.closeButton.setAttribute('aria-label', labels.close),
    onNextClick: () => {
      const i = active.getActiveIndex() + 1
      if (i < tour.steps.length) show(i)
      else { state = 'completed'; active.destroy() }
    },
    onPrevClick: () => show(Math.max(0, active.getActiveIndex() - 1)),
    onDestroyed: finish,
    steps: tour.steps.map((s) => ({
      element: s.target ? () => find(s.target)[0] : undefined,
      popover: { title: esc(s.title), description: esc(s.body) },
    })),
  })
  show(0)
  return Boolean(active)
}

export const canAutoStart = () =>
  !document.querySelector('dialog[open], [aria-modal="true"]') &&
  !document.activeElement?.matches('input, textarea, select, [contenteditable="true"]')
```

`driver` is the function exported by `driver.js`; load its CSS file too. Pass only constant, translated labels to `progressText`. With a strict Content Security Policy, load the runner and styles as files, never inline.

Example `stage` for a page with tabs:

```js
let tab, y
const stage = {
  begin() { tab = document.querySelector('[role="tab"][aria-selected="true"]'); y = scrollY },
  apply(action) { // "tab:preview"
    const t = document.querySelector(`[role="tab"][data-tab="${action.split(':')[1]}"]`)
    t?.click()
    return t?.getAttribute('aria-selected') === 'true'
  },
  restore() { tab?.click(); scrollTo(0, y) },
}
```

Every step that depends on a view declares its `action`, including the steps before and after it, so Back works too. Keep hidden panels in the DOM so the first check finds their targets.

## Key patterns

- **Content as data, one runner:** translators and administrators can change texts without touching code.
- **Fail before starting:** missing targets are reported to the developer, and the user sees nothing broken.
- **Automated target test:** in every language, open each page and check that each target exists once and that every quoted label matches the real button.

### Release checks

- [ ] Keyboard only: Next, Back, Esc; focus enters the popup and returns afterwards.
- [ ] Screen reader: the popup has a name, and a change of step is announced.
- [ ] 200% and 400% zoom, 320 px width, a real phone; nothing covered or cut off.
- [ ] Contrast 4.5:1 for text and 3:1 for controls; controls at least 24x24 px; reduced motion respected.
- [ ] Closing at every step restores tab, scroll position and typed text.
- [ ] On the step that shows a costly button, Tab, Enter and Space do not press it.
- [ ] No request that sends, pays or creates anything during the tour (watch the network panel).
- [ ] Missing target, duplicate target, slow page, blocked storage.
- [ ] Every language, with the longest labels.

Automatic accessibility tools find only part of the problems. State what was tested by hand and what was not; do not claim legal compliance.

## Common pitfalls to avoid

- Blocking a feature until the tour is finished.
- Steps that advance on a timer, or audio that starts by itself.
- Showing the tour again after every release: raise `revision` only when the task changes.
- Tracking each click in the tour, or loading scripts, fonts or videos from third parties in public pages.
- Publishing a video without captions and a transcript. For videos see [Product Demo Videos](product-demo-videos.md).

## Usage examples

```text
"Add a first-use tour to the New order page, in Italian and English. Sending an order costs money."
"Our tour breaks when the Preview tab is closed. Fix it and add a test."
```

## Related skills

- [Product Demo Videos](product-demo-videos.md)

## Source

Extracted from guided tours in production web applications, rewritten to be project-neutral.
Evidence: the runner was exercised in headless Chromium with Driver.js 1.x. Screen readers and other browsers must be checked in the target project.
Date: 2026-12-30
