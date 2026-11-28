---
title: "The Pragmatic Programmer #8 — Before the Project"
description: "Part eight of the series on The Pragmatic Programmer: requirements are discovered, impossible puzzles, pair and mob programming, the essence of agility"
date: 2026-11-28T12:58:00+01:00
tags: ["pragmatic-programmer", "books", "software-engineering", "requirements", "agile"]
lang: en
translationKey: "pragmatic-programmer-8-prima-del-progetto"
headerImage: "/images/pragmatic-programmer-8-prima-del-progetto/header.jpg"
hidden: true
---

Part eight of the series on **The Pragmatic Programmer**. After [the habits of people who write code](/en/blog/pragmatic-programmer-7-mentre-scrivi-codice/), the book takes a step back: what happens before you write the first line? Four ideas, and the first one takes apart an expression we all use.

#### 1. Requirements aren't gathered, they're discovered

"Requirements gathering" suggests something that's already there, ready, like fruit on a tree: just reach out and pick it. It isn't like that. **Nobody knows exactly what they want at the start**, not even the client. Requirements are discovered **by working with the user**: you show them something, they react, and from their reaction you figure out what was really needed.

My favourite piece of advice in the book: sit next to the users and watch them work. A week spent watching the people who'll use the software is worth more than ten analysis meetings. And a requirement often isn't a requirement: it's a policy that holds today and will change tomorrow. Put it in configuration, not in code.

#### 2. Solving impossible puzzles

You know the puzzle where you connect nine dots with four lines without lifting your pen? It looks impossible until you realise nobody told you to stay inside the square.

The same happens in projects: **the constraint that looks insurmountable often doesn't exist**. "The legacy system can't be touched", "the client insists on that technology", "everything has to be real time". Really? Says who? List the constraints, and for each one ask whether it's real or merely assumed. **Find the real box**, not the one you drew yourself.

#### 3. Working together

**Pair programming and mob programming.** Two (or more) people on the same problem, at the same time. At first glance it looks like a waste of resources; in practice it halves the bugs, spreads knowledge and makes "only one person knows how that works" impossible. Code written in a pair has already had its code review while it was being born.

You don't have to do it all the time. Do it when the problem is hard, when someone is new, or when the decision is one that costs a lot if you get it wrong.

#### 4. The essence of agility

**Agile isn't a set of ceremonies.** It isn't the stand-up, it isn't the two-week sprint, it isn't the board with sticky notes. The authors — who, by the way, are among the signatories of the Agile Manifesto — boil it down to a loop:

1. work out where you are;
2. take the smallest meaningful step towards where you want to be;
3. evaluate where you ended up, and fix anything you broke;
4. repeat.

That's it. **If your team does all the ceremonies but not this loop, it isn't agile: it's just busy.**

#### The takeaway

Before the project there's only one important thing to understand: **you don't know enough yet**, and neither does the client. The real work is building a way to find out quickly: stay close to users, question constraints, work together, take short steps and look back.

In the next part, the last one: [Pragmatic Projects](/en/blog/pragmatic-programmer-9-progetti-pragmatici/), with teams, cargo cults and signing your work.

In your team, is agility a loop or a calendar full of meetings?
