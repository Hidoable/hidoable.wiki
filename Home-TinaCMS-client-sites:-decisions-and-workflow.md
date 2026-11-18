How Doable builds and runs client websites on TinaCMS: the decisions we've made, who does what, and the day-to-day workflow for site changes.

> **Blogs:** the blog workflow (drafts, publishing, scheduling) hasn't been decided yet. This page will be updated when it is.

- **Step-by-step setup and troubleshooting:** [TinaCMS workflow guide](https://github.com/TheSoulPad/hidoable/blob/main/docs/tinacms-workflow.md) (the runbook: setup order, keys, indexing errors, token rotation)
- **First client:** Vanessa Romance Counseling ([repo](https://github.com/TheSoulPad/vromance_counseling), epic [#1](https://github.com/TheSoulPad/vromance_counseling/issues/1))
- **Demo:** the [therapy practice demo](https://github.com/TheSoulPad/hidoable/tree/main/demos/therapy-practice)

---

## Decisions

### Firm studio decisions (every client site)

| Decision | What it means | Decided |
| --- | --- | --- |
| **TinaCMS is our CMS** | Clients edit by clicking the text on their own page, with a live preview, and log in with email. No GitHub account needed. Chosen over Keystatic, Sveltia and Pages CMS because client comfort beats fit with our stack. | 2026-11-16 |
| **Client edits commit straight to `main`** | When the client presses Save, TinaCloud commits to `main` and Netlify publishes about a minute later. No editorial workflow, no PRs, no review step for content. `main` is protected, and the TinaCloud GitHub app is on the bypass list. | 2026-11-18 |
| **The exception is for content saved in the CMS only** | Our code, design and content-model (schema) changes still go through a branch and a PR, every time. | 2026-11-18 |
| **Seats: the client plus one studio owner** | Fits TinaCloud's free plan (2 users per project). No other invites. If the client wants more seats, the client pays for the upgrade. | 2026-11-18 |
| **Doable owns the TinaCloud project** | It sits under Doable's account, like the repo sits in our GitHub org. The client is invited as a collaborator with the **editing role, not admin**: they can edit and save, but can't change settings, tokens or users. | #43 |
| **Handover on request** | Repo, TinaCloud project and Netlify keys move to the client together (contract section 6). | #43 |

### How we build every client site

- **Stack:** Astro (static output), plain CSS, no UI framework. Hosted on Netlify. Tests with Playwright, and CI runs lint, type-check and tests on every PR.
- **Repo rules:** each client gets their own repo in our org, with an `AGENTS.md` copied from hidoable and adapted. Never commit code to `main`. Branch from the latest `main`, rebase, then squash and merge. Secrets live only in `.env` and Netlify.
- **Work tracking:** GitHub issues with the `client` label, a priority (`p0` must ship for launch, `p1`, `p2`), type labels, and one epic per site.
- **Speed budget:** every page under 300 KB before any video, largest content shown within 2.5 s on 4G, Lighthouse 95+ on mobile. A Playwright test fails CI if a page goes over. Images always go through Astro's `<Picture>` (AVIF/WebP). Third-party scripts load late or on click only.
- **Deploy previews:** PR previews build Tina in local mode (TinaCloud only indexes `main`). The pages render, but the editor only works on the live site.
- **The client's copy is theirs.** We fix typos only. Anything unclear goes into a client follow-ups issue, not a quiet rewrite.

### Extra rules for therapy and health practices

- **No forms of our own that collect free-text health details.** Booking and contact go through the practice's HIPAA-compliant portal (e.g. SimplePractice).
- **No testimonials.** Counselor ethics codes generally prohibit asking clients for them.
- **A crisis line on every page** ("In crisis? Call or text 988") and a note that the site isn't monitored for emergencies.
- **A Good Faith Estimate notice and a privacy policy**, drafted by us and approved by the client (we don't give legal advice).
- **No analytics or trackers** without the owner's OK.

---

## Who does what

| Task | Client | Doable |
| --- | --- | --- |
| Edit text and swap photos on existing pages | ✅ in TinaCMS, goes live on Save | Only on request |
| New pages, sections or layouts | Asks us | ✅ branch and PR |
| Design, styling, navigation | Asks us | ✅ branch and PR |
| New fields in the editor (schema changes) | Asks us | ✅ branch and PR, migrating existing content |
| Undo a bad save | Tells us | ✅ revert the commit on GitHub |
| Domain, hosting, TinaCloud settings | — | ✅ |

---

## Website workflow

### 1. Kickoff: brief to tickets
1. Read the client's brief. List every page and component, from the hero down to the footer.
2. Collect everything unclear or wrong in the brief (broken links, contradictions, missing assets) as questions for the client.
3. File an epic plus one issue per component, labelled `client`, with priorities working back from the launch date.

### 2. Setup
1. Create the repo in our org. Scaffold Astro with CI, tests, `AGENTS.md` and a stub for every page.
2. Connect Netlify (deploy previews on) and protect `main`.
3. Add TinaCMS (one-time steps in the [workflow guide](https://github.com/TheSoulPad/hidoable/blob/main/docs/tinacms-workflow.md)). Add the TinaCloud app to `main`'s bypass list.

### 3. Build
- Each ticket gets its own branch and PR from the latest `main`, with Playwright tests in the same PR.
- **Put copy into Tina content files from the start,** not hard-coded in pages, so the client can edit everything we build.
- Expect commits on `main` from the client once they're editing. Pull before branching and rebase before merging. **Never revert or overwrite their content commits.** If a PR touches a file they edited, their version wins.

### 4. Content model rules
- Plain-language field labels and hints ("Photo description (read aloud to blind visitors)", not "alt").
- One document per page, split into labelled sections, so the client can't delete a page by accident.
- Rich text is stored as markdown strings.
- **Never rename or remove a field that holds client content** without migrating it in the same PR.
- Point Tina's media folder somewhere Astro optimizes images (not `public/`), so a client's 3 MB photo can't break the speed budget. Video never goes through Tina uploads.

### 5. Launch
1. Accessibility and performance audit against the speed budget.
2. Netlify production. Point the domain's DNS records at Netlify (leave the domain at its registrar). Write down existing MX/TXT records first so email keeps working. HTTPS is automatic.
3. Redirect the old site's URLs.
4. Invite the client to TinaCloud (editing role) and run a 30-minute training: log in, click to edit, save, wait a minute, see it live.

### 6. After launch
- The client edits freely. Each save goes live in about a minute and is in Git history.
- Code changes still go through PRs.
- The studio seat stays with one owner. On handover, move the repo, the TinaCloud project and the keys together, and rotate the token.

---

## Open questions (not decided yet)

- **Speed budget as a studio default.** It's set for the first client. Make it the default for every client site?
- **Netlify account.** The workflow guide puts each live site in the client's own Netlify account. Confirm that's the default, or keep sites under Doable until handover?

_Last updated: 2026-11-18_
