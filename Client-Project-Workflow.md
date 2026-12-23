How Doable plans, builds, reviews and launches client websites with Claude, from the client's brief to launch day.

> **Adopted:** 2026-12-22. Applies to every client project.

- **Git, commit and PR rules:** [AGENTS.md](https://github.com/Hidoable/hidoable/blob/main/AGENTS.md)

---

## The six rules

| Rule | What it means |
| --- | --- |
| **1. One session per card or page** | Start a new Claude session for each card and end it when the card is done (see [Ending a session](#ending-a-session)). The board and Claude's memory carry the context. |
| **2. Review the whole page, then send one list** | Collect every change for a page before asking for any of them. Say whether each one is for this page or the whole site. |
| **3. Approve changes in batches** | Claude lists every change for a page, and one yes covers that list and nothing else. Some actions always need their own yes (see [Approvals](#approvals)). |
| **4. Show the client a rough version early** | Get the client's OK on the page list, one finished page and the missing content before polishing the rest. |
| **5. At most three cards in progress** | Anything blocked on the client moves to "Waiting on client". |
| **6. Run the same checks after every batch** | See [Checks](#checks). |

**Why:** long sessions lose detail, changes made one at a time take longer, and pages polished before the client sees them often get changed or cut.

---

## Where work is tracked

Each project has one tracker, so there's only one place to look.

| Project type | Tracker | How changes go live |
| --- | --- | --- |
| Code (Astro and TinaCMS) | GitHub issues, with one epic per site | Branch, pull request, green CI, squash and merge |
| Squarespace | Trello board | Approved batch, checks, then publish |

### Trello lists

| List | What goes in it |
| --- | --- |
| **Setup, Design, Build** | Work that's ready but not started, with the next card at the top |
| **In Progress** | Up to three cards being worked on now |
| **Waiting on client** | Cards that can't move until the client answers or sends something |
| **Testing & Launch** | Final checks, client review and launch-day tasks |
| **Done** | Cards whose "Done when" list is complete |

### Every card or issue

- A short **"Done when"** checklist.
- A due date, if it affects the launch.
- Progress notes on the most specific card. Epics hold only the status and links.
- Closed or updated **before the session ends**.

---

## Project steps

### 1. Plan
1. Read the brief and list every page and feature.
2. Send the client all questions about unclear, missing or conflicting details in one message.
3. Turn the work into issues or cards, in priority order, with a "Done when" list on each.
4. Set the launch date and the client review date.

### 2. Get an early yes
1. Build the styles and one key page.
2. Show the client that page, the full page list and a list of missing content.
3. Record their decisions on the cards before building the rest.

Mark missing copy as "Coming Soon" so the client can see what's still needed.

### 3. Build
1. Start a session and name the card.
2. Build the page.
3. Review the whole page and send one list of changes.
4. Approve the batch. Claude applies it and runs the checks.
5. Update or close the card, then end the session.

### 4. Client review
1. Walk the client through the finished site.
2. Collect their feedback in one list.
3. Turn it into cards or issues, then work through them in batches.
4. Send one email with a checkbox for every item still needed and a reply-by date.

### 5. Launch
1. Repeat every check on the real site.
2. Test forms, payments and checkout from start to finish.
3. Get the client's final OK, then publish.
4. Close the finished cards and issues, and give the client a short editing guide.

---

## Approvals

| Action | Approval needed |
| --- | --- |
| Reading or auditing a site | None |
| Edits and style changes on a Squarespace site | One yes per listed batch |
| Deleting anything | Its own yes, every time |
| Publishing | Its own yes, every time |
| Anything touching payments or the domain | Its own yes, every time |
| Pushing a branch, or opening or merging a pull request | The owner's yes (see [AGENTS.md](https://github.com/Hidoable/hidoable/blob/main/AGENTS.md)) |
| Emails | **Claude never sends them.** It writes drafts, and the owner reviews and sends them. |

---

## Checks

### Code projects

- `npm run lint`, `npm run check` and `npm test` pass before every push.
- CI is green before every merge.
- Visual changes are checked in a browser at phone width, in every theme the site has.

### Squarespace projects

After every batch:

- [ ] Phone widths of 320, 375 and 414 px, with no sideways scrolling
- [ ] The page as a logged-out visitor sees it (scripts are turned off while you're logged in)
- [ ] The compiled custom CSS loads without errors
- [ ] Links go to the right place
- [ ] Forms work

The [check script](https://github.com/Hidoable/hidoable/blob/main/scripts/squarespace-check.mjs) covers most of this list. Run it from the `hidoable` repo, with the site's address:

```bash
node scripts/squarespace-check.mjs https://example.squarespace.com
```

It's read-only and lists anything that failed. It can't tell whether a link goes to the right page, whether a form works or whether the page looks right, so check those by hand.

---

## Ending a session

Ending a session means you stop using it. You don't need to delete it.

1. Update or close the card.
2. Save any new decisions to memory.
3. Archive the session if you want it out of the sidebar. Archived sessions can be restored later.
4. Start a new session for the next card.

**Don't delete sessions.** Deleting removes the history for good, and it's useful for looking up past decisions.

---

## Session checklist

**Start**
- [ ] Name the project and the card: "[Project]: work on the Contact page card."
- [ ] Check that no more than three cards are in progress

**During**
- [ ] Send changes as one list per page
- [ ] Mark each change "this page" or "whole site"

**End**
- [ ] Checks are done
- [ ] The card is updated or closed
- [ ] Anything blocked is in "Waiting on client"
- [ ] New decisions are saved to memory
- [ ] The session is archived, not deleted
