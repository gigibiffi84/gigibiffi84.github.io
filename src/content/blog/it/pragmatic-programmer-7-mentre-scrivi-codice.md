---
title: "The Pragmatic Programmer #7 — Mentre scrivi codice"
description: "Settima parte della serie su The Pragmatic Programmer: istinto, programmare per coincidenza, O grande, refactoring, test, sicurezza e buoni nomi"
date: 2026-11-28T12:57:00+01:00
tags: ["pragmatic-programmer", "libri", "software-engineering", "refactoring", "testing"]
lang: it
translationKey: "pragmatic-programmer-7-mentre-scrivi-codice"
headerImage: "/images/pragmatic-programmer-7-mentre-scrivi-codice/header.jpg"
hidden: true
---

Settima parte della serie su **The Pragmatic Programmer**. Dopo [la concorrenza](/blog/pragmatic-programmer-6-concorrenza/), il capitolo più vicino alla tastiera: sette abitudini per il lavoro di ogni giorno. Comincia con un dialogo che tutti abbiamo sentito, o fatto:

«Funziona.» «Perché?» «…»

#### 1. Ascolta il tuo istinto

Se una cosa ti sembra sbagliata, **fermati e chiediti perché**. Quel fastidio vago davanti a una soluzione, quella resistenza a scrivere il prossimo test: il libro la chiama la voce del *cervello rettiliano*, ed è esperienza che non sa ancora esprimersi a parole. Non ignorarla. Prenditi cinque minuti, butta giù un prototipo, spiega il problema a voce alta. Spesso la risposta arriva da lì.

#### 2. Non programmare per coincidenza

**Devi sapere perché il codice funziona.** Non basta constatare che funziona. Il codice che funziona per caso — un `setTimeout(..., 0)` che "sistema" un bug, un ordine di import che "per qualche motivo" conta — è una bomba a orologeria. Il caso, prima o poi, cambia idea.

Il segnale d'allarme è semplice: se non sai spiegare perché una modifica ha risolto il problema, non l'hai risolto. L'hai spostato.

#### 3. Velocità degli algoritmi

Ragiona sulla **complessità**, con la notazione O grande. Non serve fare analisi formali su ogni funzione, ma serve accorgersi di quando hai scritto un ciclo dentro un ciclo su liste che in produzione avranno centomila elementi.

```ts
// O(n·m): per ogni utente scorro tutti gli ordini
users.map(u => ({ ...u, orders: orders.filter(o => o.userId === u.id) }))

// O(n+m): un passaggio per indicizzare, uno per leggere
const byUser = Map.groupBy(orders, o => o.userId)
users.map(u => ({ ...u, orders: byUser.get(u.id) ?? [] }))
```

Con 10 elementi non cambia nulla. Con 100.000 è la differenza fra una pagina che risponde e una che va in timeout.

#### 4. Refactoring

**Continuo, presto e spesso.** Il libro usa una metafora che adoro: il software non è un edificio, è un **giardino**. Non lo costruisci e poi lo lasci lì; lo poti, lo sposti, togli le erbacce. Il refactoring non è una fase del progetto da pianificare a parte, è manutenzione ordinaria. E va fatto con i test che ti coprono, a piccoli passi.

#### 5. I test servono a progettare

I test **non servono solo a trovare bug**. Scrivere un test ti costringe a usare il tuo codice dall'esterno, da cliente: se è difficile da testare, è difficile da usare. Il test è il primo utente del tuo design.

E prova anche i **test basati su proprietà**: invece di scrivere a mano cinque esempi, dichiari una proprietà ("ordinare due volte dà lo stesso risultato che ordinare una volta") e lasci che il framework generi centinaia di input per cercare di smentirla. Trova casi limite che non ti sarebbero mai venuti in mente.

#### 6. Sicurezza di base

Non serve essere esperti di sicurezza per evitare gli errori più grossi: **superficie d'attacco minima, privilegi minimi, aggiornamenti costanti**. Meno codice esposto, meno permessi a ogni componente, dipendenze aggiornate. E i segreti fuori dal repository, sempre.

#### 7. Dai buoni nomi alle cose

Nel carosello avevo lasciato questa slide senza spiegazione, perché il titolo basta. Ma una cosa la aggiungo: un nome sbagliato è peggio di un nome generico, perché **mente**. Se una funzione si chiama `getUser` e intanto scrive nel database, il prossimo che la usa si fiderà del nome. E quando il significato di qualcosa cambia, cambia anche il nome: rinominare costa poco, i malintesi molto.

#### Il takeaway

Il filo che lega queste sette abitudini è la **consapevolezza**: sapere perché il codice funziona, quanto costa, cosa promette il suo nome, quanto è facile da usare. Il programmatore pragmatico non scrive sul pilota automatico.

Nella prossima parte: [Prima del progetto](/blog/pragmatic-programmer-8-prima-del-progetto/), dove si scopre che i requisiti non si raccolgono.

Quale di queste abitudini è la più difficile per te?
