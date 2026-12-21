# MLSC Study Groups — Session 1 presentation

Interactive, website-style presentation ("Microsoft Learn & the future of technology"), not a PowerPoint.

## Files
- `index.html` — the site: HTML + CSS + vanilla JS in one file. No build step; open it in a browser. The file is pretty-printed (the editor formats on save).
- `assets/` — `mlsc-logo.png` (MLSC logo supplied by the user: header, opening badge, closing screen), `favicon.png`, `speaker.jpg` (speaker photo).
- `assets/logos/`: official product logos for the domain slides (emblem, slide 6 cards, domain rail), one technology per domain, mapped in `DLOGO`.
  - Microsoft Foundry, App Service, Power BI, Defender for Cloud, Virtual Network and Azure DevOps come from the Azure architecture icon set (learn.microsoft.com/azure/architecture/icons, V25).
  - Power Platform comes from the Power Platform icon set (learn.microsoft.com/power-platform/guidance/icons).
  - Microsoft 365 comes from Microsoft's Fluent brand-icon CDN (res-1.cdn.office.net …/brand-icons/product/svg/m365_48x1.svg).
  - .NET comes from github.com/dotnet/brand, and the GitHub mark from primer/octicons (`mark-github-24`).
  - Slide 28 (`#s11`, student benefits) also uses `azure.svg` (Azure "A", Azure icon set), `vscode.svg` (code.visualstudio.com/brand icon pack), `github.svg` and the MLSC logo. Entries in its `B` array whose icon is `img:<path>|<name>` show a logo. Learn Student Hub, student opportunities and project building keep Lucide icons, because there's no product logo for them.
  - Toolchain logos: `copilot.svg` (primer/octicons `copilot-24`), `powershell.svg` (PowerShell/PowerShell `assets/powershell_128.svg`), `windows-terminal.svg` (microsoft/terminal `res/terminal/Terminal.svg`). Visual Studio has no official downloadable logo, so it keeps a Lucide icon.
  - Slide 37 (`#s15`, stack chips): `app-microsoft-365.png`, `app-teams.png`, `app-github.png` and `app-defender.png` are the app icons from microsoft.com/en-us/microsoft-products-and-apps (cdn-dynmedia-1.microsoft.com, the page the user picked). `azure-ai-services.svg` (Cognitive Services) and `azure-sql.svg` come from the Azure icon set. Mapped in `CL`, with Lucide fallbacks in `CI`. The Azure set has no plain Microsoft Entra logo (only feature icons), so Entra keeps a Lucide icon.
  - Microsoft's icon terms allow use in training materials. Load them with `<img>`, not inline: they reuse gradient ids. Ship this folder with `index.html`.

## Speaker (slide 3)
Rohith Dega. Every detail comes from his own GitHub Dev Days Tirupati site (devdaystirupatillm.mlscsvce.app): Microsoft Student Ambassador, GitHub Dev Days Tirupati host, keynote "Behind the AI — LLMs, RAG & GitHub Copilot", LinkedIn https://www.linkedin.com/in/rohith-dega/ (also the default speaker link and QR). LinkedIn itself blocks automated reads. Add nothing that isn't verified.
- `prompt.txt` — the full content/design spec (18 slides, 8 sections, accuracy rules). Source of truth for content. The deck now has 40: the user asked for one slide per technology domain, voucher step and toolchain stage (below). The voucher details (voucher types, five dates, campaign board) moved onto their own slide `#s9b`.
- `necessary.txt` — quality-review checklist (keep all 18 slides and 8 sections; fix visuals, controls, overflow, links).
- `README.md` — repo summary.

## Design (taken from the reference sites' CSS bundles)
- Visual identity from https://mlscstudygroups.vercel.app: winter theme. Colours: bg `#F5FBFF`, bg2 `#E8F5FC`, frost `#9CCDE8`, border `#C3DFEE`, navy `#123456`, slate `#35536E`, MS blue `#0078D4`, evergreen `#31816F`, amber `#F2A33A`. Fonts: Inter (headings 740–800, tight tracking) + JetBrains Mono. Uppercase letter-spaced tags, clouds, snowfall, pines.
- Interaction model from https://devdaystirupatillm.mlscsvce.app: full-screen slides; ←/→/Space/PgUp/PgDn/Home/End, `F` full screen, `O` overview, `Esc` closes overlays.
- Section 7 (`#s16`–`#s17`, deck positions 38–39, `data-night` on the section) switches the page to a night/aurora palette via `body.night` CSS variables.

## Code structure (index.html)
- Each slide is `<section class="slide" id="sN" data-sec="0-7" data-t="Title">`. Reveal animations use `data-r` with `--i` for stagger. Ids follow the original spec numbering (`s1`–`s18`), so an id is not the deck position: hash numbers are positions.
- Domain slides `#d1`–`#d10` sit between `#s6` and `#s7` (section 2). The script builds them from the `DOMAINS` array at the top (before `slides` is read), with accent colours from `DACC`.
- Voucher step slides `#v1`–`#v6` sit between `#s9` and `#s9b` (section 3). They're built the same way from `VSTEPS`, whose wording is split from the original voucher-flow text. `#s9` is their index, and cards and rail buttons use `data-to="vN"`, a generic jump to a slide by id.
- Toolchain stage slides `#tk1`–`#tk5` (Write, Version, Command, Deploy, Build apps) sit between `#s12` and `#s13` (section 5). They're built from `TOOLS` (the original tool facts) and `STAGES`, with logos from `TLOGO`. `#s12` is their index. `#s6` is their index: cards with `data-dom="i"` (also the rail on each domain slide) jump to `#d(i+1)`. Each has steps: title, then the learn/technology cards and the rail, then "Your first step".
- Script sections are marked `/* === S<n> ... === */`; data lives in arrays rendered with `map().join('')`. `picker()` is the shared select-and-show-detail helper.
- `fit()` scales the active slide's `.wrap` (CSS transform) so every slide fits the screen on desktop (≥900px wide), like the reference's fixed 1920×1080 stage. Phones scroll instead. Re-runs on slide change, resize and `panel()` updates. SVGs that scale with width need a `max-height`, or fit shrinks the whole slide.
- Entering a new section going forward shows a chapter card (`#curtain`, text from `SECTIONS`/`SUBS`). Any key or click dismisses it without advancing.
- Headings (`.t-hero`, `.t-head`) get an amber full stop added by script, as in the reference. Don't type the full stop in the HTML.
- Motion:
  - **Wheel and trackpad:** scrolling moves the current slide as you scroll (inline transform and opacity on `.slide`). Past 220px it calls `next()`/`prev()`, short of that it springs back, and trackpad momentum is swallowed. Scrolling inside a scrollable element (terminal, overview, a slide on a phone) scrolls that element instead.
  - **Parallax:** the script eases the CSS variables `--mx`/`--my` (mouse position) and `--deck` (deck progress). The `#clouds`, `#flakes`, `#stars`, `.aurora`, `.horizon` and hero layers `.pl0`–`.pl3` read them. Use `translate` (not `transform`) on elements that already animate `transform`.
  - **Slide transition:** a crossfade on one vertical axis. The old slide gets `.out` (plus `.back` going backwards) and fades up or down over .38s, while the new one rises in (`inF`/`inB`, .64s, .08s delay). `endOut()` clears the old slide on `animationend`, with a 520 ms fallback timer; `go()` first finishes any slide still leaving. A scroll commit doesn't reset the scrubbed slide, so it leaves from where the scroll left it. Dismissing a chapter card doesn't replay the slide entrance.
  - **Entry animation:** `.in-f`/`.in-b` are removed on `animationend` so inline scrub transforms aren't overridden.
  - **Reduced motion:** turns off the scrub and the parallax.
- Step builds (the Dev Days model; its bundle gives each slide a step count):
  - **Order:** Next, Space, Enter, ↓, scroll or a click on empty space reveals a slide's next step before moving to the next slide. Prev steps back.
  - **Config:** `PLAN` in the script sets `n` (step count) per slide and the selectors that appear at each step. Everything outside the title block that isn't listed appears at step 1. The hidden state uses the `translate`/`scale` properties (not `transform`), so revealing a step never resets an element's own transform. Decorations that should arrive with a step (like the s4 `.jline` connector) must be real elements listed in `PLAN`, not `::before` pseudo-elements, or they show at step 0.
  - **Title moment:** at step 0 the title block is lifted to the slide centre (`moment()`) and glides into place at step 1. Set `moment: false` to skip it, as slide 3 does.
  - **Demos:** `HOOK.sN(k, forward)` lets a step drive a demo. Pace stages (s7), the voucher step slides (`#v1`–`#v6`: each card appears on its own step), and AI timeline (s16) follow the step. The terminal command (s13), request trace (s15) and agent workflow (s17) run automatically at step 3, going forward only.
  - **Changing a slide's content:** update its `PLAN` entry. Step dots show next to the slide counter.
- Quiz: a riddle or quick question on every second deck position, defined in `QUIZ`, keyed by slide id, so they move with their slides if the order changes.
  - Each one adds an `aside.quiz` (amber chip, bottom-left) to its slide, outside `.wrap`, so `fit()` and step builds ignore it.
  - `Q` toggles it and `Esc` closes it. It closes on slide change, and clicks inside it never advance (capture-phase listener).
  - Riddles: `r: 1` with `ans`. Multiple choice: `o` options and `a` correct index. Answers must come from the slide's own content.
- Routing: `#slide-N` hash, or `#slide-N-S` for step S. `#s18` (the last slide) has a second "finale" state (thank-you / Q&A / QR), toggled by Next on the last slide.
- Libraries via CDN: Lucide icons (`lucide@0.460.0`), qrcodejs 1.0.0 (QR codes only render once a link is set).
- Presenter data (speaker text/photo, links, voucher campaigns, roadmap ticks) is stored in `localStorage` under `mlsc1-*` keys; links are set in Overview → "Presenter setup".

## Content rules (from prompt.txt)
- Never invent speaker details, voucher campaigns/dates, benefits, or exam requirements. Time-sensitive facts link to official pages.
- Keep learning achievements, Applied Skills and certifications clearly distinct; agents always shown with permissions + human oversight.

## Testing
No test suite. Check with headless Chrome, e.g.
`chrome --headless=new --window-size=1440,900 --screenshot=out.png "file:///d:/session1-ppt/index.html#slide-19"`
(headless Chrome's minimum window width is ~500px, so phone-width screenshots look cropped).
Combining `--force-prefers-reduced-motion` with `--virtual-time-budget` can freeze animations, so computed styles look stale. Check visuals without that flag.
Headless virtual time barely runs `requestAnimationFrame`, so to test parallax inject `requestAnimationFrame=cb=>setTimeout(()=>cb(performance.now()),16)` into `<head>` first.
Test sizes that matter: 1366×768, 1280×720 (projector), 1920×1080.

Shared copy: artifact at https://claude.ai/artifact/RHbQSubPjACvbwccCtEEmv (update it after changing index.html).
