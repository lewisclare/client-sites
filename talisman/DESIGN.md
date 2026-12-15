# Talisman Gym design system

Talisman Gym (Tyler Hatherly), Hertford. v1 cold test 15 Dec 2026; v1.2 rebuild same day from plan.md. Brief and page plan: /mnt/project-files/ai-employees/websites/builds/cold-test/talisman/brief.md and plan.md

## References (we take X from each)
1. E1 CrossFit (Tara favourite, e1crossfit.co.uk): huge condensed caps and real happy members. We take the condensed caps and the "real members first" rule. We leave its pill buttons (Tara rule 4.7).
2. Nothing to Watch (nothing-to-watch.port80.ch, found on recent.design/websites 15 Dec 2026): a black page where the photos are the only light, with small precise captions. We take: black stage, photos bright and un-darkened, tiny factual captions.
3. Talisman's own material: the black gym with the giant lowercase white "talisman" on the wall, the thin-line T monogram, and the Instagram pinned posts in white condensed caps (@talisman.gym). We take: black and white only, condensed white caps, their "SEE YOU AT THE GYM" merch line as the sign-off.

## Fonts (Tara to confirm: comparison on heroes.html)
- Heading: **Bebas Neue** (my pick; closest to their Instagram caps). Options shown: Bebas Neue, Anton, Oswald, Barlow Condensed, Big Shoulders Display. All Google Fonts, SIL Open Font License (free for commercial web use).
- Body: **Archivo** 400/500/600 (SIL OFL). Not Inter, Poppins or Montserrat.
- 2 families only.

## Colour (from the logo and the gym)
The logo is white lines on black and has no colour. So the system is monochrome, and the "accent" is chalk white kept for buttons only.
- 60% neutrals: `--ink #0B0B0B` (page), `--coal #151515` (panels), `--line rgba(243,241,236,.14)`.
- 30% brand: `--chalk #F3F1EC` (type, as on the wall), photos.
- 10% accent: `--btn #F3F1EC` with `--btn-ink #0B0B0B`, buttons only. No accent word colour (no colour in the brand to use).
- Contrast: chalk on ink 17.9:1; dim text rgba(243,241,236,.72) on ink about 10:1. Passes AA.

## Spacing (v1, replaced below)
Multiples of 4: 8, 12, 16, 24, 32, 48, 64, 96, 128, 160. Rhythm: big photo sections (128 to 160 top/bottom) next to tight black bands (48 to 64).

## Shape (v1, replaced below)
- One radius: `--r: 12px` for buttons, photos and cards.
- Buttons: filled chalk rounded rectangles, never pills, never outline-only.

## Motion
- Signature moment "Lights on": trigger page load. The hero photo starts at brightness .3 and scale 1.04 and moves to brightness 1, scale 1 over 1400 ms, ease cubic-bezier(.2,.7,.2,1). The headline rises 16px and fades in from 300 ms to 1000 ms. It should feel like the strip lights coming on for the 5:45am class. Off for prefers-reduced-motion.
- Quiet: button hover background and lift 2px, 300 ms ease. Coach cards scroll sideways on phones (scroll-snap, no animation).
- Nothing fades in on scroll.

## Grid (v1.2)
- Desktop (861px and up): 12 columns, content max width 1280px, gutter 24px, outer margin at least 40px. Built as one 14-track CSS grid used by every section: `[full-start] 1fr [content-start] repeat(12, min(84.67px, (100% - 344px)/12)) [content-end] 1fr [full-end]` with a 24px gap, so a section can say "cols 1-5" (`grid-column: 2 / 7`) or "bleed right from col 6" (`7 / -1`) and every left edge on the page lines up.
- Phone (860px and down, built first): one column, 20px side margins (`20px 1fr 20px`, no gap). Full-bleed items use `1 / -1`.
- Broken on purpose only for: hero photo (bleeds top and right), the cheer photo (full bleed), the wall-letters device.

## Type scale (v1.2)
Five text sizes and no others. Hierarchy comes from size, weight and colour together: the important line is chalk, the supporting line is turned down to `--dim` (68%), not made smaller.

| Token | Phone | Desktop | Font | Used for |
|---|---|---|---|---|
| `--t-small` | 14px / 1.5 | 14px / 1.5 | Archivo 400 or 600 | captions, cites, labels, footer |
| `--t-body` | 17px / 1.6 | 18px / 1.6 | Archivo 400, 600 for questions, names in lists, buttons | all body copy (line length 34em max = about 65 characters) |
| `--t-lead` | 20px / 1.4 | 24px / 1.4 | Archivo 400 | hero lede, the big quotes (Dan, Holly), booking line |
| `--t-h3` | 34px / .95 | 40px / .95 | Bebas Neue | reason headings, coach names, big times |
| `--t-h2` | 52px / .92 | clamp(56px, 6.2vw, 92px) / .92 | Bebas Neue | section headings |
| `--t-hero` | 16vw / .9 | clamp(80px, 9.6vw, 148px) / .9 | Bebas Neue | the one H1 |

(Six rows because the hero is its own size; the device word is not text.) Headings use `text-wrap: balance`. Bebas tracking +0.005em, never tightened.

## Spacing (v1.2)
- Steps (multiples of 4): 4, 8, 12, 16, 24, 32, 40, 64, 96, 160.
- Section spacing: 160px desktop, 96px phone (`--sec`). Space between blocks inside a section: 64px desktop, 40px phone (`--blk`). Heading to body: 24px. Body to button: 40px. Same gap for the same job everywhere.

## Shape (v1.2, replaces the single 12px radius)
- Two radii: buttons, inputs and the form panel 6px (`--r-btn`); photos 0 (`--r-img`): square corners read as a printed magazine, the brief's magazine test.

## Photo treatment (v1.2)
- One filter on every photo: `contrast(1.06) saturate(.85)`. No overlays (no text sits on a photo). Crops per plan.md photo plan.

## Visual device (v1.2)
- Wall letters: the word "talisman" in Archivo 600 lowercase, huge, cropped by the screen edge, `rgba(243,241,236,.06)` on black. Behind the reasons intro (cut at the right), behind the coaches heading (cut at the left), and in the footer at full grid width in chalk as the sign-off. aria-hidden.
