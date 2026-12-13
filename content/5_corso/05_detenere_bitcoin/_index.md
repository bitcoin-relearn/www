+++
archetype = "chapter"
title = "Detenere bitcoin"
weight = 5
tags = ["single-point-of-failure", "passphrase", "trick-PIN"]
+++

## Pensa responsabilmente

A mio parere, siamo arrivati al cuore di Bitcoin, che è anche il punto da cui eravamo partiti: la detenzione! Che aveva portato immediatamente al concetto di wallet.

Ora che abbiamo iniziato a vedere come si opera con le transazioni bitcoin e con il wallet, torniamo ad approfondire il concetto e le varie strategie di detenzione.

Partiamo con il rimarcare il fatto che detenere bitcoin significa prendersi tutta la responsabilità del patrimonio che vi si detiene. Per questo motivo, un approccio metodologico e basato sulla gestione del rischio lo ritengo necessario e lo consiglio.

I principali rischi da cui dovremmo difenderci non sono solo quelli legati alla custodia del wallet e delle 24 parole, ma vi sono rischi altrettanto considerevoli che riguardano la sicurezza individuale, la sicurezza informatica, la privacy, la successione.

Detenere bitcoin nel tempo, significa analizzare tutti questi potenziali rischi ed elaborare una strategia che ci faccia sentire al sicuro e che sia sufficientemente robusta per offrire le adeguate contromisure ai rischi analizzati.

Ma come si fa ad elaborare una strategia? Da dove si comincia? Il mio approccio è il seguente:
1. identificare i rischi
2. individuare le superfici di attacco comuni
3. progettare le contromisure che garantiscono robustezza alla violazione di una superficie di attacco (single point of failure)

##### 1. Identificazione dei rischi:

• Inaccessibilità: La frase seme o il wallet possono essere persi accidentalmente, distrutti (da incendi, inondazioni, o altri disastri), rubati fisicamente, o diventare inaccessibili. Anche la perdita del PIN del wallet o un errore di trascrizione rientrano in questa categoria.

• Complessità: L'uso di metodi per oscurare o proteggere la frase seme o il PIN possono portare alla perdita del metodo per decifrarli. La mancata comprensione della frase seme o del wallet da parte degli eredi rientrano in questa categoria.

• Compromissione: L'hardware wallet o il software utilizzato potrebbero essere compromessi prima di raggiungere l'utente, ad esempio con l'inserimento di chip dannosi o la generazione di chiavi non realmente casuali. Anche attacchi informatici con conseguente furto di informazioni sensibili rientrano in questa categoria.

##### 2. Individuazione delle superfici di attacco:

• Seed: processi di memorizzazione, backup e successione.
• PIN: processi di memorizzazione, backup e successione.
• Persona: processi di sicurezza e di privacy.

##### 3. Progettazione delle contromisure:

• Seed:
- Trascrizione su piastra metallica
- Utilizzo della passphrase
- Copie del seed (anch'esse su piastre metalliche) conservate in luoghi sicuri (possibilmente lontani tra loro e separate sia dal backup dalla passphrase che dal/i wallet).
- Trasferimento di conoscenza e dei processi agli eredi.

• PIN:
- Trascrizione su piastra metallica
- Utilizzo del Trick PIN
- Copie del PIN (anch'esse su piastre metalliche) conservate in luoghi sicuri (possibilmente lontani tra loro e separate sia dal backup del seed che dal backup dalla passphrase).

• Persona:
- Conoscenza e adozione di buone pratiche di operatività con bitcoin
- Conoscenza e adozione di buone pratiche di privacy personale
- Conoscenza e adozione di buone pratiche di sicurezza informatica
- Installazione e utilizzo di un nodo privato
- Utilizzo di un PC offline (mai collegato ad internet), dedicato all'operatività
- Processi di verifica periodica dei backup
- Processi di trasferimento periodica di conoscenza agli eredi


Come possiamo facilmente intuire, non esiste una strategia che possa essere considerata la migliore da parte di tutti, in quanto ci sono troppe variabili sia oggettive (il patrimonio, la disponibilità di luoghi sicuri, gli accorgimenti che si è in grado di adottare e padroneggiare, la competenza tecnica di installare, configurare e gestire un nodo privato) che soggettive (la percezione del rischio, la formazione in ambito di privacy e di sicurezza informatica, la capacità di gestire un'adeguata complessità del processo di detenzione).

Quindi abbiamo fatto tutto questo escursus teorico per concludere che non è possibile portarsi a casa una stragegia di un qualche tipo? Certo che no!
A mio parere, ciò che deve essere comune a qualunque strategia sono questi due fattori:
- Evitare il single-point-of-faillure
- Alcuni accorgimenti tecnici di facile implementazione

## Evitare il single-point-of-failure

Abbiamo identificato le 3 superfici di attacco che, potenzialmente, possono compromettere il legittimo possesso dei nostri bitcoin: il backup del seed, il PIN del dispositivo, la passphrase.

In una corretta analisi del rischio, dobbiamo assumere che il backup del seed e/o il PIN del dispositivo possa cadere nella mani sbagliate. In questo caso, un singolo attacco andato a buon fine comprometterebbe il nostro patrimonio. Per evitare questa eventualità, è necessario rendere inefficace un singolo attacco, aggiungendo un'altra barriera a difesa del patrimonio: la passphrase. Questo aggiunge inevitabilmente complessità al processo di difesa del patrimonio, ma lo ritengo altamente consigliabile; tale complessità aggiunta consiste nel creare un backup della passphrase e nell'avere un metodo sicuro per la conservazione di tale backup.

Così facendo, il furto singolo del seed, del PIN o della passphrase, non mette a rischio il nostro patrimonio. Il problema del single-point-of-failure è scongiurato.

## Implementazione di una strategia sicura

Riassumendo, una strategia che ritengo adottabile da chiunque, non può astenersi dal valutare l'implementazione di questi elementi:

- Backup di Seed, PIN e Passphrase
- Utilizzo del trick PIN
- Utilizzo della Passphrase
- Implementazione di un nodo privato e difesa della privacy

| Level             | 0       | 1              | 2                  | 3                  |
| ----------------- | ------- | -------------- | ------------------ | ------------------ |
| **Backup**        | Carta   | Metallo        | Metallo            | Metallo            |
| **Trick PIN**     | No      | No             | Si                 | Si                 |
| **Passphrase**    | No      | No             | No                 | Si                 |
| **Protezione da** | perdita | perdita        | perdita            | perdita            |
|                   |         | danneggiamento | danneggianento     | danneggiamento     |
|                   |         |                | coercizione wallet | coercizione wallet |
|                   |         |                |                    | coercizione seed   |

##### Level 2: Backup e Trick PIN

Avendo seguito le indicazioni fin'ora fornite da questo corso, ci troviamo già a questo livello.

Possibilmente, è meglio avere copie multiple di ciascun backup (Seed, PIN, eventuale Passphrase), senza mai conservarle nello stesso luogo, di modo che la perdita (comprende anche il furto) di una di queste informazioni non comprometta il patrimonio detenuto.

##### Level 3: Passphrase

La passphrase rappresenta una stringa aggiuntiva rispetto alle 24 parole che formano il seed. Tale stringa può contenere qualunque carattere e può avere una lunghezza arbitraria. L'utilizzo di tale stringa ci porta ad nuovo account, differente da quello che si ottiene utilizzando le 24 parole.

Solo conoscendo sia le 24 parole che la passphrase si potrà ripristinare quello specifico account, quindi entrambe le informazioni dovranno essere note o recuperabili dall'utente.

A qualunque account generato dalle 24 parole può essere aggiunta una passphrase, senza che un attaccante possa discriminare se esista oppure no una passphrase. Questa caratteristica ci protegge dal rischio di coercizione.

> [!TRY]+ Pratica: Uso della Passphrase
> - XX - Pratica - Uso della Passphrase (Coldcard Q)|Procedura per il Coldcard Q
> - MK4

Attenzione: una volta che abbiamo inserito la passphrase nel Coldcard, è possibile che un attaccante in possesso del vero PIN possa andare a leggere le 24 parole che forniscono l'accesso a quell'account, come abbiamo già visto nel caso di un normale account di 24 parole. Per questo motivo, la passphrase non viene salvata sul Coldcard, ma dovrà essere inserita manualmente (impostazione di default) ad ogni accensione.

A questo punto, se tutti i concetti sono stati appresi e si acquisisce autonomia mediante la pratica, avremo raggiungo un livello significativo di sicurezza nella detenzione del patrimonio bitcoin.

## Funzione avanzata: Gestione degli indirizzi (Derivation Path)

Pur se opzionali, esistono delle funzioni avanzate per completare in modo esaustivo l'argomento.

Prima di introdurre una complessità che potrebbe anche non essere richiesta, è necessario fare un riepilogo, per ridefinire con chiarezza e semplicità il punto di partenza.

Fino a questo momento, abbiamo fatto l'assunzione che wallet e account fossero coincidenti: indipendentemente dal termine usato, indica il concetto che c'è una coppia di chiavi, privata e pubblica, che permettono di gestire tutte le transazioni.
Ricordiamo che la chiave privata è stata creata a partire da una fonte di entropia, che contestualmente ci ha fornito le 24 parole di recupero; dalla chiave privata viene ricavata la chiave pubblica e dalla chiave pubblica vengono ricavati gli indirizzi.

Ebbene, supponiamo ora di voler gestire, in modo compartimentato, differenti gruppi di indirizzi, senza il rischio che vengano a mescolarsi tra loro. Un esempio pratico potrebbe essere quello in cui una persona volesse trattare in modo separato e indipendente gli indirizzi su cui riceve satoshi acquistati da exchange centralizzati, dagli indirizzi su cui riceve satoshi direttamente da altri privati.

Lo stesso risultato lo potremmo ottenere creando un secondo wallet separato, ma questo comporterebbe un aumento della complessità, in quanto dovremmo preoccuparci di tutti gli aspetti di sicurezza che abbiamo visto fin'ora per un wallet.

Il protocollo Bitcoin, implementa la funzione denominata **Derivation Path**, che utilizza sempre lo stesso wallet (e quindi un'unica seed phrase), ma che raggruppa interi set di indirizzi in differenti account. La comodità, sta nel fatto che a partire dalla stessa seed phrase, possiamo non solo ricostruire la coppia di chiavi master, ma possiamo anche ricostruire tutti i set di indirizzi, semplicemente specificando il numero dell'account.

Questo è reso possibile dalla matematica su cui bitcoin si fonda. Noi non vogliamo addentrarci nelle complessità matematiche, ma possiamo spiegare il concetto in modo semplice. A partire dalle chiavi principali, possiamo generare una coppia di chiavi figlie per ogni account, che a loro volta genereranno un differente set di indirizzi. In questo modo, possiamo compartimentare gli indirizzi bitcoin in account distinti, ma sempre ricostruibili a partire dalla stessa coppia di chiavi principali e quindi dalla stessa seed phrase.

<!-- TODO: a questo punto, nell'approfondimento, mi serve ripartire dal path con cui ho collegato il wallet a sparrow -->
<!-- TODO: devo far vedere anche l'applicabilità pratica su Sparrow, oltre che la spiegazione teorica. -->
> [!TIP]+ Approfondimento: Gestione avanzata delle chiavi
> [Gestione avanzata delle chiavi](approfondimenti/01_gestione_avanzata_delle_chiavi.md)

## Funzione avanzata: Gestione dei seed (BIP-85)

Supponiamo che si voglia implementare una gestione patrimoniale a livello di famiglia o di impresa. Vorremmo che ogni persona potesse avere il suo wallet, composto dalla coppia di chiavi principali e relativa seed phrase, e che potesse gestirlo come meglio crede, anche implementando i Derivation Path che abbiamo appena visto.

Anche questo tipo di approccio trova soluzione nel protocollo Bitcoin. Rispetto al Derivation Path, questa funzionalità opera ad un livello più alto. A partire proprio dalla seed phrase principale, rende possibile la generazione di seed figlie, tutte ricostruibili in modo predicibile dal seed che le hanno generate.

In questo modo, a partire da un wallet, ne potremmo generare tanti altri da distribuire alle persone che vogliamo coinvolgere nella nostra gestione patrimoniale. Ogni componente riceverebbe a tutti gli effetti un wallet indistinguibile da qualunque altro wallet. L'unica differenza è che sarà sempre possibile generare nuovamente questo seed a partire da quello principale. Questa caratteristica è però invisibile a qualunque osservatore esterno, compresa la persona che riceve wallet, se non opportunamente avvisata.

I seed derivati dal principale sono identificati, da colui che li genera, mediante differenti index, che costituiscono i wallet da distribuire agli interessati. Il vantaggo di chi li riceve, è che viene in un certo senso sgravato dalla responsabilità di conservare in modo robusto il seed, in quanto esiste sempre un secondo metodo per ricavarlo. Lo svantaggio di questa funzione, è che se si perde il seed principale, anche tutti gli index associati non saranno più ricostruibili una volta persi.

Questo sgravio di responsabilità, personalmente trovo che sia particolarmente indicato per distribuire dei wallet a minori o a famigliari alle prime armi.

<!-- TODO: metto il link al BIP-85 -->
<!-- TODO: a questo punto, nell'approfondimento, mi serve ripartire dal path con cui ho collegato il wallet a sparrow -->
<!-- TODO: devo far vedere anche l'applicabilità pratica su Sparrow, oltre che la spiegazione teorica. -->
> [!TIP]+ Approfondimento: Gestione avanzata dei seed
> [Gestione avanzata dei seed](approfondimenti/02_gestione_avanzata_dei_seed.md)

Non vorrei entrare nel merito teorico della crittografia, ma sarebbe utile passare il concetto che queste applicazioni, sono delle pure elaborazioni matematiche. Significa che non c'è limite a come, quante volte e a che livello possano essere applicate. Si possono creare infiinti "schemi", per qualunque tipo di esigenza, dalla più semplice alla più complessa.
