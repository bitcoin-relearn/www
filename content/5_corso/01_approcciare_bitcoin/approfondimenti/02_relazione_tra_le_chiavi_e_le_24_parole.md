+++
title = "Relazione tra le chiavi e le 24 parole"
weight = 21
+++

Ora andiamo un po’ più nel dettaglio, per vedere con i nostri occhi come, partendo dall’entropia, si arriva alle chiavi principali. Per aiutarci, ho usato il sito [iancoleman.io/bip39](https://iancoleman.io/bip39/), che permette di inserire l’entropia e calcolare le **Seed Words** (le 24 parole). Vediamo insieme un esempio pratico.

**Partiamo dall’entropia.**  
Ho usato una moneta per fare 256 lanci, assegnando:
- **1** se esce testa
- **0** se esce croce

Ecco i risultati:  

`1100110111001000111100110011011000000101010010111000011110010110110101011000011001100100000100111001111100000101000011000010000010011001011111101010011101110111011001001010011010001100011110111011000111111010011000111010001010100010010011001010101110111111`

Ho poi raggruppato questi bit in **24 gruppi da 11 bit ciascuno**:

`11001101110 01000111100 11001101100 00001010100 10111000011 11001011011 01010110000 11001100100 00010011100 11111000001 01000011000 01000001001 10010111111 01010011101 11011101100 10010100110 10001100011 11011101100 01111110100 11000111010 00101010001 00100110010 10101110111 111(checksum)`

Ogni gruppo di bit è stato convertito da **binario a decimale** (usando una calcolatrice scientifica), ottenendo questi numeri:

`1646, 572, 1644, 84, 1475, 1627, 688, 1636, 156, 1985, 536, 521, 1215, 669, 1772, 1190, 1123, 1772, 1012, 1594, 337, 306, 1399, 1951(checksum)`

Applicando il [dizionario stardard BIP-39](https://github.com/bitcoin/bips/blob/master/bip-0039/english.txt), ho associato a ogni numero la sua parola corrispondente (l’ultima parola è il **checksum**, calcolato in base alle 23 parole precedenti). Questo sistema rende tutto molto più semplice da ricordare e da annotare:

`soccer, elegant, snow, appear, reveal, slice, figure, smart, bean, wealth, drink, donkey, obey, father, talk, network, midnight, talk, leader, shrug, clay, chaos, puzzle, view(checksum)`

A partire da questi stessi bit (generati dall’entropia e convertibili in parole mnemoniche), viene applicata una serie di passaggi matematici e crittografici che portano alla generazione di una **chiave privata principale**, una stringa alfanumerica come questa:

`xprv9y3ZuL7eDkjBCtq8MtYJj45RFnGkv7AKvet7gFWMSaYa8ZD6PRyJpqBH7ch1tE2pJB3ZgonoTbfi6ezA6umdvqJgXWVEHw8Uety69qYx3JV`

Osserviamola un attimo:
- Se inizia con una **"x"**, significa che è una chiave principale.
- Se dopo la "x" c’è **"prv"**, significa che è la **chiave privata**.
- Questa chiave privata principale viene generata **esclusivamente** da quei 256 bit ottenuti dall’entropia. Cambiare anche un solo bit porterebbe a 24 parole completamente diverse.

Potreste pensare: "E se qualcuno, per puro caso, replicasse la stessa entropia, potrebbe ottenere la mia stessa chiave privata?" Teoricamente sì, ma le probabilità sono **1 su 2^256** (un numero enorme, nell’ordine di **10^77**). Praticamente, è **impossibile** che accada.

Dalla chiave privata principale, attraverso altri passaggi matematici e crittografici (come la moltiplicazione su curva ellittica), viene generata in modo predicibile la **chiave pubblica principale**, una stringa alfanumerica come questa:

`xpub6C2vJqeY48HURNubTv5K6C29op7FKZtBHsoiUduxzv5Z1MYEvyHZNdVkxw1P5wFir2Pzj2npY5PUgSUV1i4k9CAh6nkjAFdsjNkkdU8QWNH`

Osserviamola anche qui:
- Se inizia con una **"x"**, è una chiave principale.
- Se dopo la "x" c’è **"pub"**, è la **chiave pubblica**.
- Questa chiave pubblica viene generata **solo ed esclusivamente** dalla corrispondente chiave privata principale. Una chiave privata diversa genera una chiave pubblica diversa.
- **Attenzione:** conoscere la chiave pubblica **non permette** di risalire alla chiave privata. I passaggi matematici sono **unidirezionali**: si può calcolare in una direzione, ma è impossibile tornare indietro.

**Perché è importante?**  
Quando capiremo a cosa servono le chiavi principali, vedremo che questa caratteristica **unidirezionale** è fondamentale per l’ecosistema Bitcoin. Per ora, basti sapere che possiamo condividere liberamente la chiave pubblica **senza rischi**, perché nessuno potrà mai risalire alla nostra chiave privata, che rimane il nostro segreto più prezioso.
