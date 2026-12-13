+++
archetype = "chapter"
title = "Approcciare BITCOIN"
weight = 1
tags = ["bottom-up", "top-down", "architettura-informatica", "energia-incapsulata", "detenzione", "chiavi-principali", "wallet", "software", "hardware", "vulnerabilità", "air-gapped", "entropia", "open-source", "firmware", "negazione-plausibile", "passphrase", "stringa-alfanumerica", "brute-force", "trick-PIN"]
+++

## Introduzione

Approcciarsi a _Bitcoin_ può sembrare complicato. È un argomento vasto, che tocca molte discipline e può essere affrontato con diversi livelli di profondità, a seconda di quanto si vuole andare a fondo.

### Due approcci possibili

Per imparare qualcosa di complesso come Bitcoin, ci sono due strategie principali, ognuna con i suoi pro e contro. Non sono alternative rigide, anzi, spesso possono integrarsi a vicenda.

1. **Approccio bottom-up (dal basso verso l’alto)**
Si parte dalla teoria, approfondendo i concetti fondamentali prima di passare alla pratica. Questo metodo garantisce una solida comprensione di base e, una volta superati gli scogli iniziali, permette di operare in autonomia e con sicurezza. Il rischio? Rimanere bloccati nella teoria e non arrivare mai alla pratica.

2. **Approccio top-down (dall’alto verso il basso)**  
Si parte subito dalla pratica, approfondendo la teoria strada facendo. Questo metodo è più immediato e stimolante, ma può portare a un apprendimento meccanico, limitando la capacità di ragionare in situazioni nuove.

### Qual è il metodo migliore?

Dipende da tre fattori:  
- **Le conoscenze di base** → Da zero o già presenti?  
- **L’obiettivo** → Cosa vogliamo ottenere?  
- **Il tempo a disposizione** → Quanto ne abbiamo?

Non esiste un unico percorso valido per tutti: il metodo deve adattarsi alle esigenze di chi sta imparando.

### Il nostro approccio

Nel nostro caso:  
- Il gruppo ha competenze eterogenee  
- C’è voglia di passare subito alla pratica  
- Il tempo è limitato

Per questo, adotteremo inizialmente un approccio **top-down**: partiremo dall’operatività, affrontando solo i concetti essenziali, con il minimo di teoria necessaria per operare **in sicurezza e con consapevolezza**.

Da questo momento in poi, ogni concetto va capito. Io cercherò di mantenere il linguaggio chiaro, senza dare nulla per scontato, e adatterò il livello tecnico in base alle esigenze. Se necessario, ripeteremo i concetti più volte, finché non saranno chiari per tutti.

Iniziamo!

## Definizione di BITCOIN

Iniziamo con una domanda semplice: **cos’è Bitcoin?**

Bitcoin è un po’ come la luna: ha **due facce**.

1. **La prima faccia** è quella più visibile, che tutti conoscono: Bitcoin come _moneta_. È il valore che possiamo scambiarci, proprio come facciamo con l’euro o il dollaro.

2. **La seconda faccia** è meno evidente, ma altrettanto importante: è l’_architettura informatica_ che rende possibile lo scambio e la conservazione di Bitcoin in modo sicuro, senza bisogno di intermediari.

Da qui si apre un mondo di concetti e argomenti, quindi procediamo con ordine. Partiamo dalla faccia più immediata: **Bitcoin come moneta**.

### Concetto di moneta

Quando scriviamo _bitcoin_ con la _b_ minuscola, ci riferiamo alla moneta digitale, senza considerare l’infrastruttura che la supporta.

E subito sorgono alcune domande:

1. **È davvero una moneta?**  
2. **Posso toccarla?**  
3. **Dove si trova?**  
4.  **Perché ha valore?**  
5. **In cosa consiste questo valore?**

**1. È davvero una moneta?**  
Non sono un economista, quindi non voglio dare una risposta assoluta. Ognuno può farsi la propria idea, in base alla propria percezione.

**2. Posso toccarla?**  
No, _bitcoin_ non è un oggetto fisico. Non lo possiamo toccare, ma possiamo percepirlo attraverso strumenti digitali. È un _bene immateriale_, un _asset digitale_.

**3. Dove si trova?**  
Bella domanda! Ma per rispondere dobbiamo parlare dell’architettura di Bitcoin, quindi la rimandiamo a più tardi.

**4. Perché ha valore?**  
Qui mi interessa sentire la vostra opinione. Facciamo un elenco insieme delle risposte che vi vengono in mente.

**5. In cosa consiste questo valore?**  
Il valore di Bitcoin è **energetico**. Possiamo immaginarlo come _energia incapsulata_. Ma anche questo concetto è legato all’architettura, quindi lo approfondiremo più avanti.

#### Il concetto di moneta e lo scambio

Immaginiamo di essere una piccola comunità. Ognuno di noi produce un bene o un servizio, e decidiamo di scambiarceli utilizzando bitcoin come moneta. Abbiamo così creato un mercato interno, senza dipendere dal sistema finanziario tradizionale.

Ora, possiamo osservare il concetto di scambio da due punti di vista:  
- **Chi riceve bitcoin**  
- **Chi invia bitcoin**

Ma da dove iniziamo?

Pensiamoci un attimo.  
- Se _riceviamo_ bitcoin, significa che da quel momento iniziamo a detenerlo.  
- Se _inviamo_ bitcoin, significa che fino a quel momento lo stavamo detenendo.

Quindi, il concetto chiave è **la detenzione**.

E questo ci porta ad altre due domande fondamentali:  
- **Come si detiene bitcoin?**  
- **Quale strumento permette la detenzione?**

Ed è proprio da qui che ripartiamo!

### Detenere bitcoin

Per _detenere_ bitcoin serve una cosa ben precisa: una coppia di **chiavi principali** (_master keys_). Più precisamente:  
- **Una chiave pubblica principale**  
- **Una chiave privata principale**

Ma prima di entrare nel dettaglio, c’è un aspetto pratico fondamentale: **nell’uso quotidiano, non gestiamo direttamente queste chiavi**. Al loro posto utilizziamo un _wallet_ (portafoglio), che funge da gestore delle chiavi.

**Attenzione a non confondersi!**  
Il portafoglio tradizionale contiene moneta.  
Il _wallet_ Bitcoin, invece, **contiene chiavi, non monete**.

Quindi, detenere bitcoin significa **avere un wallet**, che, grazie alle chiavi principali, permette sia di conservarli sia di movimentarli.

Dal momento che stiamo adottando un approccio **top-down**, partiamo proprio dal wallet:  
- **Come si ottiene un wallet?**  
- **Come lo si usa per generare le chiavi principali?**

Ma prima di tutto, una domanda essenziale: **cos’è un wallet?**

## Wallet
### Che cos'è un wallet

Il **wallet** è lo strumento che ci permette di gestire i nostri bitcoin. È l’interfaccia tra noi e il nostro denaro digitale.

![01 - figure - high level layers](img/01_figure_high_level_layers.png)
Figure 1. Top-down layers

Esistono due tipi di wallet:  
- **Software wallet** – Programmi che funzionano su PC, tablet o smartphone.  
- **Hardware wallet** – Dispositivi fisici dedicati alla gestione sicura delle chiavi.

Per andare subito al dunque e lavorare in sicurezza, ci concentreremo su un **hardware wallet**. Perché? Perché qualsiasi software, per definizione, ha vulnerabilità intrinseche.

**La scelta migliore? Un wallet _air-gapped_**  
Un hardware wallet _air-gapped_ non si collega mai direttamente a un PC, tablet o telefono. Questo lo rende immune alle vulnerabilità del software.

Tra i vari modelli disponibili, il più completo e sicuro è il [Coldcard Q](https://coldcard.com/q), acquistabile dal sito [Coinkite](https://coinkite.com/).
Non è il più semplice da usare, ma è il migliore sotto ogni aspetto: sicurezza, funzionalità e perfino come strumento didattico.

#### Wallet e chiavi: il legame fondamentale

Come si vede nell’immagine, il **wallet è il primo livello di interazione** con Bitcoin. Ma attenzione: il wallet **non contiene bitcoin**, bensì le **chiavi** che permettono di gestirli.

Adesso passiamo alla pratica:  
- **Prima creiamo le chiavi**  
- **Poi capiamo cosa sono e a cosa servono**

### Creare le chiavi

Se è la prima volta che usiamo il Coldcard, il primo passo è **impostare il PIN**.
#### Creazione del PIN: prima linea di difesa

Il Coldcard custodirà le chiavi che ci permettono di gestire i nostri bitcoin. Questo significa che **deve essere protetto** da possibili attacchi. I rischi principali sono tre:

1. **Contraffazione** – Qualcuno potrebbe sostituire il nostro Coldcard con una copia compromessa.  
2. **Furto** – Se ci sottraggono il dispositivo, devono comunque **restare bloccati fuori**.  
3. **Coercizione** – Qualcuno potrebbe costringerci a sbloccarlo contro la nostra volontà (su questo torneremo più avanti).

Ecco come il PIN ci protegge:
**Struttura del PIN**: Il PIN è diviso in due parti:
- **Prefisso** (2-6 cifre)
- **Suffisso** (2-6 cifre)

1. **Difesa contro la contraffazione**  
Dopo aver inserito il prefisso, il Coldcard mostrerà due **parole anti-phishing**. Queste parole variano da dispositivo a dispositivo. Se ricordiamo le nostre parole, possiamo essere certi che il Coldcard che stiamo usando è quello originale e non una copia manomessa.

2. **Difesa contro il furto**  
Dopo aver inserito il suffisso, il Coldcard concederà l’accesso. Se qualcuno cercasse di forzarlo con tentativi a caso, dopo **13 errori il dispositivo si bloccherà per sempre**.

3. **Difesa contro la coercizione**  
Questo punto lo vedremo più avanti, perché le contromisure (Trick PIN) si attivano solo dopo la generazione delle chiavi.

**Da ricordare**:
- Il PIN andrà inserito **ogni volta che accendiamo il Coldcard**.  
- Le **due parole anti-phishing** dopo il prefisso sono fondamentali: assicurano che il dispositivo sia il nostro.  
- Dopo la configurazione iniziale, il PIN potrà essere **modificato dalle impostazioni** del Coldcard.
- Chi conosce il PIN è anche in grado di vedere a display le 24 parole e le potrebbe re-importare in un altro wallet, prendendo il controllo di tutti i bitcoin associati a quell'account.

> [!TRY]+ Pratica: Creazione del PIN
> - [Procedura per il Coldcard Q](pratica/01_creazione_del_pin_coldcard_q/index.md)
> - [Procedura per il Colcard MK4](pratica/01_creazione_del_pin_coldcard_mk4/index.md)

> [!TRY]+ Pratica: Modifica del PIN
> - [Procedura per il Coldcard Q](pratica/02_modifica_del_pin_coldcard_q/index.md)
> - [Procedura per il Colcard MK4](pratica/02_modifica_del_pin_coldcard_mk4/index.md)

#### Creazione delle chiavi principali

Siamo arrivati al momento cruciale: la creazione delle chiavi. **Qui inizia la magia.**

La sicurezza e la gestione dei bitcoin, potenzialmente per sempre, dipendono da questo passaggio. **Le chiavi non devono mai essere perse** (o meglio, non dobbiamo mai perdere la possibilità di ricostruirle, come vedremo tra poco). Ma prima ancora di generarle, è fondamentale sapere **come farlo nel modo corretto**.

**Pensiamoci un attimo:** creare le chiavi significa aprire il nostro "conto" in bitcoin, con la differenza che **non siamo solo correntisti... siamo la banca stessa**. Da qui in poi, **tutto dipende da noi**.

#### Come vengono create le chiavi?

In teoria, potremmo generarle manualmente lanciando un dado o una moneta e annotando i risultati. Ma questa strada richiede una conoscenza approfondita della matematica sottostante.

**Perché usare il wallet?**

- **Semplifica il processo**, senza compromettere la sicurezza.
- **Riduce il rischio di errori umani.**
- **Ci guida passo dopo passo.**

#### Attenzione: nuova superficie di attacco

Dal momento in cui creiamo le chiavi, apriamo anche una **nuova superficie di attacco**. Questo significa che dobbiamo gestirle **con estrema attenzione**, perché chiunque le conosca può **spendere i nostri bitcoin**.

#### Come si generano le chiavi con Coldcard?

1. Sul Coldcard, selezioniamo **"New Seed Words"**.  
2. Il dispositivo genererà **24 parole**, che rappresentano la nostra chiave in forma leggibile.  
3. Attraverso complesse operazioni matematiche, queste parole vengono trasformate in:

- **Chiave privata principale**
- **Chiave pubblica principale**

Queste due chiavi saranno la base per gestire i nostri bitcoin.

**Prossimo passo:** comprendere l'**entropia**, il cuore della sicurezza delle nostre chiavi.

> [!TIP]+ Approfondimento: Entropia
> [Entropia](approfondimenti/01_entropia.md)

**Vediamo subito come creare le chiavi principali sul Coldcard.**

> [!TRY]+ Pratica: Generazione delle chiavi principali
> - [Procedura per il Coldcard Q](pratica/03_generazione_delle_chiavi_principali_coldcard_q/index.md)
> - [Procedura per il Coldcard MK4](pratica/03_generazione_delle_chiavi_principali_coldcard_mk4/index.md)

Le **24 parole** che abbiamo annotato sono fondamentali: da loro, attraverso precisi passaggi matematici, si generano **la chiave privata principale** e **la chiave pubblica principale**, che servono per gestire **tutti** i bitcoin associati a queste chiavi.

### Difendere le 24 parole

#### Cosa succede se perdiamo le 24 parole?

Le 24 parole sono **l’unico modo** per rigenerare le chiavi e accedere ai bitcoin, sia su questo Coldcard che su qualsiasi altro wallet, hardware o software. Per capirlo meglio, facciamo finta di avere già dei bitcoin associati a queste chiavi:

- **Perdo l’accesso al Coldcard, ma ho le 24 parole?** Nessun problema, posso ricostruire le chiavi principali su un altro wallet.  
- **Perdo le 24 parole, ma ho ancora accesso al Coldcard?** Non perdo i bitcoin immediatamente, ma **se dovessi perdere anche il Coldcard, sarebbero irrecuperabili**. A quel punto dovrei trasferire i fondi su un nuovo wallet con un'altra coppia di chiavi.  
- **Perdo sia il Coldcard che le 24 parole?** Addio bitcoin, non c’è più nulla da fare. **Sono persi per sempre.**

**Quindi, proteggere le 24 parole è fondamentale.** Sono un bersaglio, una superficie di attacco, e dobbiamo difenderle da ogni rischio.

#### I rischi principali

Dobbiamo proteggerci da quattro rischi principali:

1. **Perdita**
2. **Furto**
3. **Coercizione**
4. **Longevità**

Vediamoli uno per uno.

#### Rischio 1: Perdita

Le 24 parole devono rimanere al sicuro **nel tempo**. Alcune strategie efficaci:

- **Backup multipli**, meglio se su supporti **metallici resistenti** ad acqua e fuoco, come quelli di [CryptoTag](https://cryptotag.io/) o soluzioni casalinghe come [DIYseed](https://diyseed.net/).
- **Conservarle in cassaforti o luoghi sicuri**, in casa o in cassette di sicurezza.  
- **Evitare la conservazione digitale.** Anche criptarle è rischioso: i computer hanno troppe vulnerabilità. **Un computer sicuro è un computer spento.**

#### Rischio 2: Furto

Un ladro potrebbe rubare il Coldcard o le 24 parole. Come difendersi?

- **Non dire a nessuno che possiedi bitcoin.** Né amici, né parenti, né internet.  
- **Nascondere bene le parole.**
	- Murarle dietro un sifone, schermate con piombo contro i metal detector.
	- Sotterrarle in giardino, protette da strati di gomma per resistere ai fulmini.
	- Conservarle in una cassetta di sicurezza bancaria.

#### Rischio 3: Coercizione

Se un ladro sa che hai bitcoin, potrebbe minacciarti per ottenere le chiavi. Qui entra in gioco la **negazione plausibile**: **fargli trovare qualcosa che lo accontenti, senza rivelare il grosso del patrimonio.**

Due tecniche fondamentali:

- **Passphrase (venticinquesima parola)**
	- Una frase segreta che **genera un set di chiavi completamente diverso**.
	- Se conservata separatamente, **nessuno può nemmeno sapere che esiste**.
	- Deve essere lunga e casuale, per resistere agli attacchi brute-force.

- **Trick PIN**
	- Un **PIN alternativo** che sblocca un wallet secondario, con una piccola somma di bitcoin.
	- Se un ladro ti costringe a sbloccare il Coldcard, **gli mostrerai questo wallet, senza esporre quello principale.**

#### Rischio 4: Longevità

Nessuno vive per sempre, e **non sappiamo quando sarà il nostro ultimo giorno**.

- Assicurati che **qualcuno di fidato sappia come accedere ai tuoi bitcoin**, senza mettere a rischio la tua sicurezza.

#### Mettiamo in pratica!
Esistono anche metodi più elaborati per proteggere le 24 parole, ma già l’uso della passphrase o del trick PIN può fare la differenza.

Ora passiamo alla pratica: **impostiamo subito il Trick PIN sul nostro Coldcard!**

> [!TRY]+ Pratica: Uso del Trick PIN
> - [Procedura per il Coldcard Q](pratica/04_uso_del_trick_pin_coldcard_q/index.md)
> - MK4

Prima di fare un riepilogo dei concetti visti finora, voglio chiarire un dubbio che potrebbe esservi rimasto: qual è la relazione tra le 24 parole e la coppia di chiavi principali? Forse non è ancora del tutto chiaro, sia perché non abbiamo ancora approfondito come sono fatte e a cosa servono le chiavi, sia perché finora abbiamo solo accennato a questa relazione, dandola un po’ per scontata.

Se al momento non avete voglia di entrare troppo nei dettagli, vi basta sapere che esiste una relazione **uno a uno** tra le 24 parole e le chiavi principali. In pratica, le 24 parole sono una rappresentazione **mnemonica** (pensata per noi umani) delle chiavi principali, che invece sono composte da stringhe alfanumeriche impossibili da memorizzare e difficili da trascrivere senza errori.

> [!TIP]+ Approfondimento: Relazione tra le chiavi e le 24 parole
> [Relazione tra le chiavi e le 24 parole](approfondimenti/02_relazione_tra_le_chiavi_e_le_24_parole.md)

### Difendere il Coldcard

<!-- TODO: faccio vedere che posso mostrare a display le 24 parole -->
<!-- TODO: quindi se un attaccante dovesse accedere al Coldcard, mi ruba l'account -->
<!-- TODO: faccio vedere che in ultima ratio posso distruggere le parole seme -->
<!-- TODO: e le posso re-importare al bisogno -->