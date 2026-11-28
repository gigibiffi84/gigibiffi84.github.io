---
title: "The Pragmatic Programmer #5 — Piegarsi o spezzarsi"
description: "Quinta parte della serie su The Pragmatic Programmer: disaccoppiamento, tell don't ask, eventi, pipeline di trasformazioni, ereditarietà e configurazione"
date: 2026-11-28T12:55:00+01:00
tags: ["pragmatic-programmer", "libri", "software-engineering", "design", "disaccoppiamento"]
lang: it
translationKey: "pragmatic-programmer-5-piegarsi-o-spezzarsi"
headerImage: "/images/pragmatic-programmer-5-piegarsi-o-spezzarsi/header.jpg"
hidden: true
---

Quinta parte della serie su **The Pragmatic Programmer**. Partiamo da una riga:

```ts
const city = order.getCustomer().getAddress().getCity().getName()
```

Se ti sembra normale, questo capitolo è per te. Dopo [la paranoia pragmatica](/blog/pragmatic-programmer-4-paranoia-pragmatica/), il libro torna al design con un'idea semplice: il codice che non si piega al cambiamento, si spezza. Cinque modi per renderlo flessibile.

#### 1. Disaccoppiamento

Quella riga sopra è un **train wreck**: una catena di chiamate in cui il chiamante conosce la struttura interna di quattro oggetti diversi. Basta che `Address` cambi forma e si rompe codice che con gli indirizzi non c'entra niente.

L'antidoto è **"tell, don't ask"**: non chiedere a un oggetto i suoi dati per decidere al posto suo. Digli cosa fare.

```ts
// ask: decido io, guardando dentro l'ordine
if (order.getCustomer().getTier() === 'gold') order.setDiscount(10)

// tell: l'ordine sa come applicare le sue regole
order.applyLoyaltyDiscount()
```

Meno cose sa il chiamante, meno cose possono rompersi quando cambiano.

#### 2. Gestire eventi del mondo reale

Il mondo non chiama le tue funzioni in ordine: arrivano click, messaggi, timeout, webhook. Il libro elenca gli strumenti per gestirlo senza impazzire: **macchine a stati, observer, publish/subscribe, stream**. Il filo comune è lo stesso: chi produce un evento non deve sapere chi lo consuma.

#### 3. Trasformare dati

Pensa ai programmi come **pipeline di trasformazioni**: un dato entra, passa per una serie di passi, ne esce un altro. È la filosofia della shell Unix applicata al codice.

```ts
const report = orders
  .filter(isCompleted)
  .map(toInvoiceLine)
  .reduce(groupByMonth, {})
```

Ogni passo è piccolo, testabile, sostituibile. E soprattutto non condivide stato con gli altri.

#### 4. Ereditarietà con cautela

Il libro la chiama, con ironia, *la tassa dell'ereditarietà*. Ereditare da una classe significa accoppiarsi a lei per sempre, compresi i dettagli che non ti interessano. Preferisci **interfacce, delega e mixin**: prendi il comportamento che ti serve, non l'intero albero genealogico.

#### 5. Configurazione esterna

**I parametri che cambiano stanno fuori dal codice.** URL, credenziali, soglie, feature flag, timeout: se cambiare uno di questi valori richiede una nuova build, hai legato al codice qualcosa che non gli appartiene. Configurazione in variabili d'ambiente o file esterni, codice uguale in ogni ambiente.

#### Il takeaway

Tutte e cinque le idee sono variazioni sul tema di [ETC](/blog/pragmatic-programmer-2-approccio-pragmatico/): **meno parti conoscono altre parti, più facile è cambiarle**. Train wreck, eventi accoppiati, gerarchie profonde e valori cablati sono tutti modi di far sapere al codice troppe cose.

Nella prossima parte: [Concorrenza](/blog/pragmatic-programmer-6-concorrenza/), il capitolo più breve del libro, e uno dei più densi.

Qual è il train wreck più lungo che hai visto in produzione?
