---
title: "The Pragmatic Programmer #1 — Una filosofia pragmatica"
description: "Prima parte della serie su The Pragmatic Programmer di Hunt e Thomas: responsabilità, finestre rotte, software abbastanza buono e portafoglio di conoscenze"
date: 2026-11-28T12:51:00+01:00
tags: ["pragmatic-programmer", "libri", "software-engineering", "carriera", "qualità"]
lang: it
translationKey: "pragmatic-programmer-1-filosofia-pragmatica"
headerImage: "/images/pragmatic-programmer-1-filosofia-pragmatica/header.jpg"
---

Inizio una serie in 9 parti su un libro che secondo me ogni sviluppatore dovrebbe leggere almeno una volta: **The Pragmatic Programmer** di Andrew Hunt e David Thomas (1999, seconda edizione nel 2019). Non insegna un linguaggio, né un framework, né l'architettura del momento. Insegna una cosa più rara: **ragionare e lavorare da professionista**.

La prima parte del libro si chiama *Una filosofia pragmatica*, e contiene sei idee. Nessuna è tecnica. Tutte cambiano il modo in cui scrivi codice.

#### 1. Sei responsabile della tua carriera e del tuo lavoro

Quando qualcosa va storto non cerchi scuse: **proponi soluzioni**. Il libro lo dice con un'immagine che mi è rimasta in testa: «il gatto mi ha mangiato il codice sorgente» non è una risposta.

Il backup non c'era? Il requisito era ambiguo? Va bene, succede. Ma prima di andare dal tuo responsabile chiediti cosa puoi offrire oltre al problema: un'alternativa, un piano, una stima. Un problema con una proposta è una conversazione; un problema con una scusa è un lamento.

#### 2. Teoria delle finestre rotte

Un piccolo difetto lasciato nel codice — codice brutto, un hack, un bug noto — invita al degrado generale. Se in un file c'è già un `// TODO: sistemare` di tre anni fa, il prossimo che passa si sentirà autorizzato ad aggiungerne un altro.

La regola è semplice: **sistemalo subito, o almeno segnalalo**. Per me è la più difficile da applicare ogni giorno, perché una finestra rotta "solo per oggi" resta lì per mesi. E nessuno ricorda chi l'ha rotta.

#### 3. Zuppa di sasso e rana bollita

Due favole, una lezione in due tempi. La zuppa di sasso: puoi essere tu a **innescare il cambiamento** mostrando un piccolo risultato concreto. Non serve l'approvazione di un comitato per una proof of concept: falla, mostrala, e gli altri inizieranno ad aggiungere ingredienti.

La rana bollita è il rovescio: tieni d'occhio il quadro generale, perché **i problemi crescono lentamente**, senza che nessuno se ne accorga. Il build che passa da 2 a 20 minuti non lo fa in un giorno.

#### 4. Software "abbastanza buono"

La perfezione non esiste. Esiste il software che risolve il problema dell'utente, nei tempi in cui gli serve. Il punto chiave è chi decide quando "basta": **coinvolgi l'utente nel decidere quando la qualità è sufficiente**. Non tu da solo, non il tuo perfezionismo, non la scadenza da sola.

#### 5. Il portafoglio di conoscenze

Investi nell'apprendimento come in un portafoglio: **con regolarità e diversificando**. Un po' di rischio (la tecnologia nuova che forse sparirà), un po' di sicuro (i fondamentali che non scadono). Il libro dà consigli concreti: impara un nuovo linguaggio ogni anno, leggi libri tecnici, esci dalla tua bolla.

#### 6. Comunicare bene

Sapere cosa vuoi dire, conoscere il pubblico, scegliere il momento giusto. Sembrano ovvietà finché non ti ritrovi a spiegare un'architettura a un commerciale con lo stesso linguaggio che useresti in una code review. E ricorda: **anche la documentazione fa parte della comunicazione**.

#### Il takeaway

Nessuna di queste idee richiede un tool o un budget. Richiedono un atteggiamento: prenderti la responsabilità, non tollerare il degrado, decidere la qualità insieme a chi usa il software, continuare a imparare e farti capire.

Nella prossima parte: *Un approccio pragmatico*, dove si parla di ETC, DRY, ortogonalità e proiettili traccianti.

E tu, qual è la finestra rotta del tuo progetto?
