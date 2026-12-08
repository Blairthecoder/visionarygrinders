# Visionary Grinders — UX/UI Audit

**Scope** · visionarygrinderscoffee.com, production · desktop 1440×900 and mobile 375×812 ·
8 December 2026 · pages covered: `/` and `/book/` in depth, with the shared header, footer,
button system and form styles that every other page inherits.

**Method** · DOM measurement probes for contrast, tap-target geometry, accessible-name
wiring, duplicate destinations, layout overflow and interaction-state coverage; screenshot
passes at both viewports for hierarchy and grouping; a reading pass over the rendered copy.
Accessibility findings cite WCAG 2.2 success criteria with the measured value. Usability
findings argue from established heuristics and have no pass/fail number — they are judgment,
and are labelled as such.

**Not covered** · the 40+ blog, service-area and industry pages individually (they share the
same components, so component-level findings apply to them); Core Web Vitals under field
conditions; anything behind a login, of which there is none.

---

## Summary

| Severity | Count |
|---|---|
| Critical | 0 |
| Major | 5 |
| Accessibility | 3 |
| Note | 4 |

Nothing on this site is broken, misleading or inaccessible in a way that blocks a visitor.
That is worth stating plainly, because it is not the usual starting point. Every one of 173
measured text elements on the homepage passes WCAG contrast, every image carries an `alt`,
the heading outline has no skipped levels, there is a working skip link, focus rings are
defined with a dark-surface override, and `prefers-reduced-motion` is honoured. Someone has
already done the careful work.

What the audit found is a **hierarchy and density problem**, not a correctness problem. The
homepage asks a visitor to scroll 18.5 screens on a phone, and across that distance the
styling does not tell them which of the 18 buttons is the one that books a coffee bar.

---

## Findings

### 01 · Major · `/` (mobile)

**The homepage is 18.5 phone screens long, and the primary booking CTA starts below the fold.**

A visitor who lands from Instagram or a Google result sees a cropped photograph and a sticky
header before they see a word of the value proposition, and must scroll before the booking
button appears. Every pixel above it is spent on something other than the one action the
business wants.

```
viewport 375 × 812
page height          15,029px   = 18.5 screens
announcement bar          84px
sticky header             64px
hero image               210px
→ <h1> begins at         429px
→ "Book a Pop-Up" at     783px   (fold is 812px)
15 <section> elements, two of them 2,108px and 2,118px tall
```

**FIX (applied).** Hero image reduced from `56vw / max 360px` to `40vw / max 230px`, hero
text padding moved onto the spacing scale, lead paragraph bottom margin removed. Measured
after: `<h1>` at **357px** (−72), CTA at **700–754px**, fully above an 812px fold. On a
667px-tall phone the CTA is still below the fold; closing that gap entirely would mean
cutting the lead paragraph, which is a copy decision, not a CSS one.

**NOT FIXED.** The 18.5-screen length itself. Four of the fifteen sections — *Warmth, Welcome
and Intention*, *Coffee, Hospitality and Conversation*, *Coffee Event Planning Tips*,
*Industries We Serve* — repeat material that already has its own page. Cutting or collapsing
them is an editorial call, not a styling one. See *Where to start*.

---

### 02 · Major · `/` (both viewports)

**Eight buttons shared the filled-orange primary style, and only four of them booked anything.**

When `Read Our Story` and `Start Your Inquiry` carry identical visual weight, the style has
stopped meaning "this is the next step" and started meaning "this is a link". A visitor
scanning for the booking action has to read every button to find it.

```
Measured on the live homepage, computed background === rgb(255, 106, 19):
  8 filled buttons, of which 4 lead to /book/
  Book Us                  -> /book/
  Book a Pop-Up            -> /book/
  See Event Details        -> /events/spirit-and-life-2026/
  See the Recap            -> /blog/coffee-pop-up-at-tribeca-lifestyle-market/
  Book a Pop-Up            -> /book/
  Sign Up                  -> (newsletter)
  Read Our Story           -> /about/
  Start Your Inquiry       -> /book/
```

**FIX (applied).** A third tier, `.btn-secondary` (outlined, with a dark-surface variant),
now carries navigation. `See the Recap` and `Read Our Story` moved to it; the recap band's
booking link was promoted from ghost to filled so each band has exactly one filled primary
and that primary is the band's own next step. Measured after: **6 filled buttons, 5 of them
to `/book/`** and the sixth the newsletter signup in its own strip.

---

### 03 · Major · `/` (both viewports)

**One destination carried four different labels.**

`/book/` was reached from text reading *Book Us*, *Book a Pop-Up*, *Start Your Inquiry* and
*inquiry form*. A screen-reader user pulling up a link list sees four entries for one page;
a sighted user cannot tell whether "Start Your Inquiry" is the same commitment as "Book a
Pop-Up". `/about/` had three (*About*, *About Jasmine*, *Read Our Story*).

```
Duplicate destinations with differing labels, homepage: 22
  /book/   -> ["Book Us", "Book a Pop-Up", "inquiry form", "Start Your Inquiry"]
  /about/  -> ["About", "Read Our Story", "About Jasmine"]
```

**FIX (applied).** Every button to `/book/` now reads **Book a Pop-Up**. Inline prose links
(*inquiry form*) are left as prose, where varied wording is correct, and the header's short
*Book Us* is left as a nav affordance. The remaining variation is intentional rather than
accidental.

---

### 04 · Major · `/` (both viewports)

**An upcoming pop-up and a write-up of a pop-up that already happened were styled identically.**

Two adjacent `.next-popup` bands, same background, same heading size, same button pair —
one announcing a date in the future, one recapping a market in the past. A visitor skimming
cannot tell which is which without reading both in full, and the past one sits closer to the
hero.

```
section.next-popup  437px  bg rgb(29,24,20)  "Find Us at Spirit & Life '26"   [upcoming]
section.next-popup  437px  bg rgb(29,24,20)  "We Poured at the Tribeca ..."   [past]
```

**FIX (applied).** A `.past` modifier drops the recap onto the darker `--ink` surface, mutes
its eyebrow, and reduces its heading from the `clamp(1.6rem…2.6rem)` of an upcoming event to
`clamp(1.4rem…2rem)`. The upcoming band keeps the filled primary; the recap's primary is
*Book a Pop-Up*, which is the useful next step once the event is over.

---

### 05 · Major · `/` (desktop)

**The closing CTA band and the "At a Glance" panel each left half a screen empty.**

The band that asks for the booking placed a 5.6rem headline, a paragraph and a button in a
single left column, leaving roughly half the 1440px band blank. *At a Glance* was an 860px
`<aside>` alone inside a full `.section` with `clamp(56px,9vw,120px)` padding top and bottom
— from a distance it reads as a rendering fault rather than a summary.

**FIX (applied).** `.cta-band .section-head` is now a two-column grid — headline left,
supporting copy and the button right, aligned to the baseline — collapsing to one column
below 860px. `.glance` widened to 1100px with a border and the surrounding band tightened to
the `--space-7` step.

---

### 06 · Accessibility · site-wide · WCAG 2.2 SC 2.5.8 (Target Size, Minimum)

**Thirty-six controls were under the 24×24 CSS-pixel minimum at desktop width.**

Every link in the four footer columns, plus the footer email address. The 44px minimum
heights were defined only inside `@media(max-width:1100px)`, so the desktop layout — where
the links sit closest together — had none.

```
Measured at 1440 × 900, excluding inline links exempt under 2.5.8:
  36 controls below 24 × 24
  "Mobile Coffee Bar"  131 × 15
  "Service Areas"      104 × 15
  "Downtown Houston"   144 × 15
  hello@visionarygrinderscoffee.com  260 × 15
  ... 32 more, all footer navigation
```

**FIX (applied).** Footer links are `inline-flex` with `min-height:32px` and 4px vertical
padding at every width; the ≤860px rule raised to `min-height:44px`; the footer email link
given the same treatment. **Measured after: 0 controls below 24 × 24.**

---

### 07 · Accessibility · `/book/` · WCAG 2.2 SC 2.5.8

**The marketing opt-in checkbox was 20 × 20.**

```
.form .opt-in input { width:20px; height:20px }   measured 20 × 20
```

**FIX (applied).** 24 × 24. Measured after: `24x24`, and zero controls below the minimum on
`/book/`.

---

### 08 · Accessibility · site-wide · WCAG 2.2 SC 3.3.1 (Error Identification)

**The stylesheet defined no error state, no pressed state and no disabled state.**

```
Rules matching ':hover'                         17
Rules matching ':active'                         0
Rules matching ':disabled' or '[disabled]'       0
Rules matching ':invalid' or '[aria-invalid]'    0
```

A failed field on the 13-field booking form got no styled feedback — only the browser's
native bubble. And because touch devices never fire `:hover`, the entire mobile audience had
no press feedback on any button on the site.

**FIX (applied).** `:user-invalid` and `[aria-invalid="true"]` now give fields a `#b3261e`
border on a `#fff5f4` fill; `:active` gives buttons and text links a 1px press offset;
`.btn:disabled` has a muted treatment. Verified with real keyboard input (synthetic events do
not satisfy `:user-invalid`): after typing `nope` into the email field and tabbing away,
`matches(':user-invalid') === true`, `border-color: rgb(179, 38, 30)`,
`background: rgb(255, 245, 244)`.

**Remaining gap:** the error state is colour plus the native message. A text error bound with
`aria-describedby` would satisfy 3.3.1 without relying on the browser. Listed under *Where to
start*.

---

### 09 · Note · `/book/`

**Ten of thirteen fields are required, including event start time and service duration.**

A first-contact inquiry form that demands a start time and a duration asks a visitor to have
decided things they often have not decided yet. This is a conversion trade-off, not a defect
— the data is genuinely useful for quoting — so it is **not changed here**; it is the one
item in this audit that needs a business decision rather than a design one.

```
fields 13 (+1 honeypot) · required 10
required: name, email, event-date, guest-count, event-start-time,
          service-duration, location, event-type, details
```

**FIX (applied, partial).** The friction is reduced rather than removed: `aria-describedby`
hints now sit under the four fields people stall on — *"Not locked in yet? Give us your best
guess."*, *"A rough number is fine."*, *"When you want the coffee bar pouring."*, *"Venue name,
or just the city if the venue is not booked."* — and `autocomplete="address-level2"` was added
to the location field, which had none.

---

### 10 · Note · `/book/` (mobile)

**The reassurance line sat after the submit button.**

*"Expect a reply within 1 business day. We use your details only to respond to your inquiry
and never sell or share them."* — the sentence that answers the hesitation a visitor feels
**before** committing was rendered below the control they hesitate over.

**FIX (applied).** Moved above the submit button. Verified by document order.

---

### 11 · Note · `/book/`, `/thanks.html`, `/subscribed.html` (mobile)

**84px of empty space was reserved at the bottom of pages that have no sticky CTA.**

`body { padding-bottom: calc(84px + env(safe-area-inset-bottom)) }` applied unconditionally
below 860px, but `/book/` deliberately omits the sticky CTA — correctly, since it would point
at the page you are on.

**FIX (applied).** Scoped to `body:has(.sticky-cta)`. Measured after on `/book/`:
`padding-bottom: 0px`.

---

### 12 · Note · site-wide

**The design system had colour tokens but no spacing or type scale, and one class rendered two different ways.**

```
:root tokens: --ink --ink2 --line --chalk --paper --orange --orange-d
              --orange-text --muted --r --gutter --font-display --font-body
              (no spacing scale, no type scale)

Distinct font-size/weight pairs in use on the homepage: 18
  including 30.0267px, 37.5333px and 41.2867px — artefacts of
  independent clamp() declarations rather than steps on a scale

.photo-card .btn { background:transparent; border:0; text-decoration:underline }
  → the same `.btn` class renders as a filled button in one context
    and as an underlined text link in another, decided by its ancestor
```

**FIX (applied, partial).** Added `--space-1` … `--space-9`, a `--step--1` … `--step-5` type
scale, `--section-y` and `--r-lg`. `h1`, `h2`, `h3`, `.section` padding, `.form-note`,
`.form-assure` and the new rules are wired to them. The `.photo-card .btn` override is left
as is — renaming it touches 40+ files and belongs in its own change.

---

## What works

Measured, not assumed — these are the foundations the fixes were built on.

- **Contrast.** 173 of 173 text elements on the homepage measured, **zero** below the WCAG AA
  threshold, zero unparseable, zero unverifiable. Unchanged after the redesign — re-measured,
  still 0 failures.
- **Focus.** `:focus-visible` is defined globally as `3px solid var(--ink)` with a `0 0 0 6px
  #fff` halo, and overridden to `var(--orange)` on every dark surface. `#14110f` on `#faf7f1`
  is far above the 3:1 that SC 1.4.11 requires. The halo is the part most sites forget.
- **Structure.** One `<h1>`, no skipped heading levels across 24 headings, `main`/`nav`/
  `header`/`footer`/`aside` landmarks all present, working skip link, 16 of 16 images with
  `alt`, no horizontal overflow at either viewport.
- **Naming.** Zero unnamed controls, zero label-pollution cases, zero duplicate accessible
  names pointing at one destination.
- **Motion.** `prefers-reduced-motion: reduce` disables the gallery and card transforms and
  turns off smooth scrolling.
- **Weight.** 11 requests, 232KB, TTFB 416ms, self-hosted variable font with zero third-party
  font requests, CSS inlined at build time.
- **The sticky mobile CTA is correctly suppressed on `/book/`** — it is present on all 51
  other pages and absent exactly where it would be self-referential. That is a deliberate
  detail, and most sites get it wrong.

---

## Where to start

Ranked by impact ÷ effort. Items 1–8 are in this change; 9–12 are not.

| # | Work | Finding | Status |
|---|---|---|---|
| 1 | Three-tier button system; one filled primary per band | 02 | done |
| 2 | One label per destination | 03 | done |
| 3 | 24×24 minimum on every control | 06, 07 | done |
| 4 | Error, pressed and disabled states | 08 | done |
| 5 | Mobile hero: H1 and CTA above the fold | 01 | done |
| 6 | Past vs upcoming pop-up distinguished | 04 | done |
| 7 | CTA band and At a Glance rebalanced | 05 | done |
| 8 | Spacing and type scale tokens | 12 | done |
| 9 | **Decide whether event start time and service duration stay required** | 09 | needs a decision |
| 10 | Cut or collapse 4 of the 15 homepage sections | 01 | editorial |
| 11 | Text error messages bound with `aria-describedby` | 08 | follow-up |
| 12 | Rename `.photo-card .btn` to stop one class rendering two ways | 12 | follow-up |
