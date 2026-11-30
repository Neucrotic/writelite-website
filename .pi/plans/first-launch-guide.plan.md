# First-launch warning guide — thanks page

## Intent (Nel's words)

Add an OS-specific first-launch warning guide to the thanks page.

- The warning displays regardless of what is on the thanks page — free or paid, users need to know what to expect.
- Position: below the download card, above the logo + version.
- It is something users only have to do once.
- Placeholder images for now; real screenshots later.

## Why it exists

A user who just downloaded WriteLite opens it and meets a security warning they don't recognise (Gatekeeper on Mac, SmartScreen on Windows) and may think the app is broken or malware. The thanks page is where they land after downloading; the guide shows exactly what the warning looks like and which button to press.

## What each OS shows

- macOS: Gatekeeper — "…was downloaded from the internet. Are you sure you want to open it?" → **Open**. Verified against Apple's support article. Shows once.
- Windows: SmartScreen — blue "Windows protected your PC" → **More info** → **Run anyway**. Shows once.

## Display logic

On load, call the existing `WriteLite.detectPlatform()` from `site-config.js` (untouched):

| `detectPlatform()` returns | Guide shown | Images |
|---|---|---|
| `'mac'` | macOS, one step | `mac_accept1` |
| `'windows'` | Windows, two steps | `windows_accept1`, `windows_accept2` |
| `null` (Linux / Android / unknown) | none | — |

- Shows for every visitor, every arrival: free `?start=1`, paid Stripe, direct.
- No relationship to the download state, the buttons, or the mobile notice.
- The guide keys off the machine the visitor is on, not the file they may grab via the "other platform" link.
- The free-arrival `?platform=` param (set by the home CTA) is deliberately ignored — same machine-keying rule; in practice it always matches the detected machine.

## Page layout

Free `?start=1` state, macOS visitor (buttons hidden in this state):

```
┌──────────────────────────────────────┐
│ If your download does not start      │
│ automatically, click here.           │
│                                      │
│            (buttons hidden)          │
│                                      │
│ ┌──────────────────────────────────┐ │
│ │ First launch                     │ │  ← new guide block
│ │  [ mac_accept1 ]                 │ │
│ │  macOS will ask you to confirm.  │ │
│ │  Click Open. Only shown once.    │ │
│ └──────────────────────────────────┘ │
│            (logo)  WriteLite         │
│        Current version  v1.2.1       │
└──────────────────────────────────────┘
```

DOM: the guide block sits after the button divs (`#fd-primary` / `#fd-fallback`) and before `#thanks-brand`, inside the `.free-download` container. In the paid state the primary button stays visible above it.

## Draft copy (Nel edits)

Heading: "First launch"

macOS — one step, one image:

> When you first open WriteLite, macOS will ask you to confirm.
> Click **Open**. You'll only see it once.
> `[mac_accept1]`

Windows — two steps, one image each:

> When you first run WriteLite, Windows will warn you before it starts.
> 1. Click **More info**. → `[windows_accept1]`
> 2. Click **Run anyway**. → `[windows_accept2]`
> You'll only see it once.

## Images

- Three placeholder PNGs in `media/` under their final names: `mac_accept1.png`, `windows_accept1.png`, `windows_accept2.png`.
- Later swap-in of real screenshots = file overwrite, zero code changes.
- CSS constrains width so real screenshots of any aspect ratio fit.

## Steps

1. **`media/` — placeholders.**
   Change: add three solid-colour placeholder PNGs with final names.
   Why: final names make the later screenshot swap a pure file overwrite.
   Risk: none — no code depends on their dimensions.

2. **`thanks.html` — guide markup.**
   Change: one new block between the button divs and `#thanks-brand`, containing both variants, hidden by default.
   Why: single placement that works in every arrival state.
   Risk: DOM position — if it lands after `#thanks-brand` the guide renders below the logo + version instead of above it; check in review.

3. **`thanks.html` — show logic.**
   Change: a few lines on page load — `detectPlatform()`, unhide the matching variant, `null` leaves everything hidden.
   Why: reuses existing detection; `site-config.js` stays untouched.
   Risk: none material — JavaScript disabled means no guide, and the page already needs JS for every download.

4. **`styles.css` — guide styling.**
   Change: new scoped classes for the guide — heading, step list, image width constrained and responsive.
   Why: the site has no existing screenshot-plus-steps pattern.
   Risk: keep selectors scoped to the new classes; visually check both arrival states.

5. **Copy review + dialog check — no code.**
   Nel edits the draft wording. Both OS wordings are finalised after live first-launch tests (fresh PC for Windows, clean Mac for macOS); if a real dialog differs it is a copy edit plus screenshot swap, no code change.

## Invariants

- Free state unchanged: `free-msg` text, auto-download firing, buttons hidden, "click here" points at the installer.
- Paid state unchanged: heading, sub, primary button render exactly as before (guide simply appears below them).
- Unknown platform: the page is pixel-identical to today — no guide, no layout gap.
- Mobile notice behaviour unchanged.
- `site-config.js` untouched.
- Exactly one guide variant is visible when a platform is detected; never both, never zero.

## Manual verify

Preview the site as you normally do, then:

1. Mac, free flow — Home → Download Free → thanks page. Expect the "click here" message, the download starting, and the mac guide (one image) above the logo + version. "Click here" still downloads.
2. Mac, paid flow — visit `/thanks` directly. Expect the Thank-you heading and the same guide below the primary button.
3. Windows — `/thanks` on a Windows machine (or the later fresh-PC test). Expect the windows guide: two images, two steps.
4. Unknown platform — devtools → Linux or Android user agent. Expect no guide and no empty gap.
5. Phone — Android. Expect no guide, layout intact.