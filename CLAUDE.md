# Vibe Node — vibenode.co.uk

Marketing/publisher site for **Vibe Node Ltd**. Static site, no build step, deployed by
GitHub Pages from `main` on push. Custom domain in `CNAME` (`vibenode.co.uk`), `.nojekyll`
present so `_`-prefixed paths aren't stripped.

**Pushing to `main` publishes to the live site.** Don't push unless asked.

## Layout

```
index.html            home page — showcase section per app, each linking to its app page
learn-liquid-glass/ roulette-play/ dotz-boxz/   app pages: full detail, facts, FAQ, JSON-LD (canonical page per app)
press/                press kit: company facts, boilerplate, downloads (logos, icons, screenshots)
llms.txt              plain-language site summary for AI assistants — update when apps/facts change
styles.css            visual source of truth for the brand (see VIBE_NODE_BRAND_AI_GUIDE.md)
scripts.js            all shared behaviour, plain IIFE/module-free JS
assets/               logos, app icons, favicon, store badges
privacy/ legal/ terms/ support/ cookies/   one index.html each
                      (company: Vibe Node Ltd, Companies House 17002209, incorporated 30 Jan 2026, London)
snippets/store-badge-links.html            reusable App Store badge markup
404.html              branded not-found page (GitHub Pages serves it for any missing path)
services/ products/ games/ vroulette/   noindex redirect stubs for old URLs that still get visits — keep them
sitemap.xml robots.txt CNAME .nojekyll
```

Legal pages exist because the App Store requires them — see
`VIBENODE_WEBSITE_REQUIREMENTS.md` in the Learn Liquid Glass repo
(`~/Documents/ChatGPT/Learn Liquid Glass/`) for exactly what each URL must say.

## Brand

Brand pack: github.com/jojojubah/BrandVNode-Pack (logos, colours, Sora, guidelines). Display name is **VibeNode**
(one word) in headings, logos and prose; **Vibe Node Ltd** stays for legal/formal references (legal pages, copyright,
page titles of legal pages, JSON-LD `name`). Tagline: "Build with Vibes." (footer).
The expressive (glossy, merged-node) logo is used wherever it holds up; the plain flat SVG only where it must.
Site copies live in `assets/brand/`: `vibenode-mark.png` + `vibenode-wordmark.png` (header and footer, side by side
in `.logo`: the pack's exact separation of the original glossy lockup, `assets/logo/raster/original-generated/`; mark
34px / word 17px in the header, 38 / 19 in the footer), `vibenode-logo.svg` (vector
fallback, unused), `favicon.svg` (the pack's flat gradient mark: flat only where tiny), `apple-touch-icon.png` (180,
glossy), `vibenode-og-1200x630.jpg` (og/twitter image), `vibenode-mark-512.png` (JSON-LD logo). The user prefers the
original glossy raster everywhere it works; SVG/flat only when truly necessary.
Typeface: Sora, self-hosted variable woff2 in `assets/fonts/sora/` with its OFL licence. Don't recreate the wordmark as text.

## Conventions

- **Plain HTML/CSS/JS only.** No framework, no bundler, no npm. Keep it that way.
- Absolute root paths for assets and pages: `/styles.css`, `/assets/...`, `/privacy/`.
- **Cache-busting:** `styles.css` and `scripts.js` are linked with `?v=YYYYMMDD<letter>`
  (currently `styles.css?v=20261224b`, `scripts.js?v=20261214f` on every page). When you edit either file, bump the query string in **every**
  HTML file that references it, or returning visitors get stale CSS.
- Each app has its own page (`/learn-liquid-glass/`, `/roulette-play/`, `/dotz-boxz/`) and the nav/footer link there. The home
  page keeps its showcase sections with ids `#learn-liquid-glass`, `#vroulette`, `#dotz-boxz`, `#contact` so old links still work.
- SEO: Search Console is verified via the `google-site-verification` meta on the home page (don't remove it).
  JSON-LD uses `@id`s: `https://vibenode.co.uk/#organization`, `/#website`, and `/<app>/#app`; app pages reference
  the organization by `@id`. Keep app facts (price, OS, version) in step with the App Store listings.
- **Dotz & Boxz** (App Store id `6828686411`, source `~/Documents/Dotz&Boxz`): dots and boxes with real ropes, iPhone and
  iPad, iOS 26+, free with an optional £1.99 Animal Friends Pack, rated 4+, English only. First version 1.2026.1: build 1
  (submitted 30 Oct 2026) was rejected 11 Nov under 2.1(b) (the IAP sandbox said "Item Unavailable"); build 2 was
  resubmitted 11 Nov. The app is live, verified on the UK App Store on 5 Dec 2026. Its home section and app page link to
  the live listing using the standard App Store badge. Pink accent `#ff9fd0` (`.app-feature-dotz`,
  `.app-page-dotz`, `.press-app-dotz`). Site shots are portrait 560×1216 JPEGs in `assets/dotz-boxz/` inside the Learn
  Liquid Glass iPhone 17 Pro Max bezel, made from the app repo's `AppStoreScreenshots/Sources-iPhone17ProMax/`; the press
  ZIP is the 7 App Store iPhone shots as JPEGs. Privacy, support, terms, legal and about pages cover it (iCloud key-value
  sync, tilt motion stays on device, opt-in reminder, grown-up check, children's statement).
- The roulette app is **Roulette Play** (App Store name "Roulette Play: Casino Game", formerly Vroulette; renamed in
  1.2026.1, live Oct 2026). The `#vroulette` anchor, `assets/vroulette/` folder and CSS class names keep the old name on
  purpose so existing links keep working. App Store link: `https://apps.apple.com/app/id6786365002`.
- Keep Roulette Play sales copy focused on the experience. On the home page and app page, state “play chips only” and
  “no cash value” once in the compliance disclaimer; do not repeat that language in the lead, feature cards or FAQ.
  Support, privacy, terms and other legal/review-facing pages may use the wording wherever accuracy requires it.
- Roulette Play screenshots on the site are in-game iPhone captures, resized to 1600×736 JPEG, shown
  inside the site's own landscape bezel: `assets/vroulette/iphone-table.jpg`, `iphone-winner-v2.jpg`, `iphone-customise.jpg`
  (Heritage release captures `table`, `win`, `theme`). Updated assets carry `?v=YYYYMMDD<letter>` (currently
  `20261203a`) on the home, product and press pages. The result composition uses a transparent Heritage chip stack
  behind the Apple device image (`chip-stack.png?v=20261214d`, 680×620: the approved curved-wordmark Heritage chips,
  one value per stack (100, 500, 1K, a short 100 and 25s), 5K and 25K leaning back on the 100 and 1K stacks; rendered with the Roulette repo's
  `Tools/make-chip-stack-hero.py` arrangement `arc`, masters and 2720 px original in `Reference/ChipDesign/StackHero/`). The press ZIP holds the eight English (UK) iPhone portrait exports from
  1.2026.11. JSON-LD `softwareVersion` tracks the publicly live App Store version, verified as 1.2026.14 (Onyx chip collection, winning bets beside Last Win; live 14 Dec) on 14 Dec 2026.
  The Customise rows (home and product page) show `video.customise-loop` instead of a still: a muted, looping
  18 s showreel inside the same landscape bezel (`customise-loop.mp4` 1600×736 H.264 for wide screens,
  `customise-loop-960.mp4` for phones, `customise-loop-poster.jpg` = the last look with a full table, all
  `?v=20261214b`). No spins (the user found them off-putting): chips fly onto the table while six non-green looks
  change every ~3 s (Midnight Black/Rose Gold/Onyx, Velvet Red/Solid Gold/Heritage, Pearl White/Obsidian/Onyx, Royal
  Blue/Sapphire/Heritage, Royal Purple/Amethyst/Onyx, Velvet Red/Crystal Glass/Heritage). Recorded in the simulator from
  the released 1.2026.14 code with a DEBUG showreel mode on a fresh install; only live features may appear in it.
  `initCustomiseLoops` plays it only on screen and keeps the poster for reduced motion. The row matches the other
  feature rows (normal heading size, no extra swatches or counts: the user tried them and asked for them gone). The
  wide Heritage spin film (`heritage-film.mp4`) that sat under this row on roulette-play was removed on 14 Dec 2026;
  its assets and `initRouletteFilm` (which returns early with no player) are still in the repo.
  The product page shows an on-demand web export of the Heritage strip below the screenshot rows, with a generic phone
  bezel composited around the gameplay.
- **Learn Liquid Glass** (App Store id `6768110722`, bundle `com.vibenode.learn-liquid-glass`). **Free since
  1.2026.2** (12 Oct 2026). **Public version 1.2026.5** (live 16 Nov 2026; checked 6 Dec via
  `itunes.apple.com/lookup?id=6768110722&country=gb`): 1.2026.3 new lesson photography, share-an-example, rating prompt
  after 8 lessons; 1.2026.4 an optional **tip jar** (Settings → Support the App: three consumable tips, £1.99 "Buy Us a
  Coffee", £2.99 "Support Development", £4.99 "You're a Legend", unlock nothing); 1.2026.5 an Explore feed with
  pull-to-refresh and Home Screen quick actions. Release copy: the app repo's
  `Documentation/APP_STORE_RELEASE_<version>.md`; tip details `Documentation/TIP_JAR_IAP_SETUP.md`. Category is still
  Education on the public listing; the app repo planned a switch to Developer Tools, so only change "Education" on the
  site once the listing shows it. The marketing line stays "50+ guided lessons, 200+ working examples", no account, no
  tracking, works offline, iOS/iPadOS/macOS 26+. Since 6 Dec 2026 the site says "Free, everything included, no
  subscription, no ads, optional tips" — never "no in-app purchases" — and privacy/terms mention the tips.
  Facts to keep in step: price/tips (JSON-LD `offers` on the home page and app page, FAQ incl. its JSON-LD, facts list,
  meta description, press kit card), `softwareVersion` in `learn-liquid-glass/index.html`, `llms.txt`.
- **Learn Liquid Glass on the home page (since 6 Dec 2026) is Mac-first, no iPhone screenshots.** Every shot sits in an
  official Apple bezel, used unmodified and baked into a WebP (works on Android/any browser), straight on the page with
  no card or panel behind it (the user doesn't want one):
  - Hero `macbook-appearance.webp` (2400×1579) and "Copy the code" row `macbook-menu-glass.webp` (1600×1053), both
    `?v=20261206b`: MacBook Pro M5 14" Space Black (`~/Downloads/Bezel-MacBook-Pro-M5.dmg`, screen opening 3024×1964 at
    418,288, notch 376×64). The screen is a composed macOS desktop: wallpaper `~/Downloads/Gold-Gate-wallpaper-dark.jpg`
    (NOT the untracked `wallpaper.jpg`, which is the user's personal photo), the real menu bar left side only (Apple menu +
    the app's menus, white glyphs lifted off a `screencapture -R` strip; never the right side with the user's status
    icons) and the Debug app window from `screencapture -l <id>` (real shadow).
    Why: the user's display is a 16:9 Samsung 5K, so a plain screenshot never fits a MacBook screen; the old
    `mac-lessons.png` in `macbook-pro-m5.png` looked wrong because a small window sat on a grey box inside the screen.
    Since 14 Dec 2026 the hero is live (home page and LLG page): `macbook-appearance-loop.mp4` (1844×1092, ~12.4 s,
    `-960.mp4` for narrow screens, poster `macbook-appearance-loop-poster.jpg`) is laid over the picture's app window
    (`.llg-live-hero .llg-loop`, rect 278,263 1844×1092 of 2400×1579): the Glass Appearance Lab switching Regular →
    Clear → Regular, Forest backdrop on, tint 25% → ~85% → 25%, Forest off, so it ends exactly on the still. Played and
    paused by `initCustomiseLoops`; hidden for reduced motion (the still shows). Recorded from the live app (theme set
    to Light in the app's own Settings, then back to Dark; macOS appearance untouched) with a ScreenCaptureKit recorder
    of the app's windows, window 1511×895 pt (same bezel scale as the 1600-wide menu picture, 1.22 px/pt); the recording's traffic lights are replaced by the picture's and its
    corners masked. A "Copy the code" menu loop was tried and dropped (too small on the page; the user agreed the row
    stays a still and one strong loop at the top is better).
    Window sizing: macOS blocks scripted resizing (no Accessibility), so it was done by dragging window edges with
    computer use (Window > Move & Resize > Top, then drag) to ~1440–1480 × 880 pt.
  - "Ask, and stay private" row `duo-open-liquid-ai.webp` (with a "Now on iPhone Duo" `.llg-callout` speech bubble above)
    and the "Every screen" row `duo-closed-dashboard.webp` + `duo-open-dashboard.webp` (the user's favourite part: keep it
    as is): iPhone Duo Night Sky bezels (`~/Downloads/Bezel-iPhone-Duo.dmg`), from the app repo's
    `iPhone Duo App Store Screenshots/Sources/{Inner,Outer}`.
  - The iPad row is unchanged. The LLG app page mirrors these rows. The "Explore …" buttons match the blue buttons' size
    (38px, 13px) but stay outlined as the secondary style (user's choice, 6 Dec 2026).
- Learn Liquid Glass site screenshots (in `assets/learn-liquid-glass/`) are raw app captures shown inside the site's
  own bezels, used on `index.html`, `learn-liquid-glass/index.html` (also JSON-LD `screenshot`) and as press downloads:
  `mac-lessons.png` (2292×1532, in `macbook-pro-m5.png`), `ipad-dashboard.png` (2064×2752 portrait, in
  `ipad-pro-m5.png`), `phone-liquid-ai.jpg` + `phone-code.jpg` (560×1216, in `iphone-17-pro-max.png`). Replace them at
  the same pixel size and aspect so the bezel fit holds (or update the `width`/`height` attributes everywhere). Replaced
  ones carry `?v=YYYYMMDD<letter>` (`phone-code.jpg` + `ipad-dashboard.png` at `20261017a`) in `index.html`,
  `learn-liquid-glass/index.html` and `press/index.html`; bump it whenever an image changes. Despite its name,
  `phone-code.jpg` shows the Morphing Transitions lesson since 17 Oct 2026; `phone-liquid-ai.jpg` is still the Sep shot
  (Liquid AI fails to answer in the simulator, so a conversation needs real hardware).
  **How they're made:** the app has a Debug-only `--marketing-capture=<name>` launch argument (`MarketingCaptureView.swift`:
  `dashboard`, `lessons`, `liquid-ai`, `code-example`, …) and `--lesson=<LiquidGlassSection raw value>` (e.g.
  `--lesson=Morphing Transitions`). Build Debug into the scratchpad, run on the iPhone 17 Pro Max simulator (1320×2868 →
  `sips -z 1216 560`, JPEG ~80) and iPad Pro 13-inch (M5) (2064×2752, used as is), status bar overridden to 9:41 via
  `simctl status_bar`. First launch after a fresh boot can take minutes and capture blank: re-check before using.
  Mac: launch the Debug Mac app with `--marketing-capture=lessons`; it opens at 1100×720. Get its window id from
  `CGWindowListCopyWindowInfo` (small Swift snippet), then `screencapture -x -l <id> mac-lessons.png` gives the
  2292×1532 transparent-shadow PNG directly. Do it yourself, never stitch or hand it to the user. All three
  (`mac-lessons.png` too) are at `?v=20261017a`.
  The finished App Store sets (with captions, not for the site bezels) are in the app repo under
  `App Store Screenshots/Final/`, `iPad App Store Screenshots/Final/`, `Mac App Store Screenshots/Final/` and
  `iPhone Duo App Store Screenshots/`; the press kit has no Learn Liquid Glass screenshot ZIP yet.
- New page → also add it to `sitemap.xml`.
- Contact is `contact@vibenode.co.uk` everywhere.

## Roulette Play Google Play launch draft (21 Dec 2026)

The Android edition (`com.juba.vroulette`, 1.2026.7 / code 9, Android 8+) is live on Google Play as of 24 Dec 2026. Its UK listing shows PEGI 18 with Simulated gambling and In-game purchases. The site displays the red PEGI 18 sign from PEGI's own site (`assets/badges/pegi-18.png`) above those content descriptors. The site adds Google Play badges on the home and Roulette pages, an Android SoftwareApplication node, and Android references in press, privacy, terms, support, legal and `llms.txt`. The existing screenshots and showreel are from iPhone; the product page labels them. The Play Console country removals were saved but intentionally not submitted during production review; check their current status before changing them.

## scripts.js

One file, small init functions called on DOM ready. Notable ones:
mobile nav + sticky header, cookie consent (`readCookieConsent`/`writeCookieConsent`),
GA4 gated behind consent (`GA4_MEASUREMENT_ID` = `G-WDLSD474GV`, only loads after opt-in; it's the "VIBENODE" property on
the user's VibeNode Google account, the *second* Chrome login (`authuser=1`), not the JojoJubah account),
`initMailtoForms` / `initAsyncForms`, `initScrollGradientRims` (scroll-driven gradient angle),
`initHomeHeroTypewriter` (items come from `data-typewriter-items`).

Analytics must stay consent-gated — don't load GA before `applyAnalyticsConsent(true)`.

## Checking work

No test suite. Verify by opening the site locally:

```bash
python3 -m http.server 8000
```

Then check `http://localhost:8000` — root-absolute paths need a server, `file://` breaks them.
Check mobile width too; the nav and hero behave differently under the mobile breakpoint.

## Related local projects

- `~/Documents/ChatGPT/Learn Liquid Glass/` — the iOS/macOS app this site markets.
  Finished App Store screenshots live in `App Store Screenshots/Final/` and
  `Mac App Store Screenshots/Final/`; its own `CLAUDE.md` covers the app itself.

## Roulette Play fairness and promise (17 Dec 2026)
- `/roulette-play/` has a **Fairness & Transparency** section (`#vroulette-fair`) before the closing App Store badge,
  three FAQs (how results are decided, can bets/chip packs change the odds, offline) mirrored in the FAQPage JSON-LD,
  an "Offline" row in At a glance, and the closing line "No ads. No tracking. No accounts. Just roulette."
  (`.closing-pledge`). The home page's Roulette section has the same closing line, linking to `#vroulette-fair`.
- Every claim was checked against the app code (1.2026.14): `RouletteGame.startSpin()` picks the result with
  `Int.random(in:)` (SystemRandomNumberGenerator) over the wheel's 37/38 pockets before the animation; no ad, analytics
  or networking code; PrivacyInfo.xcprivacy declares no tracking and no collected data; only chip packs and Game Center
  need a connection. Don't claim certification, cryptographic security or independent testing unless that changes.
- The user rejected pill badges under the hero title ("look vibe coded"); keep the promise as type, not pills.

