# YellowForce site copy

Review the published wording here. Keep this file and the matching sources under `src/pages/` and `src/partials/` in sync. The generator reads the HTML sources. Policy text and Microsoft consent states live in their linked source files.

## Shared elements

### Navigation

Primary links in order are Approach, What we test, About, Insights and Talk to us. The menu button switches between Open menu and Close menu.

- Home (Penetration testing)
- Approach (How we test)
  - Our approach
  - Testing process
  - Artex and CyberStrike
  - What you receive
- What we test (Test scope)
  - All testing areas
  - Websites and web apps
  - APIs
  - Cloud environments
  - Networks
- About (San Francisco)
- Insights (Pentest guides)
- Contact (Plan a test)

### Email confirmation

**Email copied** followed by the address. If copying is blocked, the message reads **Select and copy this address**.

### Closing section

**Plan your pentest.**

Tell us what you need tested and what matters most to your team.

Talk to us / info@yellow-force.com

### Footer

Penetration testing for websites, web applications, APIs, cloud environments and networks.

info@yellow-force.com

Home / Approach / What we test / About / Insights / Contact

Privacy / Terms / DPA / Integrations / Security / security.txt

© {{year}} YellowForce Inc. / San Francisco, CA

## `/`

**Title** YellowForce | Penetration testing for web, APIs, cloud and networks

**Description** Penetration testing for websites, web applications, APIs, cloud environments, and networks. Our engineers verify high-impact flaws, help fix them, and retest.

**Penetration testing.**

Our certified testers find high-impact vulnerabilities in websites, web applications, APIs, cloud environments, and networks.

Our approach How we test

### ( What is a pentest? )

A pentest is a simulated attack. We show which flaws put your data or money at risk and help you fix them.

Websites / Web applications / APIs / Cloud environments / Networks / Authentication / Access controls / Business logic

### What we test.

Explore testing areas

**Web & APIs**

Can a customer change an approved payment or read another company’s invoices?

Web apps / APIs

**Cloud environments**

Can a development account reach private customer data in production?

Cloud testing

**Networks**

Could a single compromised device give someone access to your payment systems?

Network testing

### How we test.

See our approach

**Attack.**

Our engineers combine Artex, CyberStrike, and frontier AI models with hands-on exploitation to find real attack paths into your systems.

**Explain.**

We explain each verified vulnerability in plain language. You see what an attacker could reach, the business impact, and the exact steps to reproduce it.

**Fix together.**

We work directly with your engineers to find the root cause and check that the proposed patch addresses it.

**Retest.**

Once you ship the fix, we repeat the original attack to confirm the path is closed.

( Offensive testing )

### Mapping attack paths.

Our engineers use frontier models from OpenAI, Anthropic, and DeepMind alongside our own Artex and CyberStrike frameworks. We test how small flaws combine to expose customer records or bypass financial controls.

Artex + CyberStrike

### Why YellowForce?

About our team

**Certified pentesters**

Our penetration testers hold OSCP, OSCP+, eJPT, CRTA, PT1, and CNSP certifications.

San Francisco, CA

**Our own tools.**

We built Artex and CyberStrike to trace attack paths across systems. Our engineers verify each finding by hand.

**Beyond the checklist.**

A scan might confirm that a buyer signed in. We check whether a chain of small flaws lets them approve their own purchase.

**Fast turnaround.**

We get critical findings to your engineers quickly, with the evidence they need to reproduce the issue and start a fix.

**High-stakes work.**

We test for financial institutions and other high-stakes teams worldwide, focusing on who can access sensitive data or authorize a transaction.

( FAQ )

### Before your test.

**What is a pentest?**

A penetration test, or pentest, simulates an attack. Our engineers find weaknesses, prove what an attacker could do, and help you fix them.

**What makes a finding high impact?**

We look at the harm a weakness could cause. Reading another customer’s files, changing a payment, or taking control of a critical service can all carry serious consequences.

**Who performs the test?**

Our certified penetration testers use Artex and CyberStrike, the offensive testing frameworks we built in-house. They verify each finding by hand.

**What happens after the report?**

We work with your engineers on the patch. After it ships, we repeat the attack and check whether the fix holds.

**What should I send to get started?**

Tell us about the system, who uses it, and your biggest concern. Please leave out passwords, access keys, and private customer data.

**Why can’t we find much about YellowForce online?**

We’re operating in stealth while we work with early clients and partners. We keep client names and findings strictly confidential.

### Pentesting guides.

All insights

**Planning** How to scope a penetration test.

**Method** A scan or a pentest?

**Remediation** How to read a pentest report.

## `/services/`

**Title** Our penetration testing approach | YellowForce

**Description** How our certified penetration testers find high-impact vulnerabilities, explain the business risk, work with your engineers on fixes, and retest.

( Our approach )

**How we test.**

A penetration test shows what an attacker could reach. We document the impact, help your team fix the cause, and test the same path again.

**Attack.**

Our engineers combine Artex, CyberStrike, and frontier AI models with hands-on exploitation to find real attack paths into your systems.

**Explain.**

We explain each verified vulnerability in plain language. You see what an attacker could reach, the business impact, and the exact steps to reproduce it.

**Fix together.**

We work directly with your engineers to find the root cause and check that the proposed patch addresses it.

**Retest.**

Once you ship the fix, we repeat the original attack to confirm the path is closed.

( Our testing frameworks )

### Artex and CyberStrike.

Our engineers built Artex and CyberStrike to trace how weaknesses connect. We use both frameworks alongside frontier models from OpenAI, Anthropic, and DeepMind.

Our certified testers verify the result themselves. For a payment workflow, that means checking whether someone can change the amount or recipient after approval.

About our engineers

### Beyond a scan.

A scanner may flag a missing check. We show whether it lets a customer read another company’s records or move money they don’t control.

Compare a scan and a pentest

| Scan-led pentest | YellowForce |
| --- | --- |
| A generic scanner flags potential issues, leaving your team to figure out which ones actually matter. | We prove which flaws an attacker can exploit and show you the exact data or actions at risk. |
| A checklist may stop at confirming that the user signed in. | We test your business logic to see how flaws chain together. Could two ordinary permissions let a buyer approve their own purchase? |
| A long list of unverified alerts can bury the most serious risk. | We rank verified findings by impact, work on the fixes with your team, and retest. |

( Reporting )

### What you receive.

We lead with the findings that put customer data, revenue, or critical systems at risk. Each includes evidence, steps to reproduce the issue, and a practical fix.

How to read a finding

( Illustrative finding )

**An edited order keeps its approval.**

**Business rule**

A manager must approve the final amount of an order.

**Impact**

If an edit leaves the approval intact, the buyer can submit an amount the manager never reviewed.

**Reproduction**

In a test workspace, approve a sample order, then edit its amount as the buyer. Check whether the order still shows as approved.

**Remediation**

Tie approval to the exact version the manager reviewed. Require a fresh approval when the amount changes.

### After the patch.

Explore what we test

For the order above, we check that a changed total requires fresh approval and that an unchanged order still goes through. Both outcomes matter to your business.

## `/coverage/`

**Title** What we test | Web, API, cloud and network penetration testing | YellowForce

**Description** Explore what YellowForce tests across websites, web applications, APIs, cloud environments and networks, from sign-in to infrastructure access.

( Penetration testing )

**What we test.**

An attack can start in a web app and end in cloud storage. We trace the connections that put your customers, payments, and infrastructure at risk.

**Web & APIs**

Can a customer change an approved payment or read another company’s invoices?

Web apps / APIs

**Cloud environments**

Can a development account reach private customer data in production?

Cloud testing

**Networks**

Could a single compromised device give someone access to your payment systems?

Network testing

### Where systems meet.

Our certified testers use Artex and CyberStrike alongside frontier models from OpenAI, Anthropic, and DeepMind. We check by hand whether a chain of small flaws lets one customer read another’s invoices.

How we test and retest

( Example attack path )

**Who can download an invoice?**

**Web app**

Which invoices should a signed-in customer see?

**API**

Does the service check who owns the invoice before returning it?

**Cloud**

Who can open the stored document directly?

**Network**

Which systems can reach the document service?

## `/coverage/applications/`

**Title** Website and web application penetration testing | YellowForce

**Description** Penetration testing for websites and web applications. We test sign-in, access controls, and business logic for flaws that put customer accounts and payments at risk.

( Penetration testing )

**Websites and web apps.**

Can an ordinary user authorize a payment that needs a manager’s approval? We test sign-in, account recovery, access controls, and the business rules behind high-value actions.

### What we check.

**Authentication**

When someone signs in, resets a password or signs out, does the site give the right person access and end it when expected?

**Access controls**

Which records and settings can a member, a manager or an administrator see and change? Does removing a role take effect throughout the app?

**Business logic**

Do approvals, account invitations and changes to an order follow the rules your business depends on?

( Example scenario )

### A revoked invitation.

Imagine an invitation still works after a project owner cancels it. A former contractor could open the workspace and read confidential client files.

### Fixing the cause.

We show which files the invitation exposes and whether the same flaw affects other workspaces. We help your team fix how invitations are revoked, then check both canceled and valid invitations again.

Our testing approach

API testing

## `/coverage/apis/`

**Title** API penetration testing | YellowForce

**Description** API penetration testing for unauthorized access to customer data, billing changes, and broken permissions across accounts.

( Penetration testing )

**APIs.**

An API connects your apps to the records and actions behind them. We test whether someone can see another customer’s data or change a transaction they don’t own.

### What we check.

**Identity**

Does the API recognize which person or service is making a request? What happens when that access should expire?

**Data boundaries**

Can one customer see another customer’s records? Does a response include private fields that the caller has no reason to see?

**Allowed actions**

Do the same approval and ownership rules apply across the website, mobile client and partner connections that use the API?

( Example scenario )

### Two companies, one user.

Suppose someone manages billing for one company and has read-only access to another. If the API mixes up those roles, they could redirect a refund from the second company.

### Fixing the cause.

We identify the accounts and actions at risk. After your team corrects the permission check, we verify that the user can still manage refunds for their own company and only view them in the other.

Our testing approach

Cloud testing

## `/coverage/cloud/`

**Title** Cloud penetration testing | YellowForce

**Description** Cloud penetration testing for risky combinations of permissions, exposed infrastructure, and unauthorized access to sensitive production data.

( Penetration testing )

**Cloud environments.**

We trace how cloud roles, service accounts, and infrastructure settings combine. Could access to a development tool put production data within reach?

### What we check.

**Roles and permissions**

Does a person or service have more access than its job requires? Do permissions from several roles combine in unexpected ways?

**Storage and sharing**

Are private files accessible only to the intended people and services? Where does a sharing rule extend that access?

**Environment boundaries**

Can a development service reach production resources or a different account when those environments should be separate?

( Example scenario )

### A reporting service.

Suppose a reporting service needs only order totals. Overlapping permissions might also give it access to private customer documents stored with those orders.

### Fixing the cause.

We identify which permissions work together to expose private files. We help narrow the service’s access, then check that it can still produce reports while the underlying documents stay private.

Our testing approach

Network testing

## `/coverage/network/`

**Title** Network penetration testing | YellowForce

**Description** Network penetration testing for exposed infrastructure and paths from compromised devices to critical internal services.

( Penetration testing )

**Networks.**

We test which services are exposed to the internet and how far an attacker could move from one compromised device toward critical infrastructure.

### What we check.

**External access**

Which services should be reachable from outside your organization? Are administrative interfaces restricted to the people and networks that need them?

**Internal separation**

Can a guest, employee or server reach systems in another network segment? We compare the permitted connections with the ones the business actually needs.

**Infrastructure access**

Which identities can use internal services or manage equipment? Could a permissive network rule and a weak access control compound each other?

( Example scenario )

### A guest connection.

A visitor needs internet access and a shared printer. If the guest network also reaches the printer’s management service, a device meant for visitors could put internal systems at risk.

### Fixing the cause.

We distinguish a reachable service from one an attacker can actually control. We help your engineers isolate management access, then check that visitors can still print without reaching administrative functions.

Our testing approach

Web application testing

## `/about/`

**Title** About YellowForce | Certified penetration testers

**Description** YellowForce Inc. is a San Francisco penetration testing company. Meet our engineers, their certifications and the frameworks they built.

( About YellowForce )

**Certified pentesters.**

YellowForce Inc. is a penetration testing company based in San Francisco, CA.

### Our team.

Our certified penetration testers work with financial institutions and other teams worldwide that handle sensitive data or move money.

We test the business rules your customers rely on, from who can see a balance to who can approve a transfer.

OSCP / OSCP+ / eJPT / CRTA / PT1 / CNSP

( Artex and CyberStrike )

### Our testing tools.

We built Artex and CyberStrike to follow attack paths across web applications, APIs, cloud environments, and networks. Frontier models from OpenAI, Anthropic, and DeepMind help us analyze what we find.

Our engineers verify the impact by hand. Can a buyer change a payment after approval? Could a former employee still see payroll? We work with your team on the fix and test it again.

How we test

## `/insights/`

**Title** Penetration testing guides | YellowForce

**Description** Plain-English guides to planning a penetration test, comparing scans with manual testing and making sense of the report.

( Insights )

**Pentesting guides.**

Decide what to test, compare a scan with a pentest, and turn a report into a plan for fixing the issues.

**Planning** How to scope a penetration test.

**Method** A scan or a pentest?

**Remediation** How to read a pentest report.

## `/insights/scoping-a-pentest/`

**Title** How to scope a penetration test | YellowForce

**Description** Choose the systems, roles and business rules for a useful penetration test. Start with a question you want answered.

Insights / Planning

**How to scope a penetration test.**

( More guides )

A scan or a pentest?

How to read a pentest report.

“Test our website” could mean a public home page, a customer portal or the entire service behind both. Before you list URLs, write down the outcome you want to prevent.

### Start with a question.

Suppose your team is adding a billing area. A useful question might be, “Can an employee of one customer see another customer’s invoices?” That tells the tester who is using the system, what they want to do and which information matters.

It also gives you a way to decide what belongs in the test. The billing area matters. A separate marketing site might have little bearing on this particular question.

### Follow the work across systems.

The web application lists invoices, an API retrieves them and a cloud service stores the files. Looking only at visible pages can miss a gap in how the API checks ownership.

- List the systems involved in the task and who owns them.
- Describe the roles involved and what each one should be able to do.
- Identify the environment intended for testing and any sensitive operations to avoid.

### Write a short brief.

Here’s an example of a first email for the billing scenario.

> We’re adding invoices to our customer portal. We want to check that customers only see their own documents. Our team controls the portal and its API. A separate provider handles payments, and that service is outside the test.

That’s enough to start a conversation. Keep passwords, tokens and actual invoices out of the email.

Explore what YellowForce tests or talk to our engineers.

## `/insights/scans-and-pentests/`

**Title** A scan or a pentest? | YellowForce

**Description** See where vulnerability scanning helps and where a penetration tester needs business context to recognize a flaw.

Insights / Method

**A scan or a pentest?**

( More guides )

How to scope a penetration test.

How to read a pentest report.

Imagine a purchasing system where a manager must approve every order. A scan might identify an outdated component in the application. But how would it know whether managers are allowed to approve their own purchases?

### What a scan can tell you.

A vulnerability scanner checks for patterns it recognizes, such as a known software issue or an exposed setting. The result is a list of things to investigate. The person reviewing it still has to decide whether each item affects the system as it’s actually used.

### What a person brings to the test.

In the purchasing example, an employee may be a manager too. The system might correctly recognize both roles. Whether that person should be allowed to approve their own order depends on a business rule.

A penetration tester asks the people who own the process how it should work, compares those expectations with actual behavior and checks the consequences of any mismatch.

### Why combinations matter.

Consider two permissions that sound reasonable in isolation. Buyers can edit a draft. Managers can release an approved order. If a buyer’s edits can change the total after approval, the manager may release an amount they never reviewed.

The useful finding explains how the steps fit together, what the business could lose and which rule needs to change. A list of individual permissions alone doesn’t answer those questions.

### Choose by the question.

If you need to check for a known issue across similar systems, a scan can help. If you need to know whether someone can bypass a specific control, ask for a penetration test that includes the relevant roles and workflows.

See how our certified testers use Artex and CyberStrike to support manual testing.

## `/insights/reading-a-report/`

**Title** How to read a pentest report | YellowForce

**Description** Turn a penetration testing finding into a decision about impact, ownership, remediation and verification.

Insights / Remediation

**How to read a pentest report.**

( More guides )

How to scope a penetration test.

A scan or a pentest?

Start with the business consequence. If the report says “broken access control,” ask who can do what, to whose data, and under which conditions. The answer gives a team more to act on than a severity label alone.

### Identify the affected users.

Check whether the finding affects one role, every customer account, or an entire service. That distinction helps you decide who should work on the fix.

### Look for the evidence.

Suppose a report describes an account that still has permission to edit a project after its owner changed the account to a viewer. A useful finding should tell you what role the account started with, when the role changed, what action still worked and what should have happened instead.

Reproduction steps help engineers distinguish a confusing screen from a change that the system actually saved. That distinction can change the urgency of the fix.

### Decide what to fix first.

Look at what the affected person could reach, how many workflows rely on the same permission and whether other findings increase the impact. Assign the issue to the team that owns the rule.

### Define what “fixed” means.

In the viewer example, hiding an edit button only changes the screen. The team needs to confirm that the underlying service rejects edits from a viewer while continuing to accept edits from an editor. Retest both roles after the patch ships.

See an illustrative finding with remediation guidance.

## `/contact/`

**Title** Contact YellowForce | Plan a penetration test

**Description** Book a 30-minute call or email info@yellow-force.com to discuss penetration testing for your website, web application, API, cloud environment or network.

Contact YellowForce

**Talk to us.**

Tell us what’s at risk and we’ll help you decide where a penetration test will be most useful.

Book a 30-minute call

info@yellow-force.com

### What happens next.

**Talk through the risk.**

On a short call, we’ll ask who uses your system and what could go wrong for them.

**Choose what to test.**

We’ll help you pick the systems, user roles, and actions that matter most, like approving a payment.

**Test, report, and retest.**

We verify the impact, show your engineers how to reproduce and fix each issue, then check the patch.

We keep client names and findings confidential. Please leave passwords, keys, and customer data out of email.

Report a site vulnerability

## `/404.html`

**Title** Page not found | YellowForce

**Description** This page could not be found. Explore penetration testing at YellowForce.

( Error / 404 )

**Page not found.**

This link may be out of date. Head home or see what we cover in a penetration test.

Home

What we test

## `/integrations/`

**Title** Integrations for penetration testing | YellowForce

**Description** How client administrators authorize access for penetration testing and how YellowForce handles data from connected systems.

See the [full text in integrations.html](../pages/integrations.html).

Integrations. For a penetration test, your administrator can authorize YellowForce to review settings and permissions in the systems you include in scope. Connections are read-only by default.

- How YellowForce connects to your systems.
- Google Workspace and Google Cloud.
- Microsoft (Entra ID, Microsoft 365, Defender, Azure).
- AWS.
- GitHub.
- Cloudflare.
- Questions.

## `/security/`

**Title** Security and responsible disclosure | YellowForce

**Description** How to report a vulnerability in yellow-force.com, the scope of our disclosure policy and how to contact YellowForce about penetration testing.

See the [full text in security.html](../pages/security.html).

Report a vulnerability.

- In scope.
- Out of scope.
- How to report.
- What we ask.
- What we promise.
- Rewards.
- Machine-readable.

## `/privacy/`

**Title** Privacy policy | YellowForce

**Description** How YellowForce handles website visits, inquiries, test evidence and data accessed during an authorized penetration test.

See the [full text in privacy.html](../pages/privacy.html).

Privacy policy.

- The short version.
- Who we are.
- Part 1: This website and people who contact us.
- What we collect.
- How we use it.
- Who else sees it.
- How long we keep it.
- Do Not Track.
- Part 2: Client data for penetration testing.
- Our role.
- How we connect.
- What we access.
- What we use it for.
- Testing permissions.
- Who can see it.
- How we use AI.
- Where it is stored.
- How long we keep it.
- How we protect it.
- Google user data.
- Microsoft data.
- How to remove our access.
- If you work for one of our clients.
- Applies to both parts.
- Your rights.
- California.
- EU, UK and Switzerland.
- International transfers.
- Children.
- Changes.
- Contact.

## `/terms/`

**Title** Terms of service | YellowForce

**Description** Terms for using yellow-force.com and engaging YellowForce Inc. for authorized penetration testing.

See the [full text in terms.html](../pages/terms.html).

Terms of service.

- The short version.
- 1. Who we are.
- 2. How these terms fit with your agreement.
- 3. The website.
- 4. Our services.
- 5. Acceptable use.
- 6. Your responsibilities.
- 7. Our access to your systems.
- 8. Authorized testing.
- 9. Confidentiality.
- 10. Data and ownership.
- 11. Fees.
- 12. No guarantee of security.
- 13. Limitation of liability.
- 14. Indemnity.
- 15. Term, suspension and termination.
- 16. When the engagement ends.
- 17. Changes to these terms.
- 18. Governing law and courts.
- 19. General.
- 20. Contact.

## `/dpa/`

**Title** Data processing addendum | YellowForce

**Description** How YellowForce Inc. processes personal data during authorized penetration testing, including client instructions, safeguards and subprocessors.

See the [full text in dpa.html](../pages/dpa.html).

Data processing addendum.

- The short version.
- 1. What this is.
- 2. Definitions.
- 3. Roles and scope.
- 4. Instructions.
- 5. Our people.
- 6. Security.
- 7. Subprocessors.
- 8. Helping you.
- 9. Security Incidents.
- 10. Return and deletion.
- 11. Audits.
- 12. International transfers.
- 13. CCPA service provider terms.
- 14. Google and Microsoft data.
- 15. Liability and order of documents.
- Annex 1: Description of processing.
- Annex 2: Security measures.
- Annex 3: Subprocessors.

## `/connect/microsoft/callback/`

**Title** Microsoft connection | YellowForce

**Description** This page completes the Microsoft connection for YellowForce clients.

See the [full text in connect/microsoft/callback.html](../pages/connect/microsoft/callback.html).
