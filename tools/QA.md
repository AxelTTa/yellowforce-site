# YellowForce visual QA

Run commands from the repository root. The static build uses Python’s standard library. The screenshot tool also needs Pillow, Playwright and its Chromium browser.

## Local preview

```sh
python3 build.py --dev --out .out/preview
python3 -m http.server 8787 --bind 127.0.0.1 --directory .out/preview
```

This keeps the development security policy separate from the production files. For the final build run `python3 build.py` without flags. Production uses an HTTPS upgrade directive, so Safari may try to fetch local HTTP assets over HTTPS.

## Screenshot set

```sh
python3 tools/shoot.py --preset ours qa/ours
python3 tools/shoot.py --preset ours qa/phone --widths 390 --mobile
python3 tools/shoot.py --preset ours qa/reduced --reduced-motion --only home,work,coverage,applications,apis,cloud,case,contact,404
```

The standard preset covers the 20 source pages at 1440x900 and 390x844 plus menu, FAQ and hover states. Use `--only` to select names from the table. The tool writes full-page images and slices into the named folder. It waits for fonts, scrolls through reveal triggers and reports clipped text, hidden elements and empty canvases. Text in the draggable carousel is checked against each slide. Review warnings individually, including potential clipping in sticky or animated content.

| Capture names | Routes |
| --- | --- |
| home, about, contact | `/`, `/about/`, `/contact/` |
| work, coverage | `/services/`, `/coverage/` |
| applications, apis, cloud, case | The four scope pages under `/coverage/`, with case for network |
| journal, note, scans, report | `/insights/` and the guides on scoping, scanning and reporting |
| integrations, security, privacy, terms, dpa | Matching top-level page paths |
| 404, callback | `/404.html` and `/connect/microsoft/callback/` without parameters |
| home-menu, home-faq, home-hover | Open navigation, first FAQ answer and closing contact link |

The existing reference captures use the same short filenames. Compare saved captures with `python3 tools/sidebyside.py --pairs qa/ref qa/ours qa/compare --slice 900` when useful.

## Targeted checks

```sh
python3 tools/shoot.py http://127.0.0.1:8787/contact/ qa/contact --name contact --widths 320,390,768,1024,1440
python3 tools/shoot.py http://127.0.0.1:8787/ qa/menu --name home --state menu-scope \
  --click "[data-qa=menu-toggle]" --click "[aria-controls=menu-coverage]"
python3 tools/shoot.py http://127.0.0.1:8787/ qa/faq --name home --state faq \
  --click "[data-qa=faq-toggle]" --selector "[data-qa=faq]"
```

- Verify the hero title, service summary, button labels and contact address fit. Check nav and footer at narrow widths.
- Open each submenu with the keyboard. Tab through visible links, close with Escape and check that focus returns to the toggle.
- Check the three testing cards at phone size. Follow both links on Web & APIs. Look for an angled request stream, a cloud constellation and a network sweep. The four process illustrations should show an attack, a signal trace, a repair and a retest.
- Verify that reduced motion shows a still frame for every scene. Pause the reel, rotate the device and check that the frame remains populated. Test the carousel with arrow keys, drag and buttons.
- Check every workflow step and comparison pair at phone size. Make sure essential content is available without hovering.
- Toggle each FAQ item and check focus and expanded state. Test copy buttons with clipboard access allowed and blocked.
- Check sticky legal contents, table labels on phones and direct links such as `/dpa/#subprocessors`. Use only synthetic callback values for local tests.
- Open a legacy URL and check its canonical destination and fallback link. Keep redirects, the callback and the 404 page out of the sitemap.

## Production checks

```sh
python3 build.py
grep -rnP "[\x{2013}\x{2014}]" docs/
git diff --check
```

The build should finish with zero warnings. The grep should find no matches and exit with status 1. Confirm `docs/CNAME` matches `static/CNAME`, compare the sitemap with the public pages and inspect links, fragments and asset references before publication.
