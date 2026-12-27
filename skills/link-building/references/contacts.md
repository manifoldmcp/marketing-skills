# Finding a contact at a site

How to find the person who can add a link, a list entry or a correction at any website, and prove the address works. This is the one copy of these steps: AI citations, digital PR, lists, creators and every link job here use it. Rules on personal data and email verification in general live in [outbound](../../outbound/SKILL.md). Checked October 2026.

## Who to look for

- **Two ways in, both keyed by the site's domain.** `leads_get_domain_emails` gives verified addresses with no names. `leads_search_people` with `company_domains` and `titles` gives names and roles with no address; `leads_get_email` then finds the one you want.
- **The writer beats the inbox.** When the page names its author (a byline, an "about the author" box) and the host can read the page, look that person up first: the writer of the page adds a link faster than anyone else. On a publication, look for an editor; on a small site, the owner.
- **Small sites often have only a generic address** (`hello@`, `editor@`, `press@`). It usually reaches the owner and is fine to use.

## Steps

1. **The person first, on sites big enough to have one.** `leads_search_people` with the shortlist as `company_domains` and `titles` such as "editor", "content" and "partnerships": 12 credits per 100 rows asked for, all the sites in one call. Then `leads_get_email` with the row's `first_name`, `last_name` and `company_domain`: 7 credits on a hit. Never retry a `NoData`.
2. **The site's own address, for the rest.** `leads_get_domain_emails` with up to 20 domains per call: 1 credit a domain plus 15 for each domain that returns addresses. It returns role addresses and people's, up to 20 of each. Prefer `type: generic` rows such as `editor@` or `hello@` on a small site; a `personal` row carries no name or role, so do not guess who it is. A domain with none gets no further call: keep the row as "no contact found; use the site's contact page".
3. **Verify only an address that came from elsewhere** (a contact page, the user's list): `leads_get_email_status`, 1 credit each. Both tools above return addresses already checked. Drop `invalid`. Keep `accept_all` and mark it unproven (the server accepts anything, so nothing there can be proven). Keep `unknown` with a note: the mail server refused the check.

A typical shortlist of 20 sites costs about 12 credits for people, 70 for ten named contacts and 160 for the ten sites with only an address: about 240, more than most of the research before it. Find contacts last.

## Outreach evidence

There is no current, independent benchmark for link outreach replies. What exists:

- **8.5%** of 12M outreach emails got a reply (Backlinko with Pitchbox, 2019). Roundups in 2025 and 2026 still quote it, often credited to Authority Hacker; it is seven years old.
- **4.1%** average reply rate across 11M cold emails sent in 2024 (Hunter, State of Cold Email 2025). Campaigns to 50 or fewer recipients averaged 5.8%, campaigns to 1,000+ averaged 2.1%; campaigns with follow-ups 4.9% against 3% without; unsubscribes climb after the third follow-up. General cold email, not link outreach, but the shape holds: small, targeted lists and one or two follow-ups.
- In BuzzStream's 2026 digital PR survey (150+ practitioners), 55% follow up once and 33% twice, and 61% say relevant contacts are harder to find than a year ago. Muck Rack's 2025 journalist survey: 48% of journalists seldom or never get a relevant pitch.
- **Warm asks convert far better than cold ones.** An unlinked mention, a lost link or a correction is a one-line ask to someone who already chose to name the brand; no study measures the rate, but practitioners treat these as the highest-yield outreach there is.

Set volume from the team's hours, not the list's length: 20 well-matched sites with a reason each beat 200 scraped ones.

## The ask

- **Write copy only when the user asks**, then one short email per row (under about 120 words) that names the page, the exact place a link fits and why it helps that page's readers.
- **Never offer payment for an undisclosed link or mention**, and never agree to a fee on the user's behalf; flag the request and let the user decide (see [spam and paid links](spam-and-paid-links.md)).
- **Never send, post or fill in a form.** The deliverable is a table: site, page, domain rank, contact name, role, email, verification status, the ask in one line. If the host has an email or sequencer tool, offer to hand the table over; do not send.
- **The host keeps the table.** To track replies or rerun next month, it keeps the date and the credits spent.

## Without the connector

By hand: the site's contact or "write for us" page, the author's bio and social profiles, the masthead or staff page for a publication. Say plainly that an address guessed from a name pattern is unproven, and suggest the user verify it with whatever verifier they have before sending.
