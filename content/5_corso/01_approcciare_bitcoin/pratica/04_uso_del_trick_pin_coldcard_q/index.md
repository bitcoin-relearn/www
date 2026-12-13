+++
title = "Uso del Trick PIN (Coldcard Q)"
weight = 46
+++

## Step 01: Accendere il Coldcard Q

![01.01.Q](img/01.01.Q.png)

---

## Step 02: Settings

![04.02.Q](img/04.02.Q.png)

Selezionare "Settings"
Premere ENTER per confermare.

---

## Step 03: Login Settings

![02.04.Q](img/02.04.Q.png)

Selezionare "Login Settings"
Premere ENTER per confermare.

---

## Step 04: Trick PINs

![04.04.Q](img/04.04.Q.png)

Selezionare "Trick PINs"
Premere ENTER per confermare.

---

## Step 05: Add New Trick

![04.05.Q](img/04.05.Q.png)

Selezionare "Add New Trick"
Premere ENTER per confermare.

---

## Step 06: Prefisso New Trick PIN

![04.06.Q](img/04.06.Q.png)

Inserire il prefisso del nuovo Trick PIN.
Premere ENTER per confermare.

---

## Step 07: Suffisso New Trick PIN

![04.07.Q](img/04.07.Q.png)

Annotare le due parole antipishing.
Inserire il suffisso del nuovo Trick PIN.
Premere ENTER per confermare.

---

## Step 08: Duress Wallet

![04.08.Q](img/04.08.Q.png)

Selezionare "Duress Wallet".
Premere ENTER per confermare.

---

## Step 09: Leggere le indicazioni

![04.09.Q](img/04.09.Q.png)

Leggiamo le note che compaiono a display ed osserviamo che questo trick non ha effetti collaterali.
Premere ENTER per confermare.

---

## Step 10: BIP-85 Wallet #1

![04.10.Q](img/04.10.Q.png)

Selezionare "BIP-85 Wallet #1", anche se al momento non ci è chiaro il significato, che capiremo più avanti.
Premere ENTER per confermare.

---

## Step 11: Leggere le indicazioni

![04.11.Q](img/04.11.Q.png)

Anche in questo caso non ci risulterà chiaro il significato dell'informativa. Non preoccupiamocene per il momento.
Premere ENTER per confermare.

---

## Step 12: Leggere le indicazioni

![04.12.Q](img/04.12.Q.png)

Verifichiamo che il riepilogo riporti correttamente il Trick PIN.
Premere ENTER per confermare.

---

## Step 13: Verifica delle operazioni

![04.13.Q](img/04.13.Q.png)

Verificare con l'immagine sopra di avere eseguito correttamente le operazioni.
Premere CANCEL per tornare al menu precedente.

---

## Step 14: Verifica delle operazioni

![04.14.Q](img/04.14.Q.png)

Verificare con l'immagine sopra di avere eseguito correttamente le operazioni.

![03.06.1.Q](img/03.06.1.Q.png)

Annotiamo il *master fingerprint*, presente nella barra superiore del display.
Ora proveremo a spegnere e riaccendere il Coldcard Q, inserendo il nuovo Trick PIN.

---

## Step 15: Riavviare il Coldcard Q

![01.01.Q](img/01.01.Q.png)

Spegnere il Coldcard Q e, successivamente, accenderlo nuovamente.

---

## Step 16: Inserire il prefisso del Trick PIN

![01.07.Q](img/01.07.Q.png)

Premere ENTER per confermare.

---

## Step 17: Inserire il suffisso del Trick PIN

![01.08.Q](img/01.08.Q.png)

Notiamo che le parole antipishing sono diverse da quelle che si ottengono con il PIN originale.
Premere ENTER per confermare.

---

## Step 18: Accesso al Coldcard Q (con il Trick PIN)

![04.18.Q](img/04.18.Q.png)

Notiamo che il *master fingerprint* è differente e poichè è legato alla chiave pubblica, che a sua volta viene generata a partire dalla chiave privata, significa che questo wallet è composto da chiavi principali differenti rispetto al wallet originale!
E soprattutto, non c'è modo per l'attaccante di capire che non si tratta del wallet originale.

---

## Step 19: Verifica delle 24 parole (con il Trick PIN)

![04.19.Q](img/04.19.Q.png)

Se visualizziamo le 24 parole (come già imparato in precedenza), noteremo che sono diverse da quelle generate con il PIN originale.
Si tratta a tutti gli effetti di un altro wallet, che possiamo utilizzare anche realmente, ma che possiamo destinare per un'eventuale attacco coercitivo.
Poichè l'uso del Trick PIN non ha effetti collaterali, dovrebbe essere usato sempre; se lo rendiamo facile da trovare, per esempio su un foglio posto nei paraggi del Coldcard Q, possiamo avere ottime garanzie che l'attaccante si senta soddisfatto nel trovare una certa somma accedendo con il trick PIN e rubando le 24 parole *truccate*.

---
