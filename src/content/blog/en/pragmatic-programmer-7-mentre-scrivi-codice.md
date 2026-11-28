---
title: "The Pragmatic Programmer #7 — While You Are Coding"
description: "Part seven of the series on The Pragmatic Programmer: instinct, programming by coincidence, big-O, refactoring, testing, security and naming"
date: 2026-11-28T12:57:00+01:00
tags: ["pragmatic-programmer", "books", "software-engineering", "refactoring", "testing"]
lang: en
translationKey: "pragmatic-programmer-7-mentre-scrivi-codice"
headerImage: "/images/pragmatic-programmer-7-mentre-scrivi-codice/header.jpg"
hidden: true
---

Part seven of the series on **The Pragmatic Programmer**. After [concurrency](/en/blog/pragmatic-programmer-6-concorrenza/), the chapter closest to the keyboard: seven habits for everyday work. It starts with a dialogue we've all heard, or had:

"It works." "Why?" "…"

#### 1. Listen to your lizard brain

If something feels wrong, **stop and ask yourself why**. That vague discomfort in front of a solution, that resistance to writing the next test: the book calls it the voice of your *lizard brain*, and it's experience that can't put itself into words yet. Don't ignore it. Take five minutes, sketch a prototype, explain the problem out loud. The answer often comes from there.

#### 2. Don't program by coincidence

**You need to know why the code works.** Seeing that it works isn't enough. Code that works by accident — a `setTimeout(..., 0)` that "fixes" a bug, an import order that "for some reason" matters — is a time bomb. Luck, sooner or later, changes its mind.

The warning sign is simple: if you can't explain why a change fixed the problem, you didn't fix it. You moved it.

#### 3. Algorithm speed

Reason about **complexity**, with big-O notation. You don't need formal analysis of every function, but you do need to notice when you've written a loop inside a loop over lists that will have a hundred thousand items in production.

```ts
// O(n·m): for every user I scan all the orders
users.map(u => ({ ...u, orders: orders.filter(o => o.userId === u.id) }))

// O(n+m): one pass to index, one to read
const byUser = Map.groupBy(orders, o => o.userId)
users.map(u => ({ ...u, orders: byUser.get(u.id) ?? [] }))
```

With 10 items nothing changes. With 100,000 it's the difference between a page that responds and one that times out.

#### 4. Refactoring

**Continuous, early and often.** The book uses a metaphor I love: software isn't a building, it's a **garden**. You don't build it and leave it there; you prune it, move things around, pull the weeds. Refactoring isn't a project phase to schedule separately, it's routine maintenance. And it's done with tests covering you, in small steps.

#### 5. Tests are for design

Tests **aren't just for finding bugs**. Writing a test forces you to use your code from the outside, as a client: if it's hard to test, it's hard to use. The test is your design's first user.

And try **property-based testing** too: instead of hand-writing five examples, you declare a property ("sorting twice gives the same result as sorting once") and let the framework generate hundreds of inputs trying to disprove it. It finds edge cases that would never have crossed your mind.

#### 6. Basic security

You don't need to be a security expert to avoid the biggest mistakes: **minimal attack surface, least privilege, constant updates**. Less exposed code, fewer permissions for each component, up-to-date dependencies. And secrets out of the repository, always.

#### 7. Name things well

In the carousel I left this slide without an explanation, because the title says it all. But I'll add one thing: a wrong name is worse than a generic one, because it **lies**. If a function is called `getUser` and also writes to the database, the next person to use it will trust the name. And when the meaning of something changes, its name changes too: renaming is cheap, misunderstandings are expensive.

#### The takeaway

The thread tying these seven habits together is **awareness**: knowing why the code works, what it costs, what its name promises, how easy it is to use. The pragmatic programmer doesn't code on autopilot.

In the next part: [Before the Project](/en/blog/pragmatic-programmer-8-prima-del-progetto/), where we find out that requirements aren't gathered.

Which of these habits is the hardest for you?
