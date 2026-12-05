---
title: "Godot spiegato facile, e il mio primo gioco: Down to the Nest"
description: "Cos'è Godot raccontato come una storia: nodi, scene, segnali e risorse spiegati facile. E alla fine Down to the Nest, il mio primo gioco, da giocare nel browser"
date: 2026-12-05T23:03:00+01:00
tags: ["godot", "gamedev", "gdscript", "pixel-art", "videogiochi"]
lang: it
translationKey: "down-to-the-nest"
headerImage: "/images/down-to-the-nest/header.jpg"
---

Avete presente quando da piccoli si apriva la scatola dei mattoncini e si rovesciava tutto sul tappeto? Ecco. Fare un videogioco con Godot assomiglia parecchio a quel momento lì. Solo che i mattoncini si muovono, sparano palle di fuoco e ogni tanto scappano.

Questa è la storia di come funziona Godot, raccontata come la racconterei a un ragazzino curioso. E alla fine c'è un premio: il mio primo gioco, che si gioca direttamente qui sotto.

#### C'era una volta una scatola gratis

Godot è un programma per costruire videogiochi, in 2D e in 3D. La prima cosa bella è che **è gratis, davvero gratis**: niente abbonamento, niente percentuale sulle vendite, niente account. Lo scarichi, lo apri e sei già dentro il laboratorio. È anche open source, quindi se un giorno ti chiedi "ma perché fa così?", puoi andare a leggere come è fatto dentro.

Il laboratorio gira su Windows, Mac e Linux. E quando il gioco è finito, Godot lo spedisce quasi ovunque: computer, telefoni Android e iPhone, e perfino il browser. Io ho usato la versione 4.7.2.

#### I mattoncini si chiamano nodi

In Godot ogni pezzo è un **nodo**. Un'immagine è un nodo. Una telecamera è un nodo. Un orologio che fa tic-tac è un nodo. Un pezzo di corpo che sbatte contro i muri è un nodo.

Da soli non fanno granché, un po' come un mattoncino isolato. Ma li puoi attaccare uno sotto l'altro, come i rami di un albero, e allora iniziano a diventare qualcosa. Il mio eroe, per esempio, è fatto così:

```text
Player (CharacterBody2D)      il corpo che cammina e sbatte contro i muri
├── Visual (AnimatedSprite2D) il disegno che muove le gambe
├── Hurtbox (Area2D)          la "pelle" che sente quando un mostro lo tocca
├── InvulnTimer (Timer)       l'orologio dei secondi in cui è invincibile
└── Weapons (Node2D)          lo zaino delle armi
```

Un gruppo di nodi messi insieme e salvati si chiama **scena**. E qui arriva il trucco più bello di Godot: **una scena si può usare come mattoncino dentro un'altra scena**. L'eroe è una scena. Lo slime è una scena. La palla di fuoco è una scena. Il cuore da raccogliere è una scena. E la partita è una scena grande che contiene l'arena, l'eroe, i mostri e i punteggi in alto. Si costruiscono pezzi piccoli e poi si mettono insieme, proprio come una casa fatta di stanze fatte di mattoncini.

#### Dare un cervello ai mattoncini

Un mattoncino fermo è noioso. Per farlo muovere gli si attacca uno **script**, cioè le istruzioni su cosa deve fare. In Godot si scrivono in GDScript, un linguaggio che somiglia a Python ed è fatto apposta per i giochi.

Questo è il cervello che fa camminare il mio eroe:

```gdscript
extends CharacterBody2D

@export var speed: float = 140.0

func _physics_process(delta: float) -> void:
	var direction: Vector2 = Input.get_vector("move_left", "move_right", "move_up", "move_down")
	velocity = direction * speed
	move_and_slide()
```

Tradotto in parole: "tantissime volte al secondo, guarda quali tasti sta premendo il giocatore, decidi in che direzione andare e cammina, scivolando lungo i muri invece di incastrarti". Tutto qui. Quel `@export` davanti alla velocità è una piccola magia: fa comparire la velocità nel pannello dell'editor, così la puoi cambiare con il mouse senza toccare il codice. Il mago troppo lento? Si alza il numero e si riprova.

#### I campanelli

Adesso immagina una scuola. Quando finisce la lezione, il bidello non va in ogni classe a dirlo a ogni bambino: suona la campanella, e chi deve uscire esce.

In Godot funziona uguale, e i campanelli si chiamano **segnali**. Nel mio gioco c'è un pezzo che conta i punti esperienza. Quando l'eroe sale di livello, quel pezzo suona il campanello:

```gdscript
leveled_up.emit(level)
```

Lui non sa chi lo sta ascoltando, e non gli interessa. Il menu dei potenziamenti lo sente e si apre. La barra in alto lo sente e si aggiorna. Se domani aggiungo una musichetta per il livello nuovo, basta che anche lei si metta in ascolto. Nessuno deve conoscere tutti gli altri, e i pezzi restano piccoli e ordinati.

#### Le figurine

Vi ricordate le figurine, quelle con il personaggio davanti e i numeri dietro? In Godot ci sono anche quelle, e si chiamano **risorse**. Sono schede con dei dati dentro, salvate in un file, che si possono aprire e modificare dall'editor.

Nel mio gioco ogni eroe è una figurina. Questa è quella del paladino:

```ini
display_name = "Paladino"
description = "Lento ma resistente: 5 vite, lo scudo para 1 colpo su 3."
speed = 125.0
block_chance = 0.35
max_lives = 5
```

Lento, cinque vite, un colpo su tre parato dallo scudo. Il bello è che il codice è uguale per tutti gli eroi, cambiano solo le figurine. Se il paladino è troppo forte, non serve toccare il codice: si cambia un numero sulla sua figurina. Classi, armi, mondi: nel gioco è tutto fatto di figurine.

C'è poi un'ultima cosa che vale la pena sapere: quando si passa da una scena all'altra, per esempio dal menu alla partita, tutto quello che c'era nella scena vecchia sparisce. Alcune cose però devono restare, come il record o la lingua scelta. Per quelle Godot ha gli **autoload**, una specie di zainetto che il gioco si porta dietro in ogni stanza. Io ne ho due: uno per lo stato della partita e uno per la musica.

#### La porta per il browser

Quando il gioco è pronto, Godot lo trasforma in una pagina web. Due accortezze, se lo volete fare anche voi. La prima: per far girare il gioco nel browser bisogna scegliere il motore grafico "Compatibility", meglio farlo dal primo giorno. La seconda, per la pixel art: si lavora a una risoluzione piccola (io uso 640x360), si lascia che Godot la ingrandisca a schermo intero e si mette il filtro delle immagini su "Nearest", così i pixel restano belli quadrati invece di diventare sfocati.

Esce una cartella con una pagina `index.html` e qualche file. La si comprime in uno zip, la si carica su itch.io, e il gioco è online.

E allora vediamolo, questo gioco.

#### Giù fino al nido

C'era una volta un piccolo mago blu, in fondo a una segreta piena di slime rossi e pipistrelli arancioni.

<video controls preload="metadata" playsinline poster="/images/down-to-the-nest/trailer-poster.jpg" style="width:100%;height:auto;border-radius:var(--radius);margin:1.5rem 0">
  <source src="/video/down-to-the-nest-trailer.mp4" type="video/mp4" />
</video>

Il gioco si chiama **Down to the Nest**, ed è un arena survivor: le armi sparano da sole, e tu devi solo muoverti e non farti circondare. Che detto così sembra facile. Poi arriva l'ondata 14.

Il mago non è solo. Puoi scegliere tra cinque eroi: il mago veloce e fragile, il paladino lento con lo scudo, l'orco, il barbaro più veloce di tutti e il negromante che si porta dietro i suoi scheletri.

![La scelta della classe](/images/down-to-the-nest/it/03_classi.png)

Il viaggio attraversa tre mondi, da 20 ondate ciascuno. In fondo alle Segrete ti aspetta un drago. Poi si sale sui Picchi del vento, tra lupi e arpie, dove abita un grifone. E alla fine si scende nel Nido oscuro, tra ragni e scarabei, fino alla Regina dei Ragni. Da lì viene il nome: giù, fino al nido.

![Il drago, boss del primo mondo](/images/down-to-the-nest/it/08_drago.png)

Lungo la strada si cresce. A ogni livello c'è un punto da spendere in un'arma nuova, in un potenziamento o in un talento. Ai livelli 25, 50 e 75 l'eroe cambia classe, cambia vestito e impara due abilità nuove: il paladino diventa Crociato, poi Templare, e da lì si va ancora più su.

![Cambio di classe del paladino](/images/down-to-the-nest/it/11_cambio_classe.png)

E poi c'è la fortuna, che a ogni livello sale o scende come le fa comodo. Quando ti vuole bene arrivano benedizioni e cuori. Quando ce l'ha con te arrivano fango, rovi e maledizioni. Ogni tanto spunta un cuore d'oro che scappa via appena lo guardi: se riesci a prenderlo, ti riempie tutte le vite.

![La Regina dei Ragni](/images/down-to-the-nest/it/10_regina.png)

Se la Regina vi sembra facile, potete portarvi dietro due eroi e scambiarli durante la partita. E se arrivate in fondo, il gioco non finisce: ricomincia, più cattivo di prima.

#### Tocca a voi

È gratis, gira nel browser e anche sul telefono (girato in orizzontale):

<iframe frameborder="0" src="https://itch.io/embed/5519737" width="552" height="167" style="max-width:100%"><a href="https://gigibiffi84.itch.io/down-to-the-nest">Down To The Nest by gigibiffi84</a></iframe>

Morale della storia: in Godot si costruisce tutto con quattro cose. Mattoncini, scene fatte di mattoncini, campanelli e figurine. Il mago blu, il drago e la Regina dei Ragni sono fatti solo di quello.

Se arrivate alla Regina, scrivetemi con che eroe ci siete riusciti.
