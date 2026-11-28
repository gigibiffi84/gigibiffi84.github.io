---
title: "The Pragmatic Programmer #8 — Prima del progetto"
description: "Ottava parte della serie su The Pragmatic Programmer: i requisiti si scoprono, i rompicapi impossibili, pair e mob programming e l'essenza dell'agilità"
date: 2026-11-28T12:58:00+01:00
tags: ["pragmatic-programmer", "libri", "software-engineering", "requisiti", "agile"]
lang: it
translationKey: "pragmatic-programmer-8-prima-del-progetto"
headerImage: "/images/pragmatic-programmer-8-prima-del-progetto/header.jpg"
hidden: true
---

Ottava parte della serie su **The Pragmatic Programmer**. Dopo [le abitudini di chi scrive codice](/blog/pragmatic-programmer-7-mentre-scrivi-codice/), il libro fa un passo indietro: cosa succede prima di scrivere la prima riga? Quattro idee, e la prima smonta un'espressione che usiamo tutti.

#### 1. I requisiti non si raccolgono, si scoprono

"Raccolta dei requisiti" fa pensare a qualcosa che sta lì, già pronto, come frutta su un albero: basta allungare la mano. Non è così. **Nessuno sa esattamente cosa vuole all'inizio**, nemmeno il cliente. I requisiti si scoprono **lavorando con l'utente**: gli mostri qualcosa, lui reagisce, e dalla reazione capisci cosa serviva davvero.

Il consiglio del libro che preferisco: siediti accanto agli utenti e guardali lavorare. Una settimana passata a osservare chi userà il software vale più di dieci riunioni di analisi. E un requisito spesso non è un requisito: è una policy che oggi vale e domani cambierà. Mettila in configurazione, non nel codice.

#### 2. Rompicapi impossibili

Hai presente il rompicapo dei nove punti da collegare con quattro linee senza staccare la penna? Sembra impossibile finché non capisci che nessuno ti ha detto di restare dentro il quadrato.

Nei progetti succede lo stesso: **spesso il vincolo che sembra insuperabile non esiste**. "Il sistema legacy non si può toccare", "il cliente vuole per forza quella tecnologia", "deve essere tutto in tempo reale". Davvero? Chi l'ha detto? Elenca i vincoli, e per ognuno chiediti se è reale o solo presunto. **Cerca la "scatola" vera**, non quella che ti sei disegnato da solo.

#### 3. Lavorare insieme

**Pair programming e mob programming.** Due (o più) persone sullo stesso problema, allo stesso tempo. A prima vista sembra uno spreco di risorse; in pratica dimezza i bug, diffonde la conoscenza e rende impossibile il "lo sa solo una persona". Il codice scritto in coppia ha già avuto la sua code review mentre nasceva.

Non serve farlo sempre. Serve farlo quando il problema è difficile, quando qualcuno è nuovo, o quando la decisione è di quelle che costano care se sbagliate.

#### 4. L'essenza dell'agilità

**Agile non è un insieme di cerimonie.** Non è lo stand-up, non è lo sprint da due settimane, non è la board con i post-it. Gli autori — che fra l'altro sono fra i firmatari del Manifesto Agile — lo riducono a un ciclo:

1. capisci dove sei;
2. fai il più piccolo passo significativo verso dove vuoi andare;
3. valuta dove sei arrivato e sistema ciò che hai rotto;
4. ripeti.

Tutto qui. **Se il tuo team fa tutte le cerimonie ma non fa questo ciclo, non è agile: è solo occupato.**

#### Il takeaway

Prima del progetto c'è una sola cosa importante da capire: **non sai ancora abbastanza**, e nemmeno il cliente. Il lavoro vero è costruire un modo per scoprirlo in fretta: stare vicino agli utenti, mettere in dubbio i vincoli, lavorare insieme, fare passi brevi e guardarsi indietro.

Nella prossima parte, l'ultima: [Progetti pragmatici](/blog/pragmatic-programmer-9-progetti-pragmatici/), con team, culto del cargo e la firma sul proprio lavoro.

Nel tuo team, l'agilità è un ciclo o un calendario di riunioni?
