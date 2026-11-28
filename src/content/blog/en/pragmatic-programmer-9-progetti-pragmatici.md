---
title: "The Pragmatic Programmer #9 — Pragmatic Projects"
description: "Final part of the series on The Pragmatic Programmer: pragmatic teams, cargo cults, a starter kit with tests and automation, delighted users, signed work"
date: 2026-11-28T12:59:00+01:00
tags: ["pragmatic-programmer", "books", "software-engineering", "team", "automation"]
lang: en
translationKey: "pragmatic-programmer-9-progetti-pragmatici"
headerImage: "/images/pragmatic-programmer-9-progetti-pragmatici/header.jpg"
hidden: true
---

Ninth and final part of the series on **The Pragmatic Programmer**. After [what happens before the project](/en/blog/pragmatic-programmer-8-prima-del-progetto/), the book widens its view from the individual developer to the team and the whole project. Five ideas, and a story worth telling.

#### 1. Pragmatic teams

Everything the book says to the individual applies to the team too. A pragmatic team is **small and stable**: small enough to know each other, stable enough to trust each other. It doesn't tolerate **broken windows** — [remember part one](/en/blog/pragmatic-programmer-1-filosofia-pragmatica/)? — and doesn't let itself be slowly boiled like the frog. It **communicates** a lot, outward too, and **ships often**: not once a quarter, but whenever there's something useful.

#### 2. Coconuts don't cut it

Here's the story. During World War II, on some Pacific islands, the inhabitants saw planes land loaded with goods. When the war ended, the planes disappeared. So they built runways, wooden control towers, headsets made of **coconuts**, and waited. The planes never came.

It's the **cargo cult**, and in software we practise it more often than we admit: we adopt stand-ups because Spotify does, microservices because Netflix uses them, OKRs because Google uses them. **Copying the rituals of successful people doesn't work if you don't understand why they do them.** Context is everything: what works for a ten-thousand-developer company can sink a team of five.

#### 3. Pragmatic starter kit

If I had to pick three things to have in every project from day one, the book already has the list:

- **version control** (yes, [again](/en/blog/pragmatic-programmer-3-strumenti-di-base/));
- **ruthless, automated testing**: unit, integration, end-to-end, and any bug found by hand immediately becomes a test;
- **full automation of build and deploy**: if a step is manual, sooner or later someone will forget it.

This blog, in its small way, works like that: a push to `main` and GitHub Actions builds and publishes. No manual steps, no "hang on, I'll upload it".

#### 4. Delight your users

**The goal isn't the code, it's the value it produces.** Users don't want software: they want their problem to go away. The book suggests a question to ask at the start of every project: *how will you know this project was a success, a month after it's done?* The answer is rarely about technology.

#### 5. Sign your work

Medieval craftspeople signed their work. The pragmatic programmer does the same: **be proud of what you deliver, and take responsibility for it**. Not out of ego, but because your name on the work reminds you that someone on the other side will use it.

And this is where the series comes full circle: it started with "it's your career, and your work", and ends with a signature. **Responsibility** at the beginning and at the end.

#### The takeaway

A pragmatic project doesn't come from a framework or a copied methodology: it comes from a small team that knows why it does what it does, automates everything that can be automated, measures success through its users and puts its name on what it delivers.

That wraps up the nine parts. In the next and final post I'll sum it all up: what's left of the whole book, in four words.

Which "coconut" have you seen adopted without anyone understanding why?
