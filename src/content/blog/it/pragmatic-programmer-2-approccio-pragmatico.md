---
title: "The Pragmatic Programmer #2 — Un approccio pragmatico"
description: "Seconda parte della serie su The Pragmatic Programmer: ETC, DRY, ortogonalità, reversibilità, proiettili traccianti, linguaggi di dominio e stime"
date: 2026-11-28T12:52:00+01:00
tags: ["pragmatic-programmer", "libri", "software-engineering", "design", "dry"]
lang: it
translationKey: "pragmatic-programmer-2-approccio-pragmatico"
headerImage: "/images/pragmatic-programmer-2-approccio-pragmatico/header.jpg"
hidden: true
---

Seconda parte della serie su **The Pragmatic Programmer** di Hunt e Thomas. Se [la prima](/blog/pragmatic-programmer-1-filosofia-pragmatica/) parlava di atteggiamento, questa parla di design. E se dovessi scegliere un solo principio da tutto il libro, sceglierei il primo di questo capitolo.

#### 1. ETC — Easier To Change

**Un buon design è quello che rende il codice più facile da cambiare.** Tutto qui. È il principio alla base di quasi tutti gli altri: disaccoppiamento, single responsibility, buoni nomi… sono tutti modi diversi di rendere il codice più facile da cambiare.

Il bello di ETC è che non è una regola, è una domanda da farsi a ogni decisione: *questa scelta renderà il prossimo cambiamento più facile o più difficile?* Quando non sai rispondere, scegli la strada che lascia più porte aperte.

#### 2. DRY — Don't Repeat Yourself

Ogni conoscenza deve avere **una sola rappresentazione** nel sistema. E qui c'è il malinteso più diffuso: DRY non riguarda solo il codice copiato e incollato. Riguarda la **conoscenza** duplicata, ovunque stia: documentazione, schema dei dati, logica.

```ts
// Due funzioni diverse, stessa conoscenza: "un ordine sopra i 100€ ha la spedizione gratis"
const showFreeShippingBadge = (order) => order.total > 100
const shippingCost = (order) => (order.total > 100 ? 0 : 7.9)
```

Il giorno in cui la soglia diventa 120€, ne cambierai una sola. Al contrario, due blocchi di codice identici che rappresentano regole diverse **non** sono una violazione di DRY: unificarli per forza è un errore altrettanto comune.

#### 3. Ortogonalità

I componenti devono essere **indipendenti**: cambiarne uno non deve rompere gli altri. Il test pratico: se cambio il requisito X, quanti moduli devo toccare? Se la risposta è "uno", il sistema è ortogonale. Se è "dipende", hai un problema.

#### 4. Reversibilità

**Non esistono decisioni definitive.** Il database "che non cambieremo mai", il fornitore cloud "scelto per sempre", l'architettura "consolidata": prima o poi qualcuno li cambierà. Progetta in modo che quel giorno sia un lavoro e non una tragedia.

#### 5. Proiettili traccianti

Costruisci subito uno **scheletro minimo ma funzionante** che attraversi tutto il sistema — UI, API, database, deploy — e poi lo arricchisci. Come i proiettili traccianti di notte: vedi subito dove stai colpendo e correggi il tiro.

Il dettaglio che spesso si perde: un proiettile tracciante **non è un prototipo**. Il prototipo lo butti, dopo averne imparato qualcosa. Il tracciante lo tieni e lo fai crescere.

#### 6. Linguaggi di dominio

Avvicina il codice al linguaggio del problema. Se il dominio parla di "polizze", "sinistri" e "franchigie", il codice non dovrebbe parlare di `Item`, `Record` e `value2`. Quando codice e business usano le stesse parole, le conversazioni diventano più corte e i bug più rari.

#### 7. Stime

Impara a stimare e **affina le stime man mano che il progetto avanza**. E usa le unità giuste: «circa 3 settimane», non «15 giorni». L'unità comunica la precisione: chi sente "15 giorni" capisce che il sedicesimo sei in ritardo.

#### Il takeaway

Quasi tutto in questo capitolo è ETC declinato in modi diversi: non duplicare la conoscenza, tieni i pezzi indipendenti, non chiuderti porte, vedi subito dove stai andando. **Il codice che non si può cambiare è già legacy, anche se l'hai scritto ieri.**

Nella prossima parte: [Gli strumenti di base](/blog/pragmatic-programmer-3-strumenti-di-base/), con il testo semplice, la shell e il celebre «select non è rotto».

Quale di questi principi vedi violato più spesso nel tuo progetto?
