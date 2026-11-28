---
title: "The Pragmatic Programmer #3 — The Basic Tools"
description: "Part three of the series on The Pragmatic Programmer: plain text, the shell and your editor, version control, debugging and the engineering daybook"
date: 2026-11-28T12:53:00+01:00
tags: ["pragmatic-programmer", "books", "software-engineering", "debugging", "tools"]
lang: en
translationKey: "pragmatic-programmer-3-strumenti-di-base"
headerImage: "/images/pragmatic-programmer-3-strumenti-di-base/header.jpg"
hidden: true
---

Part three of the series on **The Pragmatic Programmer**. After [design](/en/blog/pragmatic-programmer-2-approccio-pragmatico/), the book goes down a level and talks about the tools of the trade. A craftsperson knows their tools so well they stop thinking about them; a developer should do the same.

#### 1. Plain text

Plain text is **the most durable and flexible format** there is. A proprietary binary file from twenty years ago probably won't open anymore; a text file will, with any tool, on any system. Configuration, test data, documentation, notes: if it can live in text, put it in text. This blog, for instance, is made of Markdown files.

#### 2. The shell and your editor

Master them **until you use them without thinking**. The shell is where tools combine: a `grep`, a pipe, a `sort | uniq -c`, and in ten seconds you have the answer no GUI would ever give you.

```bash
# which endpoints are failing the most today?
grep ' 500 ' access.log | awk '{print $7}' | sort | uniq -c | sort -rn | head
```

The same goes for your editor: pick one and really learn it. Every time you reach for the mouse to do something you do a hundred times a day, there's a shortcut you don't know.

#### 3. Version control

**Always. For everything.** Not just code: configuration, scripts, documentation, even personal notes. Version control is a time machine and a safety net: it lets you experiment without fear, because you can always go back.

#### 4. Debugging

Three rules, all harder than they look:

- **Fix the problem, not the blame.** Who introduced it doesn't matter; what matters is that it goes away.
- **Don't panic.** The bug isn't magic: it has a cause, and the cause can be found.
- **Reproduce the bug before fixing it.** Even better: with a failing test. If you can't reproduce it, you'll never know whether you actually fixed it.

And then there's my favourite: **"select isn't broken"**. When something doesn't work, the temptation is to blame the operating system, the compiler, the library. Almost always, though, the bug is in your code. A library used by millions of people is a far less likely suspect than what you wrote last night at 11pm.

#### 5. Text manipulation and the engineering daybook

Use **scripting languages** to manipulate text: generate repetitive code, transform data, pull information out of logs. A small script pays for itself the second time you use it.

And keep an **engineering daybook**: a place to jot down ideas, problems, decisions, weird commands that worked. I recommend it to everyone: it's the memory your brain doesn't have. Six months from now, when the same error comes back, you'll thank yourself.

#### The takeaway

The basic tools aren't glamorous: text, shell, editor, git, a notebook. But they multiply everything else. **The better you know them, the less you think about them, and the more headroom you have for the real problem.**

In the next part: [Pragmatic Paranoia](/en/blog/pragmatic-programmer-4-paranoia-pragmatica/), or how to program knowing that nobody writes perfect code.

What's your most memorable "select is broken" moment?
