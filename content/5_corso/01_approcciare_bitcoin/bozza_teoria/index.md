+++
title = "Approcciare BITCOIN (bozza)"
weight = 99
draft = true
tags = ["bottom-up", "top-down", "architettura-informatica", "energia-incapsulata", "detenzione", "chiavi-principali", "wallet", "software", "hardware", "vulnerabilità", "air-gapped", "entropia", "open-source", "firmware", "negazione-plausibile", "passphrase", "stringa-alfanumerica", "brute-force", "trick-PIN"]
+++

## Introduzione

Approcciare l'argomento *BITCOIN* è molto complicato poichè, come vedremo, è un ambito *multidisciplinare* e presenta vari livelli di difficoltà, a seconda di quanto nel dettaglio lo si vuole comprendere.

In casi simili, io conosco due approcci possibili, ognuno con i suoi pro e contro e dove l'uno non esclude necessariamente l'altro.
Il primo approccio è quello dal basso verso l'alto (*bottom-up*), che consiste nell'approfondire molto bene la teoria e tenere in ultimo la pratica. Questo approccio rischia di incepparsi agli aspetti teorici e di non arrivare alla pratica, ma se si riuscissero a superare gli scogli tecnici dei concetti teorici ci si sentirebbe molto autonomi e confidenti una volta che si passerebbe alla pratica.
Il secondo approccio è dall'alto verso il basso (*top-down*), che consiste nel partire dai casi pratici e approfondire i concetti teorici man mano che si presentano. Questo approccio rischia di rendere meccanico l'apprendimento, venendo meno alla capacità di ragionare e risolvere imprevisti o situazioni nuove, poichè la conoscenza dei concetti teorici è limitata ai casi nominali; però ha il vantaggio di affrontare fin da subito l'operatività e quindi è di forte stimolo per proseguire nell'apprendimento pratico, con molte meno frizioni rispetto all'approccio precedente.

La differenza nella scelta dell'approccio da adottare per lo studio la fanno:
- le conoscenze di base -> sono a zero o già presenti?
- lo scopo -> cosa si vuole ottenere come obiettivo?
- il tempo -> quanto tempo si ha a disposizione?
Ecco che già da ora si capisce che non esiste un unico modo per formulare un corso, ma deve essere calato nel contesto e adattato alle esigenze di ciascuno.

Nel nostro caso specifico abbiamo:
- persone con competenze eterogenee
- voglia di passare alla pratica
- tempo limitato
In questo caso, come prima fase, è opportuno adottare l'approccio top-down, che ci permetterà di operare il prima possibile, affrontando da subito i soli concetti cardine indispensabili e con il minimo approfondimento tecnico rischiesto per poter operare consapevolmente, in sicurezza e in autonomia.

Da questo momento, ogni concetto deve essere compreso ed io cercherò di modulare opportunamente il livello tecnico e di adottare un linguaggio il più semplice possibile e che non dia nulla per scontato. Se necessario, ripeteremo i concetti più e più volte, fino alla loro completa comprensione.

## Definizione di BITCOIN

Partiamo dal definire BITCOIN. Cos'è?

BITCOIN è come la luna: ha due facce:
- una è assimilabile al concetto di *moneta*, cioè il bene (il valore) che ci possiamo scambiare;
- l'altra faccia è meno visibile e rappresenta l'*architettura* che ne consente il trasferimento in sicurezza e la conservazione nel tempo, senza intermediari. Tale architettura è di tipo *informatico*.

Già a questo punto inizia ad aprirsi un ampio ventaglio di argomenti e di concetti correlati ed è dunque necessario procedere con ordine. Partiamo dal concetto più visibile: quello di *moneta*.

## Concetto di moneta

Con la parola *bitcoin* (con la "b" minuscola) ci riferiamo alla moneta digitale, senza considerare in alcun modo l'infrastruttura.

Da qui le prime domande:
1. è davvero una moneta?
2. la posso toccare?
3. dove si trova?
4. perchè ha valore?
5. in cosa consiste il valore?

1. Sul fatto che sia una moneta non sono io la persona giusta, poichè non ho alcuna competenza specifica a tal proposito, ma immagino che ognuno di voi abbia la propria percezione.

2. Sul fatto che la si possa toccare: no. La posso percepire, ma non toccare, in quanto è un bene (asset) digitale immateriale.

3. Il dove si trova implica l'introduzione del concetto di architettura, quindi conviene posticipare la risposta a questa domanda.

4. Sul perchè ha *valore*, direi di sentire l'opinione di tutti e di riportarle sinteticamente in un elenco.

5. Il valore è di tipo energetico. Dobbiamo vedere bitcoin come *energia incapsulata*. Anche questo concetto importantissimo necessita di approfondire l'architettura e dobbiamo quindi posticiparlo.

Torniamo al concetto di moneta e supponiamo, noi qui presenti, di essere una comunità: ognuno produce un bene e si crea spontaneamente un mercato interno, con tutti i vantaggi che abbiamo elencato dell'essere svincolati dalla finanza tradizionale, utilizzando bitcoin come moneta di scambio.
Nell'affrontare il concetto di scambio, ci possiamo mettere sia dal punto di vista di chi riceve bitcoin, sia dal punto di vista di chi invia bitcoin.

Da dove cominciamo?

Riflettiamo un attimo prima di rispondere:
Se riceviamo bitcoin, vuol dire che da quell'istante iniziamo a detenerlo.
Se inviamo bitcoin, vuol dire che fino a quel momento lo stavamo detenendo.
Quindi il concetto comune è la *detenzione*:
- come si detiene?
- quale strumento ne permette la detenzione?

## Detenere bitcoin

Il requisito per detenere bitcoin sta nel possedere una coppia di *chiavi principali* (master keys). Nello specifico, una *chiave pubblica* principale e una *chiave privata* principale.

Ancor prima di approfondire questi concetti, dobbiamo considerare che dal punto di vista pratico, nell'uso comune, il detentore di bitcoin non farà uso diretto delle chiavi, ma utilizzerà un gestore di chiavi, detto *wallet* (portafoglio).
Si noti che è opportuno non confondersi: il portafoglio a cui siamo abituati contiene moneta, memtre il portafoglio nel contesto di bitcoin contiene chiavi e non moneta.

Dunque, detenere bitcoin presuppone di avere un wallet che, tramite le chiavi principali, rende possibile la detenzione e l'eventuale movimentazione dei bitcoin.

Dato che affrontiamo lo studio partendo dal wallet (top-down) anzichè dalle chiavi (bottom-up), vediamo come ci si può procurare un wallet e poi usarlo per creare le chiavi principali. Ancora prima però, chiediamoci che cos'è un wallet.

## Che cos'è un wallet

Il wallet è lo strumento con cui la persona si interfaccia per gestire i propri bitcoin.

![01 - figure - high level layers](img/01_-_figure_-_high_level_layers.png)
Figure 1. Top-down layers

I wallet possono essere di tipo *software* o di tipo *hardware*:
- quelli software sono dei programmi che girano su PC, tablet o cellulare;
- quelli hardware sono invece dei dispositivi elettronici dedicati.

Per non divagare e passare rapidamente alla pratica, considereremo un hardware wallet. Ciò rappresenta la soluzione più sicura in quanto, per definizione, un software presenta sempre delle *vulnerabilità* intrinseche.
Tra tutti gli hardware wallet, consideriamo la tipologia *air-gapped*, cioè un wallet che non si collega mai fisicamente ad un PC, tablet o telefono, tenendosi sempre disaccoppiato dalle vulnerabilità del software.
Per qualità costruttiva, completezza funzionale e chiarezza nell'uso, considereremo il [Coldcard Q](https://coldcard.com/q), acquistabile dal sito [Coinkite](https://coinkite.com/).
Esistono tanti altri hardware wallet con una curva di apprendimento più rapida, ma il Coldcard non ha eguali sotto tutti gli altri punti di vista, oltre che essere perfetto anche dal punto di vista didattico.

Come si deduce dall'immagine sopra, il primo livello con cui la persona si interfaccia per gestire i propri bitcoin è il wallet, che a sua volta utilizza le chiavi per operare sui bitcoin.

Passiamo alla pratica.
La prima cosa da fare è creare le chiavi, per poi capire cosa sono e a cosa servono.

## Creare le chiavi

Se è la prima volta che utilizziamo questo dispositivo, sarà necessario seguire in primis la procedura per la creazione del PIN.
##### Creazione del PIN

Il Coldcard conterrà le chiavi che permettono di gestire i bitcoin e quindi, il wallet Coldcard stesso rappresenta una superficie di attacco che deve essere difesa da tutti i rischi associati.

I rischi che analizzeremo sono:
1) Contraffazione
2) Furto
3) Coercizione

La presenza del PIN offre una barriera difensiva da entrambe queste minacce.
1) Il PIN che andremo a creare seguendo le istruzioni a display è composto da un prefisso (da 2 a 6 cifre) e da un suffisso (da 2 a 6 cifre). Una volta inserito il prefisso, compariranno a display due parole che, a parità di prefisso, saranno diverse su dispositivi Coldcard differenti. Per questa ragione, le due parole che compariranno a display, se ricordate, offrono la certezza che il dispositivo sia quello originale e che non sia stato sostituito con una copia, magari manomessa e fraudolenta. Il rischio contraffazione è sventato.
2) Verrà poi chiesto di inserire il suffisso che, insieme al prefisso, completa l'accesso alle funzioni del Coldcard. Senza conoscere l'intero PIN (prefisso+suffisso) non sarà possibile in alcun modo utilizzare il Coldcard. Se si cercasse di indovinare il PIN mediante tentativi ripetuti, dopo 13 inserimenti errati il Coldcard andrebbe in blocco permamente e non sarebbe mai più utilizzabile. Anche il rischio furto è sventato.
3) Le contromisure dal rischio di coercizione le vedremo più avanti, poichè sono impostabili solo dopo la generazione delle chiavi.
Ricordiamo, per concludere l'argomento PIN, che questo andrà inserito tutte le volte che si accende il Coldcard e sarà importante prestare attenzione alle due parole anti-phishing che compaiono dopo aver inserito il prefisso.
Specifichiamo anche che, dopo la creazione del PIN, ne sarà possibile anche la modifica dalle impostazioni del Coldcard.

> [!TRY]+ Pratica: Creazione del PIN
> !Creazione del PIN (Tabs Q+MK4)

> [!TRY]+ Pratica: Modifica del PIN
> > [!note] Vedi anche
> [Modifica del PIN (Coldcard Q)](pratica/02_modifica_del_pin_coldcard_q.md)

##### Creazione delle chiavi principali

Siamo arrivati al punto in cui la magia ha inizio. La gestione e la sicurezza dei bitcoin, in un arco temporale idealmente infinito, dipendono dalle chiavi. Sarà importante non perdere le chiavi (o meglio, non perdere la possibilità di ottenerle nuovamente, come vedremo tra non molto), ma ancor prima è importante conoscere le linee guida corrette che ne assicurano la giusta creazione. Per questo motivo non possiamo, in questo caso, tralasciare la teoria che sta alla base di questo importantissimo passaggio.

L'evento di creazione delle chiavi rappresenta l'apertura del proprio conto in bitcoin, in cui noi non siamo solo i correntisti ma siamo la banca stessa. Dalla creazione delle chiavi in avanti, dipenderà tutto da noi.

Sebbene la chiavi possano essere create solamente annotando i risultati di svariati lanci di una moneta o di un dado, utilizzare opportunamente il wallet rende decisamente più facile la vita.
La generazione completamente manuale implicherebbe anche la conoscenza estesa della matematica che ci sta dietro, mentre la generazione tramite wallet ci consente una più facile comprensione , senza compromettere l'affidabilità con cui le chiavi vengono generate.

Non in ultimo, con la creazione delle chiavi si aprirà una nuova superficie di attacco, che dovrà essere gestita con estrema attenzione.

Entriamo nel merito. La generazione delle chiavi ha inizio con la voce "New Seed Words" sul Coldcard, ma prima di procedere ulteriormente è importante comprendere il concetto di *entropia*.

> [!TIP]+ Approfondimento: Entropia
> > [!note] Vedi anche
> [Entropia](approfondimenti/01_entropia.md)

Ora andiamo sul ColdCard.

> [!TRY]+ Pratica: Modifica del PIN
> > [!note] Vedi anche
> [Modifica del PIN (Coldcard Q)](pratica/02_modifica_del_pin_coldcard_q.md)

Le 24 parole annotate hanno generato, mediante vari passaggi matematici, una chiave privata principale ed una chiave pubblica principale, che servono entrambe per gestire tutti i bitcoin associati a quelle chiavi.

## Difendere le 24 parole

Le 24 parole non devono assolutamente essere perse, in quanto rappresentano l'unico modo per rigenerare le chiavi principali; sia su questo stesso Coldcard sia su un qualunque altro wallet, hardware o software che sia.

In questo momento, facendo finta di avere dei bitcoin associati a queste chiavi:
- Perdere l'accesso al Coldcard ma avere le 24 parole, non significa perdere i bitcoin. Possiamo ricostruire le stesse chiavi pincipali su un altro wallet. 
- Perdere le 24 parole ma avere accesso al Coldcard, non significa perdere i bitcoin. Possiamo generare da zero una nuova coppia di chiavi tramite altre 24 parole e trasferirvi (non abbiamo ancora visto come si fa) i bitcoin con l'uso (firma digitale) del Coldcard.
- Perdere sia le 24 parole che l'accesso al Coldcard, significa perdere irrimediabilmente tutti i bitocin associati. Non vi è più nulla da fare. Sono persi per sempre.

Le 24 parole rappresentano l'unico modo, in caso di perdita dell'accesso al Coldcard, per ri-generare le chiavi principali su un altro wallet; quindi rappresentano una superficie di attacco che deve essere difesa da tutti i rischi associati.

I rischi che analizzeremo sono:
1) Perdita
2) Furto
3) Coercizione
4) Longevità

Analizziamoli uno alla volta:
1) Il rischio perdita introduce il problema della conservazione delle 24 parole in sicurezza e nel tempo. Alcune soluzioni potrebbero essere:
	 - fare dei backup multipli delle 24 parole, ancor meglio se su dei [supporti metallici](https://cryptotag.io/) resistenti sia all'acqua che al fuoco. Si noti che avere più copie, significa dover disporre di più luoghi sicuri in cui conservarle.
	 - conservarle in cassaforti o luoghi sicuri presso le proprie abitazioni, altre abitazioni considerate sicure o cassette di sicurezza presso banche.
	 - La conservazione digitale, per quanto sia una possibilità, è sempre un'opzione sconsigliata, sia in chiaro che in forma criptata. In ambito informatico vi sono una moltitudine di superfici di attacco che spesso non sono nemmeno immaginabili da chi non è esperto del settore (chi è veramente esperto sconsiglia questa opzione, citando la massima: *un computer sicuro è un computer spento*).
2) Il rischio furto è correlato al rischio di perdita. Così come il Coldcard, anche le 24 parole possono venire rubate. Si noti che se un ladro non è a conoscenza che possedete bitcoin, quasi certamente non cercherà in modo mirato le 24 parole. Alcune soluzioni potrebbero essere:
	- non dire a nessuno che possedete bitcoin; nè a conoscenti nè su internet.
	- murare (dietro ad un sifone e protette da una lastra di piombo, per schermare la piastra da un eventuale metal detector) la piastra contenente le 24 parole.
	- sotterrare in giardino (avvolgento la piastra con degli strati di gomma, per esempio delle camere ad aria per bicicletta, per proteggerla da fulmini) la piastra contenente le 24 parole.
	- conservare la piastra contenente le 24 parole in una cassetta di sicurezza presso una banca.
3) Se un ladro fosse informato sul fatto che possediamo bitcoin, oltre a cercare con ostinazione le 24 parole, potrebbe agire per coercizione. In questo caso, un'ottima soluzione è rappresentata dalla *negazione plausibile*: consiste nel fargli trovare una somma che lo renda contento, ma non il grosso del patrimonio, assumendo che lui non conosca a quanto ammonta in totale. Alcune applicazioni pratiche di negazione plausibile sono:
	- utilizzo della *passphrase*, detta anche venticinquesima parola, che in realtà può essere una *stringa alfanumerica* di lunghezza non superiore a 100 caratteri. L'uso di questa passphrase produce chiavi diverse rispetto a quelle che si otterrebbero con le sole 24 parole e, se ben conservata separatamente dalle 24 parole, nessuno può sapere della sua esistenza. Si ritorna però al problema della conservazione in sicurezza e nel tempo. Ricordiamo che, se usiamo la passphrase, essa dovrà essere complessa e possibilmente generata casualmente, in modo da risultare il più sicura possibile da eventuali attacchi di *brute-force* (forza bruta).
	- utilizzo del *trick PIN*: sotto coercizione, se il ladro non trova le 24 parole ci potrebbe costringere con la forza a sbloccare il nostro Coldcard tramite l'inserimento del PIN, costringendoci così a trasferirgli i bitcoin. Il trick PIN si tratta di un PIN differente da quello originale che, quando inserito, ci porterà ad una coppia di chiavi principali alternative, generate a loro volta da 24 parole alternative. Tutto risulterà perfettamente plausibile e funzionante, come se si trattasse dell'originale, e qui si potrà detenere una somma di bitcoin che possa accontentare il ladro, facendogli credere di aver avuto successo.
4) Ricordiamoci che nessuno vive per sempre e il giorno della morte non è mai noto. Assicuriamoci pertanto che qualcuno di fidato sappia dove e come accedere ai nostri bitcoin.

Esistono anche altri modi più elaborati per conservare in modo sicuro e nel tempo le 24 parole, ma già il solo uso della passphrase o del trick PIN possono rappresentare un modo molto efficace.
Se l'impostazione della passphrase la vedremo più avanti, l'impostazione del trick PIN la vedremo subito nel concreto.

Prendiamo il Coldcard e vediamo come impostarlo e come usarlo.

> [!TRY]+ Pratica: Uso del Trick PIN
> > [!note] Vedi anche
> [Uso del Trick PIN (Coldcard Q)](pratica/04_uso_del_trick_pin_coldcard_q.md)

Prima di riepilogare i concetti visti fino ad ora, mi rimane il dubbio che non sia chiara la relazione che intercorre tra le 24 parole e la coppia di chiavi principali. Un po' perchè non abbiamo ancora capito come sono fatte e a cosa servono le chiavi e un po' perchè fino ad ora abbiamo sempre accennato ma dato per scontato tale relazione.

Se in questo momento non si avesse voglia di approfondire, ci basti sapere che esiste una relazione di 1:1 tra le 24 parole e le chiavi principali. In altri termini, le 24 parole sono una rappresentazione mnemonica (per noi umani) delle chiavi principali, che invece sono costituite da stringhe alfanumeriche impossibili da ricordare e difficili da annotare senza commettere errori.

> [!TIP]+ Approfondimento: Relazione tra le chiavi e le 24 parole
> > [!note] Vedi anche
> [Relazione tra le chiavi e le 24 parole](approfondimenti/02_relazione_tra_le_chiavi_e_le_24_parole.md)
























---


> [!TIP]+ Approfondimento: Cassetta degli attrezzi
> > [!note] Vedi anche
> [Cassetta degli attrezzi](approfondimenti/03_cassetta_degli_attrezzi.md)



---

## Riepilogo

Vediamo di riepilogare, in sintesi, quello che abbiamo capito fino ad ora:
- Abbiamo accettato di approcciare BITCOIN in modo pratico: partendo dall'uso concreto e scendendo sui concetti teorici solo se necessario.
- Abbiamo capito che con la parola *bitcoin* ci riferiamo al concetto di moneta, mentre con la parola *Bitcoin* ci riferiamo all'architettura che ci sta dietro, ma che per il momento non abbiamo ancora introdotto.
- Abbiamo capito cos'è un wallet e l'abbiamo toccato con mano:
	- lo abbiamo configurato da zero creando il PIN
	- abbiamo capito come creare le chiavi in modo robusto (casuale)
	- abbiamo capito come conservare le 24 parole in modo sicuro
	- abbiamo inserito un trick PIN come ulteriore difesa da coercizione

Quali sono i punti ancora aperti?
- Infrastruttura Bitcoin
- Cosa sono e a cosa servono le chiavi principali
- Utilizzare la passphrase

Siamo pronti per ricevere ed inviare Bitcoin?
- NO
Cosa manca?
- Conoscere cosa sono le chiavi principali e a cosa servono (teoria)
- Perchè serve Sparrow Wallet e come si usa (pratica)
