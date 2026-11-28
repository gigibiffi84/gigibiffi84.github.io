---
title: "The Pragmatic Programmer #6 — Concurrency"
description: "Part six of the series on The Pragmatic Programmer: temporal coupling, why shared state is incorrect state, actors, processes and blackboards"
date: 2026-11-28T12:56:00+01:00
tags: ["pragmatic-programmer", "books", "software-engineering", "concurrency", "architecture"]
lang: en
translationKey: "pragmatic-programmer-6-concorrenza"
headerImage: "/images/pragmatic-programmer-6-concorrenza/header.jpg"
hidden: true
---

Part six of the series on **The Pragmatic Programmer**. After [Bend, or Break](/en/blog/pragmatic-programmer-5-piegarsi-o-spezzarsi/), the shortest chapter in the book: three ideas, but dense ones. And a sentence that alone is worth the chapter: **shared state is incorrect state**.

#### 1. Break temporal coupling

There's a kind of coupling people rarely talk about: coupling in **time**. The code assumes A happens before B, even though nobody ever decided that. It just happened to be that way so far.

The book suggests **analysing workflows** to understand what really has to happen in sequence and what can happen in parallel. A well-drawn activity diagram often reveals that half the steps "in line" are in line only out of habit.

```ts
// sequential out of habit: three waits one after the other
const user = await fetchUser(id)
const orders = await fetchOrders(id)
const prefs = await fetchPreferences(id)

// independent of each other: they can start together
const [user, orders, prefs] = await Promise.all([
  fetchUser(id), fetchOrders(id), fetchPreferences(id),
])
```

Many concurrency bugs aren't code bugs. They're **design bugs**: two parts of the system that "must" happen in an order nobody ever wrote down anywhere.

#### 2. Shared state is incorrect state

Two processes reading and writing the same memory will, sooner or later, see a half-updated state: the book's classic example is the last slice of pie sold to two customers at the same time.

Locks, semaphores and mutexes help, but they're fragile: forget one and you're done. The alternative the book prefers is **actors and processes that share no memory**: each one has its own private state and communicates only through messages. No shared memory, no race conditions on that memory. Erlang and Elixir built an entire model on it; but a system built around message queues goes in the same direction.

#### 3. Blackboards

Picture detectives working a case: nobody gives orders to anyone else, each one pins clues on a shared blackboard and reacts to what they see written there. **Blackboards coordinate independent agents** without them knowing about each other.

In software they become messaging systems, event stores, tuple spaces. And it makes me smile reading it today: with LLM-based multi-agent systems, the blackboard pattern is back in fashion. Hunt and Thomas got there first.

#### The takeaway

Concurrency is designed, not patched afterwards. **Make the order that matters explicit, remove the order that doesn't, and don't let things share memory when they shouldn't.** The rest is locks, and locks are where bugs go to hide.

In the next part: [While You Are Coding](/en/blog/pragmatic-programmer-7-mentre-scrivi-codice/), seven habits for everyday work.

How do you handle concurrency in your stack: locks, actors, message queues?
