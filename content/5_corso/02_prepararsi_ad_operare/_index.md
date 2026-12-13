+++
archetype = "chapter"
title = "Prepararsi ad operare"
weight = 2
tags = ["account", "offline", "sistema_operativo", "architettura_pc", "standalone"]
+++

## Concetto di Account

A questo punto, abbiamo configurato il nostro **Wallet** e creato una nuova **coppia di chiavi principali**. Ora abbiamo tutto ciò che ci serve per iniziare a scambiare bitcoin. Ma prima di farlo, è fondamentale capire meglio cosa sono queste chiavi principali e perché sono così importanti.

Le chiavi principali sono il cuore della gestione dei bitcoin. **Solo chi le possiede** può muovere i bitcoin ad esse associati. Ma cosa significa esattamente "associati"? Facciamo un passo alla volta.

Ogni volta che usiamo l’**entropia** per generare le **Seed Words** (le 24 parole) e, di conseguenza, creiamo una coppia di chiavi principali, è come se avessimo aperto un **conto corrente** nell’ecosistema Bitcoin. Per usare un termine più familiare, la coppia di chiavi rappresenta il nostro **Account**.

Se avessimo più coppie di chiavi, all’interno dello stesso Wallet o su Wallet diversi, avremmo più Account. Ogni Account (e quindi ogni coppia di chiavi) permette di gestire bitcoin in modo **indipendente**. I bitcoin gestiti da un Account sono totalmente **slegati** da quelli gestiti da un altro Account.

Pensate a un Account come a una **cassetta di sicurezza virtuale**, con una sola coppia di chiavi che ne permette l’accesso e l’utilizzo. Senza quelle chiavi, nessuno può toccare i bitcoin al suo interno.

Ora che abbiamo chiarito cos’è un Account, non possiamo più rimandare l’approfondimento sulle **chiavi principali**. Sono loro la **colonna portante** che rende possibile lo scambio di bitcoin.

> [!TIP]+ Approfondimento: Chiave privata e chiave pubblica
> > [!note] Vedi anche
> [Approfondimento - Chiave privata e chiave pubblica](approfondimenti/04_approfondimento_chiave_privata_e_chiave_pubblica.md)

Con questa maggiore comprensione, siamo pronti a vedere come queste chiavi vengono utilizzate per gestire le **transazioni**.

## Il Wallet

A questo punto, dovrebbe essere chiaro che il concetto di Wallet è strettamente legato al possesso di due chiavi: quella **privata** e quella **pubblica**. La prima serve per autorizzare le transazioni in uscita, mentre la seconda è necessaria per ricevere pagamenti.

Ma attenzione: se pensiamo al classico portafoglio che usiamo tutti i giorni, c’è una differenza sostanziale. Nel portafoglio tradizionale, infatti, teniamo direttamente i soldi. Nel wallet Bitcoin, invece, non ci sono bitcoin, ma solo le chiavi che ci permettono di gestirli.

Un’altra differenza importante è che, mentre con il portafoglio tradizionale possiamo scambiare denaro di mano in mano, per trasferire Bitcoin abbiamo bisogno di un mezzo di trasmissione: **internet**. (Non entreremo ora nei dettagli tecnici della rete Bitcoin, ma è importante tenerlo a mente.)

Arrivati a questo punto, dovrebbe essere ovvio che per proteggere le nostre chiavi dobbiamo mantenerle al sicuro, lontane da potenziali rischi online. In altre parole, devono rimanere **offline**. Ma allora come facciamo a fare transazioni se le chiavi sono sempre offline?

Facciamo una distinzione tra transazioni in **entrata** e in **uscita**.

- **Per ricevere Bitcoin**, dobbiamo fornire un **indirizzo**, che viene generato matematicamente a partire dalla chiave pubblica. Creare e gestire questi indirizzi è un processo complesso, quindi è essenziale utilizzare un software che semplifichi il tutto.
- **Per inviare Bitcoin**, invece, dobbiamo prima preparare la transazione con tutti i dati necessari e poi **firmarla** utilizzando la chiave privata. Questo processo matematico garantisce la sicurezza senza mai rivelare la chiave privata. Infine, la transazione firmata viene trasmessa in rete per essere validata, e qui entra in gioco la connessione a internet. Anche in questo caso, un software che faccia da intermediario tra il wallet e la rete Bitcoin è indispensabile.

Uno dei software più utili per gestire tutto questo è [Sparrow Wallet](https://sparrowwallet.com/).

Non è l’unico disponibile, ma ha due vantaggi che lo rendono particolarmente interessante: è **open-source** (quindi chiunque può verificare il codice) ed è **completo**, perfetto anche per scopi didattici.

## Sparrow Wallet: installazione

Prima di iniziare a operare, il primo passo è installare **Sparrow Wallet**. Basta visitare il [sito ufficiale](https://sparrowwallet.com/) e accedere all’area download. Qui, la scelta della versione da scaricare dipende dal sistema operativo del tuo computer: **Windows**, **macOS** o **Linux**.

- Se usi **macOS**, dovrai anche scegliere tra le due architetture disponibili: **Intel** o **serie-M**.
- Per **Windows** e **Linux**, invece, la soluzione migliore è la versione **Standalone**, disponibile per architetture **Intel/AMD** o **ARM64**.

La versione Standalone è particolarmente comoda perché può essere copiata su una chiavetta USB e eseguita direttamente da lì. Inoltre, puoi spostare la cartella di Sparrow Wallet ovunque tu voglia, senza problemi: il software continuerà a funzionare senza intoppi.

> [!TRY]+ Pratica: Installazione di Sparrow Wallet

## Sparrow Wallet: collegamento al Coldcard

Ora che Sparrow Wallet è installato e pronto all’uso, passiamo al collegamento con il **Coldcard**. Per effettuare transazioni, infatti, i due dispositivi devono lavorare insieme, ognuno con il proprio ruolo specifico.

Ma cosa significa, in pratica, collegare il Coldcard a Sparrow Wallet? Significa che Sparrow Wallet deve conoscere la **chiave pubblica principale** del Coldcard. Con questa informazione, Sparrow sarà in grado di generare tutti gli indirizzi associati e verificare il saldo direttamente sulla **blockchain pubblica** (un concetto che approfondiremo più avanti).

Attenzione: una chiave pubblica diversa genererebbe indirizzi completamente differenti, quindi il saldo è sempre legato a una specifica coppia di chiavi principali.

Il passo successivo, quindi, è esportare la chiave pubblica principale dal Coldcard e importarla in Sparrow Wallet. Una volta fatto, sarai pronto per iniziare a operare.

> [!TRY]+ Pratica: Collegamento del Coldcard a Sparrow Wallet

Piccola nota: Sparrow Wallet non si limita al Coldcard. Puoi collegare qualsiasi altro wallet, purché tu conosca il **PIN** per sbloccarlo e segua le procedure di collegamento (solitamente presenti sul sito di Sparrow Wallet e/o sul sito del produttore di quel Wallet).

## Sparrow Wallet: panoramica generale

Dopo aver collegato il Coldcard a Sparrow Wallet, siamo tecnicamente pronti per effettuare transazioni in Bitcoin. Ma per muoverci con sicurezza, dobbiamo capire come funziona Sparrow Wallet e come interagisce con il Coldcard durante una transazione reale.

Iniziamo con una **panoramica veloce** dell’interfaccia di Sparrow Wallet.

In alto trovi la **barra degli strumenti** e una scheda per ogni portafoglio collegato. Nel nostro caso, vedrai solo una scheda: **Coldcard**.

A sinistra, invece, ci sono le sezioni principali:

- **Transactions**: qui trovi il saldo complessivo del tuo account, il valore equivalente in valuta fiat e il numero totale di transazioni. In basso, sono elencati tutti i movimenti, sia in entrata che in uscita, con la possibilità di aggiungere una descrizione testuale per ogni operazione.
- **Send**: la sezione dedicata all’invio di Bitcoin.
- **Receive**: la sezione per ricevere Bitcoin.
- **Addresses**: in alto sono elencati tutti gli indirizzi generati, con il relativo saldo. In basso, invece, trovi gli indirizzi di **resto**, utilizzati quando invii Bitcoin e ricevi un cambio.
- **UTXOs**: qui sono mostrati solo gli indirizzi con un saldo maggiore di zero, che possiamo immaginare come delle "banconote" pronte per essere spese.
- **Settings**: una sezione avanzata con informazioni sul tipo di wallet e sul collegamento con il Coldcard.

## Sparrow Wallet: Settings

Nella sezione **Settings**, in alto, troviamo due campi importanti:

- **Policy Type**: impostato su _Single Signature_, significa che basta un solo wallet (in questo caso il Coldcard) per firmare e autorizzare una transazione in uscita.
- **Script Type**: indica il formato degli indirizzi generati. Gli indirizzi _Native Segwit (P2WPKH)_ iniziano sempre con "bc1q".
    

Più in basso, nella sezione **Keystores**, ci sono le proprietà del Coldcard:

- **Master fingerprint**: una stringa che identifica il wallet, ricavata matematicamente dalla chiave pubblica principale.
- **Derivation**: un campo che spiegheremo più avanti nel corso.
- **xpub / zpub**: contiene la chiave pubblica principale. Attenzione: questa informazione è sensibile e va protetta per preservare la tua privacy.

## Sparrow Wallet: Addresses

Nella sezione **Receive Addresses**, in alto, sono elencati tutti gli indirizzi _P2WPKH_ generati in modo prevedibile dalla chiave pubblica principale. Per ogni indirizzo, viene mostrato l’eventuale saldo:

- Se vedi un **0**, significa che i fondi associati a quell’indirizzo sono già stati spesi.
- Se non c’è nulla, l’indirizzo non è mai stato utilizzato ed è pronto per ricevere Bitcoin.

Ogni indirizzo può essere immaginato come una "banconota": puoi unirne più di una per pagare importi maggiori. Se l’importo da pagare non è esatto, riceverai il resto su uno degli indirizzi di **Change Addresses**, elencati più in basso.

Inoltre, puoi assegnare una **label** a ogni indirizzo, una sorta di causale per tenere traccia delle operazioni.

## Sparrow Wallet: UTXOs

Questa sezione è simile a **Addresses**, ma mostra solo le "banconote" non ancora spese, cioè gli indirizzi con un saldo maggiore di zero. Sommando questi saldi, ottieni il totale del tuo portafoglio.

Ricorda sempre: chi conosce la tua **chiave pubblica principale** può calcolare tutti i tuoi indirizzi e risalire al saldo complessivo. Anche se non può spendere i tuoi Bitcoin senza la chiave privata, questa esposizione rappresenta un rischio per la tua **privacy** e sicurezza, soprattutto se associata alla tua identità reale.

## Sparrow Wallet: Transactions, Send, Receive

Volutamente non abbiamo trattato queste sezioni, perchè saranno i prossimi argomenti.
