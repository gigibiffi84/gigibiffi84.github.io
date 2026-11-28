---
title: "The Pragmatic Programmer #4 — Pragmatic Paranoia"
description: "Part four of the series on The Pragmatic Programmer: defensive programming, Design by Contract, crash early, assertions and balancing resources"
date: 2026-11-28T12:54:00+01:00
tags: ["pragmatic-programmer", "books", "software-engineering", "quality", "errors"]
lang: en
translationKey: "pragmatic-programmer-4-paranoia-pragmatica"
headerImage: "/images/pragmatic-programmer-4-paranoia-pragmatica/header.jpg"
hidden: true
---

Part four of the series on **The Pragmatic Programmer**. After [the basic tools](/en/blog/pragmatic-programmer-3-strumenti-di-base/), a chapter that starts from an uncomfortable premise and draws out all its consequences.

#### 1. Nobody writes perfect code

Not you. Not me. Accepting it isn't pessimism, it's realism: if perfect code doesn't exist, the right response is to **program defensively**. Don't trust inputs, don't trust other modules, and above all don't trust yourself too much.

#### 2. Design by Contract

Every function has a contract, whether you write it down or not. You might as well write it down:

- **preconditions**: what must be true before calling it;
- **postconditions**: what it guarantees when it's done;
- **invariants**: what always stays true, before and after.

When the contract is explicit, a bug stops being "weird behaviour" and becomes "a violation": you immediately know who got it wrong, the caller or the callee.

#### 3. Crash early

**A program that stops quickly does less damage than a crippled one that corrupts data.** It sounds counterintuitive: shouldn't we try to stay up at all costs? No. An error that blows up immediately costs minutes. Corrupted data discovered three months later costs weeks.

```ts
function applyDiscount(order: Order, percent: number) {
  if (percent < 0 || percent > 100) {
    throw new RangeError(`invalid discount: ${percent}`)
  }
  // ...
}
```

The book has a lovely phrase for it: *dead programs tell no lies*. A zombie that keeps running does.

#### 4. Assertions

Use them for what **"can't happen"**. Because it will. That `default` branch of a `switch` that "will never be reached", that array that "will never be empty": an assertion costs one line and turns a silent assumption into an explicit check.

```ts
switch (status) {
  case 'paid': /* ... */ break
  case 'refunded': /* ... */ break
  default:
    throw new Error(`impossible status: ${status satisfies never}`)
}
```

In TypeScript, with `never`, the compiler even reminds you when you add a new status.

#### 5. Balance resources

**Whoever allocates a resource frees it.** Files, connections, locks, listeners, timers: the responsibility for closing them lives in the same place where you open them. When opening and closing live in different functions, sooner or later some code path skips one. `try/finally`, `using`, a `useEffect` cleanup: every language has its way, use it.

#### 6. Don't outrun your headlights

Like driving at night: don't go faster than you can see. **Take small steps, get frequent feedback.** The further ahead you try to predict the future, the more wrong you'll be. A small commit that passes CI is worth more than a big refactoring "I'll finish tomorrow".

#### The takeaway

Pragmatic paranoia doesn't mean anxiety: it means **making your mistakes visible as early as possible**. Explicit contracts, immediate crashes, assertions, managed resources and short steps. All things that move bug discovery from "in production, three months from now" to "right now, on my machine".

In the next part: [Bend, or Break](/en/blog/pragmatic-programmer-5-piegarsi-o-spezzarsi/), about writing code that adapts to change instead of breaking.

Which of these practices do you already use in your code?
