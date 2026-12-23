# YellowForce component guide

## Page source and output

Run `python3 build.py` at the repository root. The generator rebuilds `docs/` from scratch. For an isolated local preview, use `python3 build.py --dev --out .out/preview`. Only use a development build locally. Its security policy permits local HTTP assets.

A source page starts with front matter. The path normally follows the filename, so `src/pages/coverage/network.html` becomes `docs/coverage/network/index.html`. Pages and directories starting with an underscore are skipped.

```html
---
title: Our penetration testing approach
description: How YellowForce verifies high-impact findings, helps engineers fix them and retests.
bodyclass: page-services
---
<section class="cover cover--intro on-dark" aria-labelledby="page-title">
  <div class="cover__media media" aria-hidden="true">
    <img src="/assets/img/photo/about-team.webp" data-variants sizes="100vw" alt="" loading="eager" fetchpriority="high">
  </div>
  <div class="cover__inner cover__inner--bottom">
    <p class="t-label cover__label" data-reveal="fade">( Our approach )</p>
    <h1 class="cover__title" id="page-title" data-reveal="lines">How we test.</h1>
    <p class="cover__text" data-reveal="fade" data-delay=".3">A penetration test shows what an attacker could reach. We document the impact, help your team fix the cause, and test the same path again.</p>
  </div>
</section>
<!-- include:workflow -->
<!-- include:cta -->
```

- The default layout supplies the document head, skip link, fixed navigation, main element, footer and live region. Optional front matter includes `css`, `js`, `path`, `og`, `ogtype`, `referrer`, `formatdetection`, `layout` and `sitemap`. See the generator docstring for details.
- Use root-relative links and trailing slashes for page directories. Use `data-nav-path` on navigation items to mark the current page or parent section. A source opting out with `sitemap: false` gets a noindex directive.
- Include shared markup with `<!-- include:NAME -->`. Nested paths under `src/partials/` work. Use `{{email}}`, `{{year}}`, `{{site_url}}` and `{{canonical}}` for shared values. Labels such as `( Our approach )` receive extra spacing at build time.
- The head supplies search metadata, social cards, the canonical URL, structured data and local assets. The service description in `build.py`, the shared head, the web manifest and `tools/make_icons.py` should stay in sync.

## Visual system

Use `assets/css/tokens.css` for colors, sizes and spacing, `base.css` for fonts, reset and focus, and `components.css` for shared layouts. Load page-specific CSS through the page’s front matter. The local Inter and Instrument Sans variable fonts are preloaded.

| Pattern | Use |
| --- | --- |
| `.block.gutter > .frame` | Section spacing, page gutters and a centered content width |
| `.stack`, `.section-top` | Vertical group, or section heading with a related link |
| `.split`, `.summary` | Introductory copy beside detail, stacked on phones |
| `.cover--intro`, `.domain`, `.lg-top` | Inset editorial, scope illustration or document header |
| `.on-dark` | Paper text, reversed wordmark and amber focus on a dark surface |
| `.feature`, `.example`, `.details-list` | Photo and text pairing, labeled example and definition list |
| `.article`, `.article__rail`, `.prose` | Guide or policy with related reading or contents |
| `.t-label`, `.t-statement`, `.t-lead` | Short uppercase label, definition or highlighted paragraph |
| `.text-link`, `.btn`, `.mail` | Inline navigation, primary action or email copy button |

## Reusable partials

- `nav` uses the full `logo` lockup, primary links, a contact button and a menu toggle. The menu exposes the approach and scope submenus. Tab stays in the open navigation and Escape restores focus. Primary links move into the menu below 768px. The contact button moves there below 360px.
- `scope-grid` links to the four scope pages. Three cards cover Web & APIs, Cloud environments and Networks. Web apps and APIs have separate links. Each detail page reuses the relevant canvas partial from `diagrams/`. The question and links stay visible without motion or hover.
- `comparison` pairs scan-led testing and YellowForce findings. The column labels move into each pair on phones. `workflow` is an ordered list of four steps. Attack, Explain, Fix together and Retest have separate canvas scenes with a numbered fallback.
- `credentials` lists the six tester certifications. `guides` is shared by the homepage and guide index.
- `faq` uses real buttons and labeled regions. Each control needs a unique ID and matching panel. Answers remain readable without JavaScript.
- `cta` belongs at the end of marketing pages. `footer` includes the company location and policy links. `toast` announces copy success or the manual fallback.

## Email and interactions

```html
<button class="mail" type="button" data-copy-email aria-label="Copy email address {{email}}">
  <span data-email-text>{{email}}</span>
</button>
```

The default is info@yellow-force.com. Only the contact page pairs the copy button with a direct email link and a Calendly link. For established disclosure and privacy inboxes, supply the matching `data-email` attribute. Keep the displayed address and accessible name consistent. The script tries the clipboard API, a legacy copy action and finally manual selection.

The first section uses CSS intro animations. Later `data-reveal` values are `lines`, `statement`, `fade`, `frame`, `status` and `stagger`. The latter animates direct children. `boot.js` starts the first screen and has a timeout fallback. `main.js` manages menus, disclosure panels, copying, lazy reveals and optional smooth scrolling. The homepage also uses the ticker, pause button and draggable reason cards.

`main.js` loads `streaks.js` on demand when a page includes a canvas. Each `data-streaks` value selects a scene. The parent sets the aspect ratio and the stage handles pixel density, resize and visibility. Reduced motion keeps a static frame. Keep the artwork decorative and put the explanation in adjacent HTML.

## Images and QA

Use `.media` around photographs and supply a meaningful alt attribute, empty for decoration. For a WebP, `data-variants` creates a responsive set from available widths and deduplicates equal sizes. Set `sizes` to match the actual layout. Use eager loading and high fetch priority only on the main first-screen image. The build preloads the appropriate picture branch. Only referenced WebPs are copied to the published tree. Keep credits in [CREDITS.md](CREDITS.md).

See [the QA guide](tools/QA.md) for the Playwright presets. Keep the hooks `data-qa="menu-toggle"`, `data-qa="faq"`, `data-qa="faq-toggle"` and `data-qa="button"` stable.

## Microsoft connection result

Keep `src/pages/connect/microsoft/callback.html`, `assets/css/pages/connect.css` and `assets/js/connect-callback.js` together. The Microsoft admin consent result uses the existing slash URL, a no-referrer policy, disabled automatic link detection and noindex. The script selects the generic, success or error block. It ignores query values in a frame, validates the tenant ID, writes values as text, never displays state and removes the query from the address bar. Consent must be confirmed independently of the visible success message. Keep this page free of analytics, third-party scripts, storage and forms.
