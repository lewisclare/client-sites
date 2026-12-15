# Talisman Gym design system

Talisman Gym (Tyler Hatherly), Hertford. v1 cold test, 15 Dec 2026. Brief: /mnt/project-files/ai-employees/websites/cold-test/talisman/brief.md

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

## Spacing
Multiples of 4: 8, 12, 16, 24, 32, 48, 64, 96, 128, 160. Rhythm: big photo sections (128 to 160 top/bottom) next to tight black bands (48 to 64).

## Shape
- One radius: `--r: 12px` for buttons, photos and cards.
- Buttons: filled chalk rounded rectangles, never pills, never outline-only.

## Motion
- Signature moment "Lights on": trigger page load. The hero photo starts at brightness .3 and scale 1.04 and moves to brightness 1, scale 1 over 1400 ms, ease cubic-bezier(.2,.7,.2,1). The headline rises 16px and fades in from 300 ms to 1000 ms. It should feel like the strip lights coming on for the 5:45am class. Off for prefers-reduced-motion.
- Quiet: button hover background and lift 2px, 300 ms ease. Coach cards scroll sideways on phones (scroll-snap, no animation).
- Nothing fades in on scroll.
