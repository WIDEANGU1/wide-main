# Figma → code sync: handoff

Working doc for the Wide Angu design sync. Delete when the work is signed off.

## Context

- **Figma file key**: `hZ91jocMNTBX6VO9t2CZS5`
- **Desktop frame**: `6488:7233` ("Landing Page", 1440×12125)
- **Mobile frame**: `6665:13843` ("Landing page mobile", 412×12944)
- Dev server runs on `http://localhost:3000`.
- Playwright is a devDependency. Launch with `chromium.launch({ channel: "chromium" })` — the
  headless-shell build is not installed, so the default launch fails.

## Status

**Desktop: complete and verified.**

**Mobile: complete and verified.** Every section has been measured against the mobile frame and
compared against a full-height Figma render of `6665:13843`. Section heights match the frame to
within a few px; `scrollWidth === viewport` at 320/360/390/430/640/768/1024/1280/1440/1920.

Section-by-section node map:

| Section | Node | Notes |
|---|---|---|
| Nav | `6665:16301` | Logo 51.18×35.18, hamburger `6665:16309`, bar 72px |
| Mobile menu | — | Not in Figma; designed here |
| Hero | `6665:13847` | Headline 48/60, avatars 12.24, CTA 188×56 |
| Hero mesh | `6665:16314` | Same `hero-grid-texture.png` at 40%, but its own box: left −7.681%, top −165, 126.527%×386 |
| Photo marquee | `6665:13844`, rails `6665:13845`/`6665:13846` | Tiles stay 380×… gap 38; band 304 tall with a **much shallower** curve than desktop |
| Store badges | `6665:13920`, `6665:14225` | **Stacked vertically on mobile**, gap 16.209 — appear both under the app visual and between Success Stories and the FAQ |
| Features | `6665:13975`, `6665:16339` | Phone 193.23, heading 28/2.27, body 16/2.08 |
| Trust strip | `6665:16454` | Height 61px |
| Every Creative | `6665:16385` heading, `6665:16389` collage, stats `6665:16410/16420/16424/16428/16440/16442` | Stats are absolutely placed on a **fixed 412px canvas** (centred, `overflow-hidden`); collage 229.16×324.91; captions drop to 8px |
| "Sign Up Now!" CTA | `6688:17787` | Desktop says the same thing — the label was corrected at both breakpoints |
| How it works | `6665:16661`, `6665:16691` | Eyebrow centred at 14px, heading 28/1.23, steps stacked gap 79, no connectors |
| Trust / escrow | `6665:16711` | Copy centred, one price card + dots instead of the 5-card grid |
| Use cases | `6667:16982` | Centred copy, one card + dots, buttons stacked *below* the card |
| Payout | `6671:17173` | Centred copy, wallet 346 wide with a 5px stroke, buttons stacked below the wallet |
| Success Stories | `6665:14157` | Heading above the portrait, both arrows flank it, quote 309 wide. Container is **349.64 wide with no padding** — the arrow+portrait row is 351px and cannot shrink |
| FAQ | `6671:17214` | Heading 48/59 centred, cards 328 wide gap 9, **no CTA pair** |
| Footer | `6665:14297` | 180°-rotated frame; positions converted and laid out on a **fixed 411px canvas**, centred |

## Gotchas learned the hard way

1. **Next Image caches by URL.** Editing an image in place does *not* invalidate it. Rename the file.
2. **Isolated node screenshots lie about background.** `get_screenshot` on a single node shows Figma's
   canvas backdrop (`rgb(47,45,45)`) through transparent areas. Judge colour from a section render.
3. **Figma exports bake that backdrop in as opaque.** Check `alpha.getextrema()`.
4. **`size-full` without `object-cover` in Figma output means stretch**, i.e. CSS `object-fill`.
5. **Rotated frames invert coordinates.** The footer frame is 180°-rotated with every child also at
   180°. Convert with `visual = frame_size − local − size`, and remember that flex *order* reverses too
   (the link columns read PRODUCT/COMPANY/LEGAL only after the flip).
6. **Figma gaussian `stdDeviation` maps 1:1 to CSS `blur()` px.**
7. **Exported icon SVGs carry `preserveAspectRatio="none"`** and a viewBox equal to their intended size.
8. **Absolute glows paint above static siblings.** Give section content `relative z-10`.
9. **Measure, don't eyeball.** Downscaled review screenshots twice suggested colour problems that pixel
   sampling disproved.
10. **`w-full` + `lg:shrink-0` inside an `lg:flex-row` overlaps its sibling.** Adding a mobile `w-full`
    to a flex child needs a matching `lg:w-auto` — this silently broke the desktop FAQ once.
11. **Full-page Playwright screenshots miss lazy `next/image`s.** Scroll the page in ~600px steps before
    capturing or half the icons come out blank (cost one false "the SVG is broken" cycle).
12. **`clipPathUnits="objectBoundingBox"` scales the curve with the element.** The marquee's desktop
    arc (68px of sag over 1440) becomes a deep bow at 390px, because the sag is a *fraction* of height.
    Curves that come from a huge Figma ellipse need per-breakpoint geometry, not one shared path.
13. **A pinned layout must keep the artboard's own width.** Positioning Every Creative's stats as
    percentages of 412 looked right in isolation but drifted every gap by a few px at 390. The footer was
    worse: percentage lefts combined with fixed widths pushed the divider and device mockups visibly
    left of centre. Rendering these blocks on a fixed 412/411px canvas, centred, reproduces the frame
    exactly and preserves every symmetry the design has.
14. **A `shrink-0` row wider than its container overflows *right*, not evenly.** Success Stories' arrow +
    portrait row is 351px; the section's `px-6` left it 318px, so the next arrow ran to the edge while the
    left kept its margin — which reads as lopsided padding, not as overflow.
15. **`chevron-right.svg` is `#FD5F00`.** It is invisible on the newsletter submit button's orange
    gradient; that button needs the white export (`chevron-right-white.svg`, 6671:17251).
16. **`w-screen` to escape a parent's padding overflows when a scrollbar is present.** Use
    `-mx-6 w-[calc(100%+3rem)]` instead.
17. **Figma auto-layout children can report stale absolute `y`.** The store-badge frame reports its second
    child at y=108.7 but renders it 16.2px below the first — derive the gap from the frame height instead.

## Verification workflow

Temporary script (delete after use — do not commit):

```js
// shot.mjs
import { chromium } from "playwright";
const [, , w, out] = process.argv;
const b = await chromium.launch({ channel: "chromium" });
const p = await b.newPage({ viewport: { width: Number(w), height: 900 } });
await p.goto("http://localhost:3000", { waitUntil: "networkidle" });
const h = await p.evaluate(() => document.documentElement.scrollHeight);
for (let y = 0; y < h; y += 600) { await p.evaluate(v => window.scrollTo(0, v), y); await p.waitForTimeout(120); }
await p.evaluate(() => window.scrollTo(0, 0));
await p.waitForTimeout(1200);
await p.screenshot({ path: out, fullPage: true });
await b.close();
```

Then pull a full-height Figma render (`get_screenshot` on the frame with `maxDimension` set to the
frame height) and compare band-by-band with PIL. Confirm `scrollWidth === viewport`.

Before finishing: `npx tsc --noEmit -p .`, `npx eslint src --ext .ts,.tsx`, `npm run build`.

## Deliberate deviations from the design

- **FAQ copy**: the design's cards read "What is outreach AI?" — leftover template text. Kept the real
  WideAngu questions (5, vs the design's 8 placeholders) and applied only the design's styling.
- **Body font**: Features specs Inter; used Mulish to match the rest of the site.
- **Placeholder repetition kept as-is** on desktop (5 price-floor cards, 4 use-case cards carry identical
  copy). Mobile shows a single card plus dots, as the frame does.
- **Carousels are presentational**: arrows/dots are built to spec but the design supplies one slide.
  `CarouselDots` renders them from geometry (pill + stroked circles) at any size; the old
  `carousel-dots.svg` export is gone.
- **Mobile menu** is an original design (Figma has the hamburger but no open state).
- **Transaction row 2** now reads "In escrow" at both breakpoints — the mobile frame labels the orange
  (escrowed) row that way and the desktop transcription had it as "Final release · today".

## Open items

- The mobile frame adds a bare "Get Started" pill between How it works and the escrow section
  (`6671:17059`) that desktop does not have. It is rendered `lg:hidden` from `page.tsx`.
- Unreferenced assets left in `public/images` (not deleted — tracked or user-supplied):
  `feature-1/2/3.png`, `icon-facebook/instagram/linkedin/twitter.svg`, `walking-photographer.svg`,
  `arrow-up.svg`, `app-showcase1.png`, `app-showcase.svg`.
- `About.tsx` and `Quote.tsx` were deleted — neither section exists in the new design.
