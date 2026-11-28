---
title: "The Pragmatic Programmer #3 — Gli strumenti di base"
description: "Terza parte della serie su The Pragmatic Programmer: testo semplice, shell ed editor, controllo di versione, debugging e il diario tecnico"
date: 2026-11-28T12:53:00+01:00
tags: ["pragmatic-programmer", "libri", "software-engineering", "debugging", "strumenti"]
lang: it
translationKey: "pragmatic-programmer-3-strumenti-di-base"
headerImage: "/images/pragmatic-programmer-3-strumenti-di-base/header.jpg"
hidden: true
---

Terza parte della serie su **The Pragmatic Programmer**. Dopo [il design](/blog/pragmatic-programmer-2-approccio-pragmatico/), il libro scende di un livello e parla degli attrezzi del mestiere. Un artigiano conosce i suoi strumenti al punto da non pensarci più; uno sviluppatore dovrebbe fare lo stesso.

#### 1. Testo semplice

Il testo semplice è **il formato più durevole e flessibile** che esista. Un file binario proprietario di vent'anni fa probabilmente non lo apri più; un file di testo sì, con qualunque strumento, su qualunque sistema. Configurazioni, dati di test, documentazione, note: se può stare in testo, mettilo in testo. Questo blog, per dire, è fatto di file Markdown.

#### 2. La shell e il tuo editor

Padroneggiali **fino a usarli senza pensarci**. La shell è il punto in cui gli strumenti si combinano: un `grep`, una pipe, un `sort | uniq -c` e in dieci secondi hai la risposta che un'interfaccia grafica non ti darebbe mai.

```bash
# quali endpoint falliscono di più oggi?
grep ' 500 ' access.log | awk '{print $7}' | sort | uniq -c | sort -rn | head
```

Lo stesso vale per l'editor: scegline uno e imparalo davvero. Ogni volta che allunghi la mano verso il mouse per fare una cosa che fai cento volte al giorno, c'è una scorciatoia che non conosci.

#### 3. Controllo di versione

**Sempre. Per tutto.** Non solo il codice: configurazioni, script, documentazione, persino le note personali. Il controllo di versione è una macchina del tempo e una rete di sicurezza: ti permette di sperimentare senza paura, perché puoi sempre tornare indietro.

#### 4. Debugging

Tre regole, tutte più difficili di quanto sembrino:

- **Correggi il problema, non dare la colpa.** Chi l'ha introdotto non conta; conta che sparisca.
- **Non farti prendere dal panico.** Il bug non è magia: ha una causa, e la causa si trova.
- **Riproduci il bug prima di sistemarlo.** Meglio ancora: con un test che fallisce. Se non lo riproduci, non saprai mai se l'hai davvero corretto.

E poi c'è la mia preferita: **«select non è rotto»**. Quando qualcosa non funziona, la tentazione è dare la colpa al sistema operativo, al compilatore, alla libreria. Quasi sempre, però, il bug è nel tuo codice. La libreria usata da milioni di persone è un sospettato molto meno probabile di quello che hai scritto ieri sera alle 23.

#### 5. Manipolazione del testo e diario tecnico

Usa i **linguaggi di scripting** per manipolare il testo: generare codice ripetitivo, trasformare dati, estrarre informazioni dai log. Un piccolo script ripaga il tempo speso alla seconda volta che lo usi.

E tieni un **diario tecnico**: un posto dove annotare idee, problemi, decisioni, comandi strani che hanno funzionato. Lo consiglio a chiunque: è la memoria che il tuo cervello non ha. Fra sei mesi, quando lo stesso errore tornerà, ringrazierai te stesso.

#### Il takeaway

Gli strumenti di base non sono glamour: testo, shell, editor, git, un quaderno. Ma moltiplicano tutto il resto. **Più li conosci, meno ci pensi, e più testa ti resta per il problema vero.**

Nella prossima parte: [Paranoia pragmatica](/blog/pragmatic-programmer-4-paranoia-pragmatica/), ovvero come programmare sapendo che nessuno scrive codice perfetto.

Qual è il tuo «select è rotto» più memorabile?
