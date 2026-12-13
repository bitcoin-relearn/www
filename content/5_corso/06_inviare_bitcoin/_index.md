+++
archetype = "chapter"
title = "Inviare bitcoin"
weight = 6
+++

## Fisionomia di una Transazione

Finalmente è arrivato il momento in cui capiremo come preparare e inviare una transazione in uscita.

Sarà necessario introdurre ulteriori concetti teorici, assolutamente necessari anche in questo caso, ma che conferiranno piena autonomia nell'operatività.

Riprendendo i concetti visti nella ricezione di bitcoin, ricorderemo che il valore ricevuto, il bitcoin appunto, è associato ad un'indirizzo. Anche nelle transazioni in uscita, gli indirizzi giocano un ruolo essenziale.

Infatti, non è la moneta a circolare, ma ciò che avviene è un passaggio di controllo di una certa quantità di satoshi, da un indirizzo ad un'altro. Ma cosa intendo con il termine *controllo*? Intendo dire che solo chi possiede la chiave privata associata ad un indirizzo, ha la possibilità di trasferire tutto o parte del valore che vi è associato.

La chiave privata, consente infatti di forgiare una particolare serratura, che può essere sbloccata solo dal mittente ed il cui valore verrà trasferito sull'indirizzo del destinatario, che sarà l'unico, se lo vorrà, a sbloccare a sua volta tale somma.

Il fatto che una quantità di bitcoin venga trasferito da un indirizzo ad un altro viene registrato pubblicamente e convalidato in un tempo pari a circa 10 minuti. In questo processo, la chiave privata non viene mai rivelata.

Se vogliamo scendere un po' più nel dettaglio, il mittente che possiede la chiave privata apporrà la cosiddetta *firma digitale*, che rappresenta l'atto pubblico con cui si trasferisce l'importo desiderato.

La firma digitale è interamente basata sulla crittografia, che la rende sicura, pubblica ed esente da qualunque intermediario. Consente a tutti di verificare che il mittente possedesse con certezza l'importo che voleva trasferire e che l'indirizzo del destinatario sia l'unico autorizzato a ricevere tale somma.

Ora che abbiamo fissato i concetti di base, vediamo la rappresentazione schematica di una transazione:

<!-- TODO: immagine input - output -->
Notiamo dall'immagine che una transazione è composta da un INPUT e un OUTPUT. L'INPUT è sotto il controllo del mittente che vuole inviare denaro, mentre l'OUTPUT è sotto il controllo del destinatario dei fondi stessi.
Il mittente, utilizzerà la sua chiave privata per sbloccare i suoi fondi e per trasferirli al destinatario. Grazie alla chiave privata verrà calcolata una firma digitale, che assicura la validità, la sicurezza e l'immutabilità di tale transazione. Il valore che si desidera scambiare, una volta sbloccato dal mittente, passa sotto al controllo del destinatario, che solo tramite la sua chiave privata sarà in grado di sbloccarlo a sua volta. Il saldo trasferito è passato da un indirizzo ad un altro, quest'ultimo controllato dal destinatario e non più dal mittente.
Il tutto avviene senza un intermediario, ma con la scrittura di questa transazione in un registro pubblico distribuito su tutta le rete Bitcoin (che vedremo nella seconda parte del corso come si compone).


Ora entriamo un po' più nel concreto:

<!-- TODO: immagine indirizzo - indirizzo+resto+fee -->
Come si vede dall'immagine, anche una transazione semplice che prevede un indirizzo di input e un indirizzo di output, in realtà produce 3 output:
- il primo è l'indirizzo del destinatario, ovvero colui che riceverà i fondi
- il secondo sono delle fee, a carico del mittente, che copriranno le spese per transazione
- il terzo è il resto, che ritornerà al mittente su un indirizzo differente, ma sempre sotto il controllo del mittente stesso.

Vediamo come mai, molto spesso noteremo un output di resto nelle nostre transazioni in uscita.

## UTXO

Ogni volta che riceviamo dei satoshi, di fatto tale valore viene ricevuto da uno degli indirizzi sotto al nostro controllo.
Il gestore di wallet, nel nostro caso Sparrow Wallet, per garantire il massimo livello di privacy (che approfondiremo meglio nella prossima sezione), mette a disposizione ogni volta un indirizzo di ricezione diverso.
Così facendo, tutte le somme che riceviamo sui vari indirizzi, è come se costituissero delle banconote. Immaginiamocele come delle vere e proprie banconote cartacee, che poi utilizzeremo una volta che avremo necessità di pagare qualcuno.
Ebbene, quando avremo bisogno di fare una spesa, è poco probabile che avremo una banconota con esattamente l'importo che vorremo spendere. Per questo motivo, il gestore di wallet andrà a selezionare il minimo numero di banconote per raggiungere il valore da transare, ma quasi sicuramente eccederà un po' e quell'eccesso ci verrà restituito come resto; esattamente come quando paghiamo 1,20 euro per un caffè con una moneta da 2 euro e riceviamo 0,80 euro di resto.

Ciò di cui si occupa il gestore di wallet, comprende anche la scelta del/dei UTXO da impiegare in una transazione in uscita. Fortunatamente, Sparrow Wallet permette anche all'utente di avere il pieno controllo sugli UTXO da utilizzare.
Questa possibilità è particolarmente importante, perchè essendo tutte le transazioni pubbliche, il che significa che lo sono anche input e output, è possibile fare molte deduzioni e in alcuni casi ciò potrebbe violare in modo impattante la nostra privacy.

L'utilizzo consapevole degli UTXO lo vedremo in questo modulo, mentre le implicazioni sulla privacy le approfondiremo nel modulo successivo.


## Inviare Bitcoin

##### Preparare la transazione

Finalmente, ora abbiamo appreso tutti i concetti per poter passare alla pratica di preparare una transazione in uscita con Sparrow Wallet.

<!-- TODO: pratica (prima faccio vedere un trasferimento semplice, da 1 addr a 1 addr) -->
##### Calcolo delle fees

<!-- TODO: questa sezione la metto direttamente dentro alla pratica? Forse si... -->
##### Firmare e propagare la transazione

<!-- TODO: anche questa va dentro alla pratica -->
##### Verifica della transazionee

<!-- TODO: anche questa va dentro alla pratica -->
##### Sbloccare la transazione, aumentando le fees

<!-- TODO: anche questa va dentro alla pratica -->
<!-- TODO: approfondimento+pratica(?): creare transazioni con più input e più output. magari evito la pratica, ma faccio vedere solo come impostare la transazione. -->