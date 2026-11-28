---
title: "The Pragmatic Programmer #4 — Paranoia pragmatica"
description: "Quarta parte della serie su The Pragmatic Programmer: programmazione difensiva, Design by Contract, crash early, asserzioni e gestione delle risorse"
date: 2026-11-28T12:54:00+01:00
tags: ["pragmatic-programmer", "libri", "software-engineering", "qualità", "errori"]
lang: it
translationKey: "pragmatic-programmer-4-paranoia-pragmatica"
headerImage: "/images/pragmatic-programmer-4-paranoia-pragmatica/header.jpg"
hidden: true
---

Quarta parte della serie su **The Pragmatic Programmer**. Dopo [gli strumenti di base](/blog/pragmatic-programmer-3-strumenti-di-base/), un capitolo che parte da una premessa scomoda e ne tira fuori tutte le conseguenze.

#### 1. Nessuno scrive codice perfetto

Nemmeno tu. Nemmeno io. Accettarlo non è pessimismo, è realismo: se il codice perfetto non esiste, la risposta giusta è **programmare in modo difensivo**. Non fidarti degli input, non fidarti degli altri moduli, e soprattutto non fidarti troppo di te stesso.

#### 2. Design by Contract

Ogni funzione ha un contratto, che tu lo scriva o no. Tanto vale scriverlo:

- **precondizioni**: cosa deve essere vero prima di chiamarla;
- **postcondizioni**: cosa garantisce quando ha finito;
- **invarianti**: cosa resta sempre vero, prima e dopo.

Quando il contratto è esplicito, un bug smette di essere "un comportamento strano" e diventa "una violazione": sai subito chi ha sbagliato, il chiamante o il chiamato.

#### 3. Crash early

**Un programma che si ferma in fretta fa meno danni di uno "monco" che corrompe i dati.** Sembra controintuitivo: non dovremmo cercare di restare in piedi a ogni costo? No. Un errore che esplode subito costa minuti. Un dato corrotto scoperto tre mesi dopo costa settimane.

```ts
function applyDiscount(order: Order, percent: number) {
  if (percent < 0 || percent > 100) {
    throw new RangeError(`sconto non valido: ${percent}`)
  }
  // ...
}
```

Il libro lo dice con un'espressione bellissima: *i programmi morti non dicono bugie*. Uno zombie che continua a girare invece sì.

#### 4. Asserzioni

Usale per ciò che **"non può succedere"**. Perché succederà. Quel `default` di uno `switch` che "non verrà mai raggiunto", quell'array che "non sarà mai vuoto": un'asserzione costa una riga e trasforma un'ipotesi silenziosa in un controllo esplicito.

```ts
switch (status) {
  case 'paid': /* ... */ break
  case 'refunded': /* ... */ break
  default:
    throw new Error(`stato impossibile: ${status satisfies never}`)
}
```

In TypeScript, con `never`, ci pensa pure il compilatore a ricordartelo quando aggiungi uno stato nuovo.

#### 5. Bilancia le risorse

**Chi alloca una risorsa la libera.** File, connessioni, lock, listener, timer: la responsabilità di chiuderli sta nello stesso posto in cui li apri. Quando apertura e chiusura vivono in funzioni diverse, prima o poi una strada di codice ne salta una. `try/finally`, `using`, il cleanup di un `useEffect`: ogni linguaggio ha il suo modo, usalo.

#### 6. Non correre più veloce dei tuoi fari

Come guidare di notte: non andare più veloce di quanto riesci a vedere. **Fai passi piccoli, ricevi feedback frequente.** Più lontano provi a prevedere il futuro, più sbagli. Un commit piccolo che passa la CI vale più di un grande refactoring "che sistemo domani".

#### Il takeaway

Paranoia pragmatica non significa ansia: significa **rendere i propri errori visibili il prima possibile**. Contratti espliciti, crash immediati, asserzioni, risorse gestite e passi brevi. Tutte cose che spostano la scoperta del bug da "in produzione, fra tre mesi" a "adesso, sulla mia macchina".

Nella prossima parte: [Piegarsi o spezzarsi](/blog/pragmatic-programmer-5-piegarsi-o-spezzarsi/), su come scrivere codice che si adatta al cambiamento invece di rompersi.

Quale di queste pratiche usi già nel tuo codice?
