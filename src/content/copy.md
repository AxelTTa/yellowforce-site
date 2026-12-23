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

Tell us what you want to test and what matters most to your team.

Talk to us / info@yellow-force.com

### Footer

Penetration testing for websites, web applications, APIs, cloud environments and networks.

info@yellow-force.com

Home / Approach / What we test / About / Insights / Contact

Privacy / Terms / DPA / Integrations / Security / security.txt

© {{year}} YellowForce Inc. / San Francisco, CA

## `/`

**Title** YellowForce | Penetration testing for web, APIs, cloud and networks

**Description** Certified penetration testers simulate attacks on websites, web applications, APIs, cloud environments and networks. Get verified findings and practical fixes.

**Penetration testing.**

Our certified testers find security flaws in websites, web applications, APIs, cloud environments and networks.

How we test

### ( What is a pentest? )

With your permission, our engineers simulate real attacks. We show you what an attacker could access, what’s at risk and how to fix it.

### What we test.

Explore test scope

**Websites and web apps**

User / Web app / Approval

Can a user bypass an approval or keep access after a role change?

**APIs**

Request / API / Records

Can one customer read or change another customer’s records?

**Cloud environments**

Service / Cloud role / Files

Can a service account reach private data outside its assigned role?

**Networks**

Guest / Firewall / Internal

Can someone on a guest network reach internal infrastructure?

### Why YellowForce?

Some traditional pentests stop at a scan and a compliance checklist. Our certified testers combine hands-on testing with Artex and CyberStrike, the offensive testing frameworks we built in-house.

Compare a scan and a pentest

| Scan-led pentest | YellowForce |
| --- | --- |
| A generic scanner flags potential issues. Someone still has to work out which ones matter. | We verify which flaws an attacker can exploit and show what data or actions are at risk. |
| A compliance checklist might confirm that a user has signed in. | We test business logic and check how flaws combine. Could two ordinary permissions let a buyer approve their own purchase? |
| A long PDF of scanner alerts can bury the highest risks. | We explain the impact of each confirmed issue, how to reproduce it and what to change first. |

### How we test.

See our approach

**Agree on scope.**

You identify the systems, roles and business rules that matter. Together we set the boundaries and confirm authorization.

**Simulate attacks.**

Our certified testers use Artex and CyberStrike alongside manual testing to check where those rules can break.

**Verify impact.**

We confirm what an attacker could actually do and whether separate weaknesses combine into a more serious problem.

**Explain the fix.**

We prioritize findings by impact and show your engineers how to reproduce each issue and address its cause.

### The team behind the test.

YellowForce is based in San Francisco, CA. Our penetration testers hold these certifications.

About YellowForce

OSCP / OSCP+ / eJPT / CRTA / PT1 / CNSP

**Compliance in progress**

We’re working with Thoropass toward SOC 2 and ISO/IEC 27001 certification.

**Insurance**

We carry $1M in cyber and tech E&O insurance through Chubb.

( FAQ )

### Before your test.

**What is a pentest?**

A pentest is short for a penetration test. You give a tester permission to simulate an attack on specific systems and find out which weaknesses someone could exploit.

**How do we choose what to test?**

Start with an outcome you need to prevent, such as a customer seeing another company’s invoices. We can then identify which applications, APIs and infrastructure belong in scope.

**Who performs the test?**

Certified penetration testers carry out the work. They use Artex and CyberStrike, two offensive testing frameworks built by YellowForce engineers, and investigate how your system behaves in practice.

**What does the report include?**

Each finding explains the affected system, the conditions needed for the issue to occur, the potential impact, reproduction steps and practical guidance for fixing it.

**What should I send to get started?**

A short description of the system, the roles that use it and your main concern is enough. Please leave out passwords, access keys and private customer data.

### Pentesting guides.

All insights

**Planning** How to scope a penetration test.

**Method** A scan or a pentest?

**Remediation** How to read a pentest report.

## `/services/`

**Title** Our penetration testing approach | YellowForce

**Description** How our certified penetration testers use Artex and CyberStrike to verify exploitable flaws, explain business impact and give engineers practical fixes.

( Our approach )

**How we run a penetration test.**

A good test answers a specific question. If a customer signs in with an ordinary account, for example, can they see another customer’s private records?

**Agree on scope.**

You identify the systems, roles and business rules that matter. Together we set the boundaries and confirm authorization.

**Simulate attacks.**

Our certified testers use Artex and CyberStrike alongside manual testing to check where those rules can break.

**Verify impact.**

We confirm what an attacker could actually do and whether separate weaknesses combine into a more serious problem.

**Explain the fix.**

We prioritize findings by impact and show your engineers how to reproduce each issue and address its cause.

( Our testing frameworks )

### Artex and CyberStrike.

YellowForce engineers built both offensive testing frameworks in-house. Our certified testers use them to explore the systems you authorize us to test.

Our testers bring the business context. They compare what each person should be allowed to do with what the system actually permits, then check whether separate flaws become more serious together.

Meet the team behind the tools

( Reporting )

### What you receive.

Your report puts the most consequential findings first. Each one tells your team what happened, how to reproduce it and how to fix it.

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

### Where to start.

Explore what we test

Choose a workflow that matters to your business. Then identify the website, application, API, cloud resources or network it depends on.

## `/coverage/`

**Title** Penetration testing scope | Web, API, cloud and network | YellowForce

**Description** Explore what YellowForce tests across websites, web applications, APIs, cloud environments and networks, from sign-in to infrastructure access.

( Penetration testing )

**What we test.**

Choose the systems you want to test. We look at who can get in, what they can do and where access should stop.

**Websites and web apps**

User / Web app / Approval

Can a user bypass an approval or keep access after a role change?

**APIs**

Request / API / Records

Can one customer read or change another customer’s records?

**Cloud environments**

Service / Cloud role / Files

Can a service account reach private data outside its assigned role?

**Networks**

Guest / Firewall / Internal

Can someone on a guest network reach internal infrastructure?

### Where systems meet.

A single user action can involve several systems. An invoice download might start in a web app, pass through an API and end in cloud storage.

How to scope a pentest

( Example scope )

**Who can download an invoice?**

**Web app**

Which invoices should a signed-in customer see?

**API**

Does the service check who owns the invoice before returning it?

**Cloud**

Does the storage policy keep private documents private?

**Network**

Which systems can reach the document service?

## `/coverage/applications/`

**Title** Website and web application penetration testing | YellowForce

**Description** YellowForce website and web application penetration testing. Explore how testers assess authentication, access controls and business logic.

( Penetration testing )

**Websites and web apps.**

Can a customer do something only a manager should be able to do? We test how your site handles sign-in, permissions and the rules behind important actions.

### What we check.

**Authentication**

When someone signs in, resets a password or signs out, does the site give the right person access and end it when expected?

**Access controls**

Which records and settings can a member, a manager or an administrator see and change? Does removing a role take effect throughout the app?

**Business logic**

Do approvals, account invitations and changes to an order follow the rules your business depends on?

( Example scenario )

### An invitation to a workspace.

Imagine a project owner revokes an invitation before the recipient accepts it. The invite should no longer grant access. A tester needs to understand that decision to recognize when the application ignores it.

### Planning your test.

List the sites and applications you want to test, the roles that use them and one or two tasks each role should be allowed to perform. Include any third-party services that must stay outside the test.

Our certified penetration testers use Artex and CyberStrike to support their manual tests. You get verified findings with reproduction steps and practical fixes.

Our testing approach

API testing

## `/coverage/apis/`

**Title** API penetration testing | YellowForce

**Description** YellowForce API penetration testing. Does the API recognize which person or service is making a request?

( Penetration testing )

**APIs.**

An API lets systems exchange information and request actions. We test whether it applies the right permissions to each request, even when there’s no screen in front of it.

### What we check.

**Identity**

Does the API recognize which person or service is making a request? What happens when that access should expire?

**Data boundaries**

Can one customer see another customer’s records? Does a response include private fields that the caller has no reason to see?

**Allowed actions**

Do the same approval and ownership rules apply across the website, mobile client and partner connections that use the API?

( Example scenario )

### A shared invoice service.

Consider a customer who belongs to two workspaces. They manage billing in one and have read-only access in the other. The API should honor the role in the current workspace for every billing action.

### Planning your test.

Identify the APIs, environments and clients in scope. Describe the types of callers, which records each owns and the actions reserved for administrators.

Our certified penetration testers use Artex and CyberStrike to support their manual tests. You get verified findings with reproduction steps and practical fixes.

Our testing approach

Cloud testing

## `/coverage/cloud/`

**Title** Cloud penetration testing | YellowForce

**Description** YellowForce cloud penetration testing. Does a person or service have more access than its job requires?

( Penetration testing )

**Cloud environments.**

Which people and services have access to your cloud resources? We test the permissions and infrastructure settings that determine what each identity can reach.

### What we check.

**Roles and permissions**

Does a person or service have more access than its job requires? Do permissions from several roles combine in unexpected ways?

**Storage and sharing**

Are private files accessible only to the intended people and services? Where does a sharing rule extend that access?

**Environment boundaries**

Can a development service reach production resources or a different account when those environments should be separate?

( Example scenario )

### A reporting service.

Suppose a reporting service needs a summary of completed orders. Its job doesn’t require access to the private documents behind each order. The test checks whether the assigned role respects that distinction.

### Planning your test.

Name the cloud accounts or projects you control, the environments you want to include and the resources you most need to protect. Flag any shared services or provider restrictions.

Our certified penetration testers use Artex and CyberStrike to support their manual tests. You get verified findings with reproduction steps and practical fixes.

Our testing approach

Network testing

## `/coverage/network/`

**Title** Network penetration testing | YellowForce

**Description** YellowForce network penetration testing. Which services should be reachable from outside your organization?

( Penetration testing )

**Networks.**

What can someone reach from the internet or from inside your network? We test whether access to services and infrastructure matches the boundaries you intended.

### What we check.

**External access**

Which services should be reachable from outside your organization? Are administrative interfaces restricted to the people and networks that need them?

**Internal separation**

Can a guest, employee or server reach systems in another network segment? We compare the permitted connections with the ones the business actually needs.

**Infrastructure access**

Which identities can use internal services or manage equipment? Could a permissive network rule and a weak access control compound each other?

( Example scenario )

### A guest connection.

A visitor might need internet access and a shared printer. That doesn’t mean their device should be able to reach the system your team uses to manage the printer. The test distinguishes those two kinds of access.

### Planning your test.

Identify the network ranges and services you control, the starting point for the test and the areas that should stay separate. Call out shared infrastructure and sensitive equipment that must be excluded.

Our certified penetration testers use Artex and CyberStrike to support their manual tests. You get verified findings with reproduction steps and practical fixes.

Our testing approach

Web application testing

## `/about/`

**Title** About YellowForce | Certified penetration testers

**Description** YellowForce Inc. is a San Francisco penetration testing company. Meet our engineers, their certifications and the frameworks they built.

( About YellowForce )

**Penetration testers and engineers.**

YellowForce Inc. is a penetration testing company based in San Francisco, CA.

### Our team.

Our engineers and certified penetration testers focus on websites, web applications, APIs, cloud environments and networks.

Across the team, our testers hold these certifications.

OSCP / OSCP+ / eJPT / CRTA / PT1 / CNSP

( Artex and CyberStrike )

### Built by our engineers.

We develop our own offensive testing frameworks. Artex and CyberStrike support the hands-on work of our testers.

Our testers learn what your business rules mean in practice. That’s how they can tell the difference between a legitimate action and a serious flaw, even when both look like ordinary requests.

How we test

### Compliance and insurance.

**Compliance in progress**

We’re working with Thoropass toward SOC 2 and ISO/IEC 27001 certification.

**Insurance**

We carry $1M in cyber and tech E&O insurance through Chubb.

## `/insights/`

**Title** Penetration testing guides | YellowForce

**Description** Plain-English guides to planning a penetration test, comparing scans with manual testing and making sense of the report.

( Insights )

**Pentesting guides.**

How to decide what needs testing, ask better questions and turn findings into fixes.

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

The web application lists invoices, an API retrieves them and a cloud service stores the files. If you limit the scope to the visible pages, you may leave some of the important permissions unexamined.

- List the systems involved in the task and who owns them.
- Describe the roles involved and what each one should be able to do.
- Identify the environment intended for testing and any sensitive operations to avoid.
- Mark third-party systems separately. Include them only when you have permission.

### Write a short brief.

Here’s an example of a first email for the billing scenario.

> We’re adding invoices to our customer portal. We want to check that customers only see their own documents. Our team controls the portal and its API. A separate provider handles payments, and that service is outside the test.

That’s enough to start a conversation. Keep passwords, tokens and actual invoices out of the email. Agree on authorization and boundaries before testing begins.

Explore what YellowForce tests or discuss your scope.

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

### Read the scope first.

Check which systems and roles the testers examined. If the test covered a customer portal and excluded the billing provider, its conclusions apply to the portal. A missing finding says little about an excluded system.

### Look for the evidence.

Suppose a report describes an account that still has permission to edit a project after its owner changed the account to a viewer. A useful finding should tell you what role the account started with, when the role changed, what action still worked and what should have happened instead.

Reproduction steps help engineers distinguish a confusing screen from a change that the system actually saved. That distinction can change the urgency of the fix.

### Decide what to fix first.

Look at what the affected person could reach, how many workflows rely on the same permission and whether other findings increase the impact. Assign the issue to the team that owns the rule.

### Define what “fixed” means.

In the viewer example, hiding an edit button only changes the screen. The team needs to confirm that the underlying service rejects edits from a viewer while continuing to accept edits from an editor. Those two expectations make a clear acceptance test.

See an illustrative finding with remediation guidance.

## `/contact/`

**Title** Contact YellowForce | Plan a penetration test

**Description** Email info@yellow-force.com to discuss penetration testing for your website, web application, API, cloud environment or network.

( Contact YellowForce )

**Plan a penetration test.**

Email us a short description of what you want to test. If you’re unsure where to start, tell us what you’re concerned about.

info@yellow-force.com

Copy email address

### What to include.

Please leave passwords, access keys and private customer data out of your email.

Read the scoping guide

**The system**

Which websites, applications, APIs, cloud environments or networks are you considering?

**The people**

Who uses these systems? What should each role be able to see or change?

**The risk**

What would cause the most harm if something went wrong?

Found a problem on yellow-force.com? Report a vulnerability

## `/404.html`

**Title** Page not found | YellowForce

**Description** This page could not be found. Explore penetration testing at YellowForce.

( Error / 404 )

**Page not found.**

This link may be out of date. Explore our penetration testing services or return to the homepage.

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
