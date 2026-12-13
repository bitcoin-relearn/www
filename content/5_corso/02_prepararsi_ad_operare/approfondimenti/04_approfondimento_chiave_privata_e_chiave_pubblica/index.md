+++
title = "Approfondimento - Chiave privata e chiave pubblica"
weight = 40
+++

## Chiave privata principale

Partendo dall’**entropia**, la prima cosa che viene generata è la **chiave privata principale**. Questa chiave può essere ricostruita in modo **predicibile** solo se si conoscono le **24 parole** associate.

Per dimostrarlo, possiamo usare il sito di [iancoleman](https://iancoleman.io/bip39/). Se inseriamo più volte le stesse 24 parole, vedremo che viene sempre generata la **stessa chiave privata principale**. Questo ci dà la certezza che il processo è affidabile e ripetibile.

![01 - figura - seed phrase](img/01_-_figura_-_seed_phrase.png)
![02 - figura - chiave privata](img/02_-_figura_-_chiave_privata.png)

**Che cos'è la chiave privata?**
La chiave privata è una **stringa alfanumerica**, composta solo da numeri e lettere, senza spazi. Inizia con **"xprv"**, dove:

- La **"x"** indica che è una chiave **principale**.
- **"prv"** sta per **privata**.

Come vedremo più avanti, le chiavi principali si chiamano così perché servono a generare, in modo predicibile, altre chiavi **derivate**.

**A cosa serve la chiave privata?**
La chiave privata è essenziale quando vogliamo **spendere** bitcoin. Ogni volta che emettiamo un pagamento, il Wallet crea una **transazione** che include:

- Il **mittente**
- Il **destinatario**
- L’**importo** da trasferire

Questa transazione deve essere **firmata** dal possessore dei bitcoin che si vogliono inviare. La firma, chiamata **firma digitale**, viene generata algoritmicamente proprio a partire dalla **chiave privata**.

**Perchè è così importante la chiave privata?**
Solo chi possiede la chiave privata può generare la firma digitale che autorizza le transazioni. Nel mondo Bitcoin si dice spesso:  
_"Chi possiede la chiave privata, possiede i bitcoin."_  
E non potrebbe essere più vero! Non esiste altro modo per dimostrare il possesso dei bitcoin.

Per questo motivo, il possessore della chiave privata deve **custodirla con la massima cura**, tenendola segreta per sempre (o almeno finché ci sono bitcoin associati a quell’Account). Inoltre, non c’è altro modo per ricostruire la chiave privata se non si è in possesso delle **esatte 24 parole** che l’hanno generata.

In sintesi, la chiave privata è il **tesoro** da proteggere: è la chiave del vostro patrimonio associato a quell'Account!

## Chiave pubblica principale

Dalla **chiave privata principale**, viene generata in modo algoritmico la **chiave pubblica principale**. Questo processo è **predicibile**: partendo dalla stessa chiave privata, otterremo sempre la stessa chiave pubblica.

Per vederlo in azione, possiamo usare il sito di [iancoleman](https://iancoleman.io/bip39/). Qui possiamo osservare come, a partire dalla chiave privata, venga generata la **chiave pubblica principale**, che insieme alla privata forma la **coppia di chiavi** di un Account custodito nel Wallet.

![03 - figura - chiavi principali](img/03_-_figura_-_chiavi_principali.png)

Anche se un Wallet può gestire più Account, per semplicità d’ora in avanti considereremo che un **Account corrisponda a un Wallet**. Quindi, le parole "Account" e "Wallet" saranno usate come sinonimi.

**Che cos'è la chiave pubblica?**
Anche la chiave pubblica è una **stringa alfanumerica**, composta solo da numeri e lettere, senza spazi. Inizia con **"xpub"**, dove:

- La **"x"** indica che è una chiave **principale**.
- **"pub"** sta per **pubblica**.

Ora che sappiamo come si presenta, vediamo a cosa serve.

**A cosa serve la chiave pubblica?**
La chiave pubblica è fondamentale quando vogliamo **ricevere** bitcoin. A partire da essa, il Wallet genera in modo predicibile una serie di **indirizzi**, ognuno dei quali può essere condiviso con chi vuole inviarci bitcoin.

Una caratteristica importante è che, mentre dalla chiave pubblica principale è possibile derivare **tutti gli indirizzi**, non vale il contrario: non si può risalire alla chiave pubblica principale partendo da un indirizzo, né si può capire se due o più indirizzi derivano dalla stessa chiave pubblica. Questo meccanismo è alla base della **privacy** garantita dall’uso degli indirizzi.

Usando ancora il sito di [iancoleman](https://iancoleman.io/bip39/), possiamo vedere gli **indirizzi generati** a partire dalla chiave pubblica principale.

![04 - figura - chiave pubblica](img/04_-_figura_-_chiave_pubblica.png)
![05 - figura - indirizzi](img/05_-_figura_-_indirizzi.png)

Questi indirizzi sono tantissimi e, a parità di chiave pubblica, vengono generati sempre nello **stesso ordine**.

**Perchè è così importante la chiave pubblica?**
Solo chi possiede la chiave pubblica può generare gli indirizzi per ricevere bitcoin. Se il possessore della chiave pubblica vuole mantenere la **privacy** e non rivelare tutti gli indirizzi associati al suo Account (dove potrebbe aver ricevuto o ricevere bitcoin in futuro), dovrà custodirla con cura, evitando di condividerla.

Questo concetto diventerà ancora più chiaro in futuro, quindi non preoccupatevi se ora vi sembra un po’ complesso.

Inoltre, non c’è modo di ricostruire la chiave pubblica se non si è in possesso della **chiave privata** che l’ha generata, e quindi delle **24 parole** da cui è stata creata la chiave privata.

In sintesi, la chiave pubblica è lo strumento che ci permette di ricevere bitcoin in modo sicuro e privato, ma va gestita con attenzione per proteggere la nostra privacy!
