# YellowForce website brief

## Purpose

Visitors should recognize the service immediately, understand what an authorized penetration test involves, choose which systems to discuss and reach the team. Write for the person responsible for a business process as well as the engineer responsible for the system behind it.

## Approved facts

- YellowForce Inc. is based in San Francisco, CA. The website is yellow-force.com. General inquiries go to info@yellow-force.com.
- YellowForce performs penetration testing for websites, web applications, APIs, cloud environments and networks. Testing can cover authentication, access controls, business logic and infrastructure.
- Engineers and certified penetration testers use Artex and CyberStrike, two offensive testing frameworks developed internally. The team holds OSCP, OSCP+, eJPT, CRTA, PT1 and CNSP certifications. The list describes the team collectively.
- YellowForce is working with Thoropass toward SOC 2 and ISO/IEC 27001 certification. Always describe this work as in progress.
- YellowForce carries $1M in cyber and tech E&O insurance through Chubb.

## Editorial guidance

- Start with a question a client can understand. Explain the business rule, who should have access and what a failure would mean. Describe the agreed scope and authorization before the test.
- Distinguish testing from scanner output with concrete examples. Explain the role of human judgment, combined weaknesses, verification, impact, reproduction steps and practical remediation.
- Label hypothetical examples clearly. Keep real client data out of copy and illustrations. Never invent results, totals, customer logos, endorsements, guarantees, deadlines or awards.
- Omit commercial offers, prices and engagement schedules. Do not promise continuous monitoring, emergency response or complete protection.
- Use concise US English and short sentence-case headings. Use ordinary hyphens only. The copy review file lives in `src/content/copy.md`. Update it with the page sources and shared partials.
- Keep the email address visible and selectable. Use the site copy button and toast. The contact page asks for a brief description without secrets or private customer data.
- Preserve the existing privacy and security contacts for formal requests, app connections and vulnerability reports. The machine-readable security contact belongs in `static/.well-known/security.txt`.

## Pages and routes

| Route | Purpose |
| --- | --- |
| `/` | Definition, scope, comparison, testing process, credentials, common questions and guides |
| `/services/` | Approach, frameworks and an illustrative report finding |
| `/coverage/` | Choose scope and see how a single task involves multiple systems |
| `/coverage/applications/`, `/coverage/apis/`, `/coverage/cloud/`, `/coverage/network/` | Questions, scenarios and test preparation for each area |
| `/about/` | Team, certifications, tools, compliance work and insurance |
| `/insights/` | Guide index |
| `/insights/scoping-a-pentest/`, `/insights/scans-and-pentests/`, `/insights/reading-a-report/` | Planning, method and remediation guides |
| `/contact/` | Plan a penetration test |
| `/security/` | Responsible disclosure for the website |
| `/integrations/`, `/privacy/`, `/terms/`, `/dpa/` | App permissions, data use, terms and processing notices |
| `/404.html` | Recovery links for missing pages |
| `/connect/microsoft/callback/` | Microsoft admin consent result |

The app homepage at `/integrations/`, the policy URLs and `/dpa/#subprocessors` are stable public references. Preserve the reviewed Google scopes, data handling and Limited Use disclosures. Coordinate revisions to those disclosures and legal terms with the responsible reviewers. Preserve the Microsoft callback route and behavior. Keep the error page and callback out of the sitemap.

The redirect map in `build.py` preserves old bookmarks on GitHub Pages. Use final destinations for all internal links. Give each new public page a route from the homepage, an accurate title and description, a canonical URL and a place in the sitemap.

## Design and delivery

Keep the amber mark, navy and paper surfaces, inset corners, floating navigation, Inter headings, Instrument Sans text and restrained light trails. Illustrations explain test boundaries or steps. Make labels readable at phone size and keep essential content available without animation.

The site uses the standard-library Python generator. Edit `src/`, `assets/` and `static/`. Preserve `static/CNAME` and `.nojekyll`. Run `python3 build.py` to regenerate the GitHub Pages tree in `docs/`. Resolve every warning. Production output must use the production security policy. Review desktop at 1440px and phones at 390px, including navigation, FAQ, copy buttons and reduced motion. See [COMPONENTS.md](COMPONENTS.md) and [tools/QA.md](tools/QA.md).
