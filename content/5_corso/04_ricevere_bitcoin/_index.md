+++
archetype = "chapter"
title = "Ricevere bitcoin"
weight = 4
+++

## Ricevere bitcoin da canali privati

Abbiamo visto che, dopo aver acquistato bitcoin (pagando in euro), abbiamo dovuto fornire un indirizzo per riceverli sul nostro wallet privato. Quando analizzaremo nel dettaglio come si compongono le transazioni e ri-osserveremo questa con *occhi nuovi e più esperti*, noteremo che anche la piattaforma, a valle del nostro pagamento in euro, aveva ricevuto i bitcoin in un suo indirizzo, che poi ha utilizzato per girarli a quello che gli abbiamo fornito noi.

Generalizzando, possiamo dire che chi detiene bitcoin, che sia una piattaforma, un exchange o un privato, li detiene su un indirizzo e li può inviare (spostando un certo valore in bitcoin) su un altro indirizzo (in realtà anche su più di un indirizzo, ma per momento non complichiamoci la vita).

Dunque, se volessimo ricevere bitcoin da un'altra persona fisica, sarà assolutamente possibile e con le stesse dinamiche: noi gli forniremo l'indirizzo sul quale vogliamo ricevere la quota e lui, da uno o più dei suoi indirizzi (in base a quante banconote servono per raggiungere la quota da inviarci), ce la invierà.

Un aspetto che non vorrei dare per scontato è che, se la stessa persona possedesse due Wallet (e quindi due account), potrebbe trasferirsi bitcoin da un wallet all'altro, esattamente come se fosse una transazione tra due persone fisiche differenti. Dopotutto, in BITCOIN non c'è nessun legame tra il wallet (l'account) e la persona fisica, se non la possibilità che chi ci invia bitcoin, possa conoscere anche la nostra vera identità (affronteremo più nel dettaglio questa tematica quando tratteremo la privacy).

Il messaggio che vorrei fosse chiaro per il momento, è che ogni indirizzo è pubblicamente visibile e dato che il movimento di bitcoin passa da indirizzo ad indirizzo, è possibile seguirne il percorso. Come sarà spiegato meglio più avanti, avere consapevolezza di ciò ci permetterà di gestire con maggiore consapevolezza i nostri indirizzi.

> [!TRY]+ Pratica: Ricevere bitcoin da un wallet privato

Rispetto al caso precedente di ricezione bitcoin da una piattaforma, in questo caso abbiamo che:
- Le implicazioni sulla privacy sussistono ancora: dipendono dalla storia degli indirizzi che hanno visti coinvolti il trasferimento di quella quota e dal fatto che chi ci ha inviato i bitcoin possa conoscere o meno la nostra vera identità.
- Non vi sono termini o condizioni da accettare, in quanto è un po' come se due persone si fossero passate delle banconote.
- Le implicazioni fiscali ricadono sull'autodichiarare il possesso di bitcoin e su eventuali pagamenti come normati nel proprio paese di appartenenza.

Ricorda che nel 2024 è entrato in vigore il **Regolamento MiCA (Markets in Crypto Assets)**, la prima normativa europea dedicata ai criptoattivi.

> [!TIP]+ Approfondimento: Regolamento MiCA
> [Regolamento MiCA](https://eur-lex.europa.eu/legal-content/IT/TXT/?uri=CELEX:52020PC0593)

Oggi, la tendenza comune a tutti i canali di acquisto è quella di **tracciare l’individuo** che compra Bitcoin (o altre criptovalute), per garantire trasparenza fiscale. L’unica eccezione è l’acquisto **peer-to-peer**, a patto di vendere sempre attraverso lo stesso canale P2P. Il passaggio da Euro a Bitcoin e viceversa sarà sempre più monitorato dal fisco, quindi è essenziale agire con consapevolezza.

## Verifica di ricezione bitcoin

Sparrow Wallet tiene costantemente d’occhio tutti gli indirizzi generati dalla tua **chiave pubblica principale**. Ogni volta che rileva un movimento su uno di questi indirizzi, lo registra e aggiorna automaticamente il tuo saldo. In pratica, non devi fare nulla: Sparrow fa tutto il lavoro per te, mantenendoti sempre informato sullo stato dei tuoi fondi.

> [!TRY]+ Pratica: Verifica di ricezione bitcoin

Come abbiamo visto con **Sparrow Wallet**, sull’indirizzo fornito abbiamo ricevuto esattamente la quantità di bitcoin attesa.

Possiamo immaginare questa somma come una **banconota**:
- Se spendiamo meno dell’importo ricevuto, otterremo un **resto**.
- Se invece dobbiamo inviare una somma maggiore, avremo bisogno di **un’altra banconota** per coprire l’importo.

Proprio come nel mondo fisico, anche con Bitcoin non possiamo spezzare un UTXO (l’equivalente della nostra banconota) senza generare un resto.

Come avete visto, è tutto molto simile a quanto già avevamo appreso, ma approfittiamone per andare un pochino oltre, aggiungendo al puzzle un paio di elementi:

-  Come abbiamo notato, anche questa volta ci sono voluti circa 10 minuti affinchè la transazione venisse confermata. L'infrastruttura Bitcoin (che non abbiamo ancora approfondito) funziona in modo da tenere questo tempo di validazione costante, senza che vi sia la possibilità di scendere sotto i 10 minuti. Però è possibile, da parte di chi immette una transazione, decidere che il tempo per la validazione sia più lungo. Questo dipende dal costo sostenuto per la transazione: minore è il costo sostenuto, maggiore sarà il tempo necessario alla validazione di quella transazione.
- Coma abbiamo notato questa volta, rispetto alla precedente, i bitcoin scambiati tra wallet bitcoin sono molto più robuste a livello di privacy, infatti non abbiamo avuto la necessità di effettuare registrazioni, accettare termini e condizioni, fornire documento identificativo o eseguire pagamento tracciabile. Se i possessori di bitcoin fossero consapevoli e attenti a non compromettere la propria privacy, le transazioni dirette sarebbero totalmente anonime. Tuttavia, come vedremo più avanti, anche nelle transazioni da wallet si corrono rischi per la nostra privacy, quindi dovremo imparare a non abbassare mai la guardia!









---

**DA METTERE NEI PROSSIMI PARAGRAFI DI TEORIA**

==consolidamento==
Anticipare che, inviando dei bitcoin, è anche possibile ricevere su un indirizzo dello stesso wallet usato per inviare. Questa operazione è detta di consolidamento e potrebbe essere utile per avere il controllo sulle nostre "banconote"

==transazione==
e per essere più efficienti dal punto di vista delle fee (non dipendono dall'importo spostato, ma dalla dimensione di input e output). Però bisogna prima avere evidenza di come è costituita una transazione (spiegare bene cosa sono input e output e far vedere nel dettaglio quali informazioni sono contenute dentro ad una transazione..... valutare se è troppo complesso.... devo trattare questa parte con molta furbizia e semplicità se voglio che sia comprensibile a tutti). Argomento da trattare dopo l'invio pratico.
