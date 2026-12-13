+++
title = "Prepararsi ad operare (bozza)"
weight = 99
draft = true
tags = ["account", "offline", "sistema_operativo", "architettura_pc", "standalone"]
+++

## Concetto di Account

Arrivati a questo punto abbiamo configurato il Wallet e creato una nuova coppia di chiavi principali. Abbiamo tutto ciò che ci serve per iniziare a scambiare bitcoin.

Le chiavi principali sono proprio ciò che dobbiamo approfondire ora, perchè rivestono un ruolo fondamentale nella movimentazione dei bitcoin. Solo chi possiede tali chiavi può gestire i bitcoin associati. Ma cosa significa di preciso il termine "associati"?

Ogni volta che noi utilizziamo l'entropia per creare le Seed Words, e di conseguenza creiamo la coppia di chiavi principali, è come se avessimo aperto il nostro conto corrente sull'ecosistema BITCOIN. Per usare un termine che magari ci è più famigliare, la coppia di chiavi rappresenta il nostro Account. Se avessimo più coppia di chiavi, all'interno dello stesso Wallet o su Wallet differenti, avremmo più Account. Per ogni Account, e quindi per ogni coppia di chiavi, possiamo scambiare bitcoin, ma dato che si usano le chiavi per scambiarsi, i bitcoin gestiti da una coppia di chiavi (da un Account) saranno totalmente slegati dai bitcoin gestiti da un'altra coppia di chiavi (da un altro Account).

Un Account è un po' come se rappresentasse una cassetta di sicurezza virtuale, con una ed una sola coppia di chiavi che ne permette l'utilizzo.

A questo punto non possiamo più rimandare l'approfondimento delle chiavi principali, che saranno la colonna portante che permette lo scambio di bitcoin.

> [!TIP]+ Approfondimento: Chiave privata e chiave pubblica
> > [!note] Vedi anche
> [Approfondimento - Chiave privata e chiave pubblica](approfondimenti/04_approfondimento_chiave_privata_e_chiave_pubblica.md)

Ora che abbiamo una maggior comprensione relativa alle chiavi principali, vediamo come queste vengono utilizzate per gestire le transazioni.

## Il Wallet

Fino a questo momento, dovrebbe essere chiaro che il concetto di Wallet è associato al possesso delle chiavi principali: quella privata e quella pubblica; la prima che interviene nelle transazioni in uscita e la seconda che interviene nelle transazioni in entrata.
Se cerchiamo di fare un confronto con il concetto di portafoglio nell'uso comune, ci troviamo davanti ad una sostanziale differenza: il normale portafoglio contiene direttamente il denaro, mentre il wallet contiene le chiavi e non i bitcoin.
Un'altra differenza è che nel concetto di portafoglio nell'uso comune possiamo scambiare denaro brevi manu, mentre per trasferire bitcoin abbiamo bisogno di un mezzo trasmissivo: internet (non approfondiremo ora l'architettura della rete Bitcoin).
Dovremmo anche riuscire facilmente ad immaginare, arrivati a questo punto, che per garantire la sicurezza delle nostre chiavi, dobbiamo tenerle sempre al sicuro da potenziali esposizioni in rete, cioè devono rimanese sempre offline. Ma quindi, come è possibile effettuare transazioni mantenendo le chiavi sempre offline?

Distinguiamo tra il voler effettuare una transazione in entrata da una in uscita.

Nel primo caso, per ricevere bitcoin, dobbiamo fornire un indirizzo, che viene matematicamente generato a partire dalla chiave pubblica. Poichè la generazione e la gestione degli indirizzi racchiude un'elevata complessità, un software che faciliti l'utente in questo compito è assolutamente necessario.

Nel secondo caso, per inviare bitcoin, dobbiamo per prima cosa preparare la transazione con tutti i dati richiesti e poi firmarla, tramite un processo matematico che utilizza la chiave privata per firmare la transazione (senza mai rivelare la chiave privata). Come ultimo passaggio, la transazione firmata dovrà essere trasmessa in rete per essere validata, cioè ci sarà bisogno di una connessione ad internet. Anche in questo caso, un software che si frapponga tra la rete bitcoin (accessibile tramite connessione ad internt) ed il wallet è più che mai necessario.

Questo software di gestione si chiama [Sparrow Wallet](https://sparrowwallet.com/).

Non è sicuramente l'unico software disponibile, ma presenta almeno due vantaggi che ritengo importanti: è open-source (e quindi verificabile da chiunque) e completo (adatto anche a scopo didattico).

## Sparrow Wallet: installazione

Per prepararsi ad operare, l'installazione di Sparrow Wallet è sicuramente la prima operazione da effettuare. Dal [sito ufficiale](https://sparrowwallet.com/) si accede facilmente all'area download e da qui bisogna scegliere la versione corretta da scaricare. In primo luogo la scelta dipende dal sistema operativo del PC su cui andrà installato Sparrow Wallet, quindi bisogna scegliere tra Windows, macOS o Linux. In secondo luogo, nel caso di macOS dovremo scegliere tra le due differenti architetture (Intel o serie-M), mentre nel caso di Windows o Linux opteremo per la soluzione Standalone (sempre distinguendo tra le architetture Intel/AMD o ARM64).
La soluzione Standalone è preferibile per il fatto che può anche essere copiata su una chiavetta USB ed eseguita direttamente da lì, oltre che spostata semplicemente muovendo la cartella contenente Sparrow Wallet nella posizione che si preferisce, per poi continuare ad eseguire Sparrow Wallet dalla nuova posizione e senza alcun problema.

> [!TRY]+ Pratica: Installazione di Sparrow Wallet
> > [!note] Vedi anche
> [Installazione di Sparrow Wallet](pratica/01_installazione_di_sparrow_wallet.md)

## Sparrow Wallet: collegamento al Coldcard

Ora che abbiamo installato ed eseguito Sparrow Wallet, ci occuperemo di collegare il Coldcard a Sparrow Wallet. Per poter effettuare transazioni, entrambe le parti saranno coinvolte e dovranno operare insieme, ognuna con i suoi compiti specifici.

Ma cosa significa nel pratico collegare il Coldcard a Sparrow Wallet? Significa che Sparrow Wallet dovrà conoscere la chiave pubblica principale. Tramite essa, sarà infatti in grado di calcolare tutti i possibili indirizzi e andare a verificare online (precisamente, sulla blockchain pubblica, che approfondiremo molto più avanti) il relativo saldo.
Faccio notara ancora che da una differente chiave pubblica principale si genererebbero indirizzo diversi e completamente slegati da questi. Quindi il saldo complessivo dobbiamo sempre intenderlo come relativo ad una specifica coppia di chiavi principali.

Ora abbiamo capito di dover esportare la chiave pubblica principale dal Coldcard e importarla su Sparrow Wallet, quindi possiamo passare alla pratica.

> [!TRY]+ Pratica: Collegamento del Coldcard a Sparrow Wallet
> > [!note] Vedi anche
> [Collegamento del Coldcard a Sparrow Wallet](pratica/02_collegamento_del_coldcard_a_sparrow_wallet.md)

Si noti che è anche possibile collegare a Sparrow un qualunque altro Wallet, a patto di conoscere il PIN (per sbloccarlo) e la procedura per il collegamento (solitamente presente sul sito di Sparrow Wallet e sul sito del produttore di quel Wallet).

## Sparrow Wallet: panoramica generale

Dopo il collegamento del Coldcard a Sparrow Wallet, siamo tecnicamente in grado di effettuare delle transazioni in bitcoin. Dobbiamo però conoscere il funzionamento di Sparrow Wallet e di come interagisce con il Coldcard nella pratica di una transazione reale.
Come primo passo verso l'obiettivo della completa autonomia, partiamo da una veloce panoramica di Sparrow Wallet.

In alto abbiamo la barra degli strumenti ed una tab per ogni portafoglio collegato. Nel nostro ne sarà presente solo una: Coldcard.

A sinistra, verticamente, abbiamo le sezioni principali:
- **Transactions**: vengono riportati i dati relativi al saldo complessivo per quell'account, il controvalore nella valuta FIAT ed il numero di transazioni complessive (più la possibilità di esportarle; funzione utile ai fini della dichiarazione fisvcale). In basso vengono elencati tutti i movimenti, sia in entrata che in uscita, compresa la possibilità di inserire testo libero descrittivo per ogni movimento.
- **Send**: sezione dedicata all'invio di bitcoin.
- **Receive**: sezione dedicata alla ricezione di bitcoin.
- **Addresses**: vengono riportati in alto tutti gli indirizzi su cui potenzialmente bitcoin ed il saldo presente in ciascuno di essi. In basso invece vi sono gli indirizzi utilizzati per ricevere i bitcoin di resto, se presente, dopo l'invio di bitcoin.
- **UTXOs**: vengono riportati tutti gli indirizzi che presentano un saldo maggiore di 0, i quali è un po' come se concettualmente rappresentassero delle banconotte.
- **Settings**: vengono riportate informazioni avanzate riguardo il tipo di wallet e le informazioni riguardanti il collegamento con il nostro Coldcard.

## Sparrow Wallet: Settings

Nella sezione Settings, troviamo in alto questi due campi:
- Policy Type: impostato su Single Signature, significa che sarà necessario un solo wallet (in questo caso il Coldcard) per produrre una firma digitale che possa autorizzare ogni transazione in uscita.
- Script Type: indica il formato degli indirizzi che saranno generati a partire dalla chiave pubblica. Tutti gli indirizzi Native Segwit (P2WPKH) iniziano con "bc1q".

Più un basso, nella sezione Keystores, troviamo le proprietà associate al nostro Coldcard:
- Master fingerprint: è una stringa che identifica il wallet e viene ricavata matematicamente (tramite la funziona di hash) dalla chiave pubblica principale.
- Derivation: spiegheremo il significato di questo campo più avanti nel corso.
- xpub / zpub: questo campo contiene la chiave pubblica principale che, per preservare la privacy, è importante non condividere e tenerla protetta anche da esposizione non intenzionale.

## Sparrow Wallet: Addresses

Nella sezione Receive Addresses, in alto, troviamo l'elenco di tutti gli indirizzi P2WPKH che vengono generati in modo predicibile, a partire dalla chiave pubblica principale. Per ogni indirizzo è anche visualizzato l'eventuale saldo attuale; se compare il valore 0 significa che il valore associato a quell'indirizzo è già stato speso, mentre se non compare nulla, significa che è un indirizzo che non è mai stato utilizzato in passato e può dunque essere considerato nel caso in cui si vogliano ricevere dei bitcoin.

Alla base dell'indirizzo vi è un concetto molto importante che riprenderemo quando tratteremo nel dettaglio le transazioni e le fee associate. In questo momento ci basti sapere che ogni indirizzo è un po' come se rappresentasse una banconota: possiamo unirle per parare importi superiori al valore contenuto in un solo indirizzo e se l'importo da pagare non è preciso, riceveremo un resto per il fatto che un indirizzo dovrà essere spezzato in una parte che salda il pagamento desiderato ed il resto che ci sarà restituito su uno degli indirizzi di resto, esplicitati nella sezione più sotto denominata Change Addresses.

In ultimo, notiamo che per ogni indirizzo possiamo assegnare una label, cioè un campo descrittivo che possiamo usare un po' come se fosse una causale, cioè un campo libero a nostra scelta.

## Sparrow Wallet: UTXOs

Questa sezione è simile a quella precedente (Addresses), ma contiene solo le "banconote", cioè gli indirizzi che contengono un saldo bitcoin maggiore di zero; un po' come se fossero le banconote non ancora spese (cioè presenti nel nostro wallet) che, sommate tra loro, costituiscono l'intero saldo del nostro wallet.

Ricordiamo sempre, fino alla noia, che chi conosce la chiave pubblica principale sarà in grado di calcolare tutti gli indirizzi bitcoin, cercarli in rete e risalire al nostro saldo complessivo; tuttavia, se non in possesso anche della chiave privata principale, non sarà in grado di spenderli, ma costituirebbe comunque una potenziale grave minaccia per la nostra privacy e la nostra sicurezza (ancor più se conosce la nostra reale identità).

## Sparrow Wallet: Transactions, Send, Receive

Volutamente non abbiamo trattato queste sezioni, perchè saranno i prossimi argomenti.

## Riepilogo

Vediamo di riepilogare, in sintesi, quello che abbiamo capito fino ad ora:

- Abbiamo capito la relazione tra Account e le chiavi principali
- Abbiamo capito il concetto di Wallet
- Siamo in grado di installare Sparrow Wallet
- Siamo in grado di collegare il Coldcard (o, potenzialmente, altri Wallet) a Sparrow Wallet
- Abbiamo compreso alcune tra le principali sezioni di Sparrow Wallet

Quali sono i punti ancora aperti?
- Sezioni Transactions, Send, Receive in Sparrow Wallet
- Infrastruttura Bitcoin
- Utilizzare la passphrase

Siamo pronti per ricevere ed inviare Bitcoin?
- Teoricamente si, ma ci mancano ancora dei passaggi concettuali e pratici
Cosa manca?
- Passare alla pratica, partendo dall'acquisto di bitcoin, poi ricezione, poi invio
