+++
archetype = "chapter"
title = "Acquistare bitcoin"
weight = 3
+++

## Canali di acquisto Bitcoin

Se sei nuovo nel mondo dei Bitcoin, è normale non avere le idee chiare su come acquistarli. Facciamo quindi una **panoramica generale** dei canali disponibili.

Perché "generale" e non specifica? Perché i canali di acquisto sono in continua evoluzione e si moltiplicano rapidamente. Inoltre, ogni piattaforma ha le sue regole e caratteristiche. Il mio obiettivo è darti una visione chiara dei concetti principali, lasciando a te il compito di approfondire in autonomia, con la giusta consapevolezza.

In linea generale, i canali di acquisto di Bitcoin si dividono in queste categorie:

1. **Istituti bancari**: alcune banche, come [Revolut](https://www.revolut.com/it-IT/), permettono l’acquisto di Bitcoin direttamente dalla loro app o piattaforma.
2. **Siti dedicati**: piattaforme come [Pocket](https://pocketbitcoin.com/) consentono di acquistare Bitcoin in modo spot o ricorrente (PAC), spesso inviandoli direttamente al tuo hardware wallet. Attenzione: alcuni siti potrebbero richiedere la tua **chiave pubblica principale** per generare indirizzi automaticamente, ma questo comporta rischi per la tua privacy.
3. **Exchange centralizzati**: piattaforme come [Binance](https://www.binance.com/it) funzionano da intermediari, permettendo di comprare, vendere e scambiare Bitcoin (e altre criptovalute) pagando in Euro.
4. **Exchange decentralizzati**: piattaforme come [Bisq](https://bisq.network/) offrono funzionalità simili agli exchange centralizzati, ma senza un’azienda unica dietro. Il software è distribuito su più server o PC in tutto il mondo.
5. **Peer-to-Peer (P2P)**: è un canale privato, simile a uno scambio di contanti. Acquistare Bitcoin da un privato non è tracciabile, ma attenzione: chi ti invia Bitcoin potrebbe associare la tua identità all’indirizzo che gli fornisci. Evita di riutilizzare lo stesso indirizzo per proteggere la tua privacy.

Gli esempi forniti sono solo a scopo informativo e non rappresentano un consiglio o una raccomandazione.

> [!TRY]+ Pratica: Acquisto bitcoin

Mettiamo in evidenza che prima di procedere con l’acquisto, ci siamo posti tre domande fondamentali che valgono per **qualsiasi canale di acquisto**:

1. **Quali sono le implicazioni sulla privacy?**
2. **Quali sono i termini e le condizioni?**
3. **Quali sono le implicazioni fiscali?**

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
