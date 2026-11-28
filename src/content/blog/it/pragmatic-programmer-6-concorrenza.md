---
title: "The Pragmatic Programmer #6 — Concorrenza"
description: "Sesta parte della serie su The Pragmatic Programmer: accoppiamento temporale, perché lo stato condiviso è stato sbagliato, attori e lavagne"
date: 2026-11-28T12:56:00+01:00
tags: ["pragmatic-programmer", "libri", "software-engineering", "concorrenza", "architettura"]
lang: it
translationKey: "pragmatic-programmer-6-concorrenza"
headerImage: "/images/pragmatic-programmer-6-concorrenza/header.jpg"
hidden: true
---

Sesta parte della serie su **The Pragmatic Programmer**. Dopo [piegarsi o spezzarsi](/blog/pragmatic-programmer-5-piegarsi-o-spezzarsi/), il capitolo più breve del libro: tre idee, ma dense. E una frase che vale da sola il prezzo del capitolo: **lo stato condiviso è stato sbagliato**.

#### 1. Rompi l'accoppiamento temporale

C'è un accoppiamento di cui si parla poco: quello nel **tempo**. Il codice dà per scontato che A avvenga prima di B, anche se nessuno l'ha mai deciso. Semplicemente, finora è andata così.

Il libro suggerisce di **analizzare i flussi di lavoro** per capire cosa deve davvero avvenire in sequenza e cosa può avvenire in parallelo. Un diagramma di attività fatto bene rivela spesso che metà dei passi "in fila" sono in fila solo per abitudine.

```ts
// in sequenza per abitudine: tre attese una dopo l'altra
const user = await fetchUser(id)
const orders = await fetchOrders(id)
const prefs = await fetchPreferences(id)

// indipendenti fra loro: possono partire insieme
const [user, orders, prefs] = await Promise.all([
  fetchUser(id), fetchOrders(id), fetchPreferences(id),
])
```

Molti bug di concorrenza non sono bug di codice. Sono **bug di design**: due parti del sistema che "devono" avvenire in un ordine che nessuno ha mai scritto da nessuna parte.

#### 2. Lo stato condiviso è stato sbagliato

Il gioco di parole è voluto. Due processi che leggono e scrivono la stessa memoria finiranno, prima o poi, per vedere uno stato a metà: il classico esempio del libro è l'ultima fetta di torta venduta a due clienti contemporaneamente.

Lock, semafori e mutex aiutano, ma sono fragili: basta dimenticarne uno. L'alternativa che il libro preferisce sono **attori e processi che non condividono memoria**: ognuno ha il suo stato privato e comunica solo tramite messaggi. Niente memoria condivisa, niente race condition su quella memoria. Erlang ed Elixir ci hanno costruito sopra un intero modello; ma anche un sistema basato su code di messaggi va nella stessa direzione.

#### 3. Le lavagne (blackboard)

Immagina degli investigatori che lavorano a un caso: nessuno dà ordini agli altri, ognuno appunta indizi su una lavagna comune e reagisce a ciò che vede scritto. Le **lavagne coordinano agenti indipendenti** senza che si conoscano fra loro.

Nel software diventano sistemi di messaggistica, event store, tuple space. E mi fa sorridere rileggerlo oggi: con i sistemi multi-agente basati su LLM, il pattern blackboard è tornato di moda. Hunt e Thomas ci erano arrivati prima.

#### Il takeaway

La concorrenza si progetta, non si aggiusta dopo. **Rendi esplicito l'ordine che conta, elimina quello che non conta, e non far condividere memoria a chi non deve.** Il resto sono lock, e i lock sono il posto dove vanno a nascondersi i bug.

Nella prossima parte: [Mentre scrivi codice](/blog/pragmatic-programmer-7-mentre-scrivi-codice/), sette abitudini per il lavoro di ogni giorno.

Come gestisci la concorrenza nel tuo stack: lock, attori, code di messaggi?
