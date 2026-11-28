---
title: "The Pragmatic Programmer #5 — Bend, or Break"
description: "Part five of the series on The Pragmatic Programmer: decoupling, tell don't ask, events, transformation pipelines, inheritance and configuration"
date: 2026-11-28T12:55:00+01:00
tags: ["pragmatic-programmer", "books", "software-engineering", "design", "decoupling"]
lang: en
translationKey: "pragmatic-programmer-5-piegarsi-o-spezzarsi"
headerImage: "/images/pragmatic-programmer-5-piegarsi-o-spezzarsi/header.jpg"
hidden: true
---

Part five of the series on **The Pragmatic Programmer**. Let's start from one line:

```ts
const city = order.getCustomer().getAddress().getCity().getName()
```

If that looks normal to you, this chapter is for you. After [pragmatic paranoia](/en/blog/pragmatic-programmer-4-paranoia-pragmatica/), the book goes back to design with a simple idea: code that doesn't bend to change, breaks. Five ways to make it flexible.

#### 1. Decoupling

That line above is a **train wreck**: a chain of calls where the caller knows the internal structure of four different objects. All it takes is for `Address` to change shape, and code that has nothing to do with addresses breaks.

The antidote is **"tell, don't ask"**: don't ask an object for its data so you can decide on its behalf. Tell it what to do.

```ts
// ask: I decide, by looking inside the order
if (order.getCustomer().getTier() === 'gold') order.setDiscount(10)

// tell: the order knows how to apply its own rules
order.applyLoyaltyDiscount()
```

The less the caller knows, the less can break when things change.

#### 2. Juggling the real world

The world doesn't call your functions in order: clicks, messages, timeouts and webhooks just show up. The book lists the tools to handle it without losing your mind: **state machines, observers, publish/subscribe, streams**. The common thread is the same: whoever produces an event shouldn't know who consumes it.

#### 3. Transforming programming

Think of programs as **pipelines of transformations**: data goes in, passes through a series of steps, and different data comes out. It's the Unix shell philosophy applied to code.

```ts
const report = orders
  .filter(isCompleted)
  .map(toInvoiceLine)
  .reduce(groupByMonth, {})
```

Each step is small, testable, replaceable. And above all, it shares no state with the others.

#### 4. Inheritance with caution

The book wryly calls it the *inheritance tax*. Inheriting from a class means coupling yourself to it forever, including the details you don't care about. Prefer **interfaces, delegation and mixins**: take the behaviour you need, not the whole family tree.

#### 5. External configuration

**Parameters that change live outside the code.** URLs, credentials, thresholds, feature flags, timeouts: if changing one of those values requires a new build, you've tied to the code something that doesn't belong to it. Configuration in environment variables or external files, same code in every environment.

#### The takeaway

All five ideas are variations on [ETC](/en/blog/pragmatic-programmer-2-approccio-pragmatico/): **the fewer parts know about other parts, the easier they are to change**. Train wrecks, coupled events, deep hierarchies and hard-coded values are all ways of letting code know too much.

In the next part: [Concurrency](/en/blog/pragmatic-programmer-6-concorrenza/), the shortest chapter in the book, and one of the densest.

What's the longest train wreck you've seen in production?
