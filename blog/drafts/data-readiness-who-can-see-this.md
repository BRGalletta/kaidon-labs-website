---
title: "The Data Readiness Question Nobody Asks: Who's Allowed to See This?"
date: "2026-12-10T10:10:16.088Z"
slug: "data-readiness-who-can-see-this"
excerpt: "Data readiness isn't just about clean data — it's about whether your AI tool respects who was already allowed to see what."
status: pending
publishAt: "2026-12-11T10:10:16.088Z"
---

Most conversations about "data readiness" focus on quality and location: is the data clean, is it structured, where does it actually live. Those questions matter. But there's a different readiness question that gets skipped far more often, usually because it's less comfortable to ask out loud: who is actually allowed to see this data, and does your AI tool respect that?

It's an easy thing to miss, because connecting a data source to an AI system *feels* like a technical step. You point the tool at a shared drive, a CRM, a support inbox, a wiki — and suddenly the AI can answer questions using everything in there. What often doesn't get examined closely enough is whether "everything in there" was ever meant to be visible to everyone who can now ask the AI a question.

## Permissions were built for humans clicking through folders, not for a system that answers questions instantly

Most access control in a typical business grew up organically. A folder got locked down because HR asked for it. A spreadsheet got shared widely because three people needed it and nobody thought to narrow it back down. Over time, those permissions reflect a rough, lived-in sense of who should see what — not a clean, enforced policy.

That looseness was tolerable when the only way to find something was to go looking for it folder by folder. An AI assistant changes that math. If it's connected to a broad set of sources and doesn't carry forward the same access boundaries, it can surface something — a salary detail, a draft termination letter, unreleased pricing, an internal post-mortem — to someone who technically had folder access but would never have stumbled onto it on their own. The AI doesn't do anything malicious here. It just does exactly what it's asked, against whatever it can see, faster and more thoroughly than a person browsing by hand ever would.

## This isn't a reason to avoid AI — it's a reason to ask one extra question early

The fix isn't complicated, and it doesn't require slowing a project down to a crawl. It just means adding one question to the data readiness conversation, right alongside the usual "is this data clean and current": does this AI tool honor existing permissions, or does it see everything indiscriminately once it's connected?

Some tools do this well — they check the requesting user's existing permissions before answering, so the AI only surfaces what that person could already see on their own. Others don't make that distinction at all; connecting a source means the AI can see and use all of it, for anyone who can reach the tool. Knowing which kind you're deploying changes how you scope the connection. Sometimes the right move is a narrower rollout — connecting only the sources that are already appropriate for the intended audience — rather than waiting to solve access control everywhere before starting anywhere.

## A short, practical gut check

Before connecting any data source to an AI tool, it's worth running through a few plain questions:

- If every person with access to this tool could ask it anything, is there anything in the connected sources they shouldn't see the answer to?
- Does the tool check permissions per user, or does a connection grant blanket visibility to everyone who uses it?
- Are there sources — HR records, legal drafts, unreleased financials — that should simply stay out of the first connection, even if they'd eventually be useful?
- Who's responsible for noticing if that access picture changes six months from now, after someone adds a new source or a new user?

None of this requires solving your organization's access control from scratch. It just means treating "who can see this" as part of data readiness, not a separate problem for later. Projects that skip this question tend to find out about it the hard way — not through a dramatic breach, but through a quieter, more awkward moment where someone sees something they weren't supposed to, and trust in the whole system takes a hit that's hard to walk back.

Getting this right the first time is a lot cheaper than fixing it after the fact. If you're scoping an AI project and want a second set of eyes on how access and permissions should factor into the plan, [book a short call](https://calendly.com/brian-kaidonlabs/30min) or [reach out](/#contact) — it's a quick conversation that can save a much harder one later.
