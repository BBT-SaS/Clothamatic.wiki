Esistono 3 livelli applicativi:

1. Livello di **presentazione**: si occupa di gestire la logica di presentazione, quindi l'interazione dell'utente. Comunemente chiamato **front-end**;
2. Livello di **logica applicativa**: si occupa delle funzioni da mettere a disposizione all'utente - **middleware**;
3. Livello di **accesso ai dati**: si occupa della gestione dell'informazione (con DataBase) - **back-end**.

**Un'applicazione distribuita è costituita da due o più task eseguiti in contemporanea su due macchine separate, interconnesse fra loro.**

Questi livelli applicativi possono essere installati su macchine diverse, chiamate **Tier**. 

Ci sono diverse possibili configurazioni:
* **Single Tiered**: tutti e tre i livelli sono integrati in una singola macchina.
* **Two Tiered**: i tre livelli sono divisi fra una _macchina utente_, che ospita il front end, e la _macchina server_, che ospita la logica di accesso ai dati. Il livello di logica applicativa può essere ospitata indifferentemente sia dal server che dal client.
* **Three Tiered**: ogni livello ha una macchina dedicata. È possibile che l'utente non abbia nessun livello, accendendo al front-end tramite web (es. Dynamic website).

A seconda della configurazione, il client si può ancora distinguere in due categorie:
* **fat client**: a livello utente bisogna costruire una logica per permettere all'utente di accedere ai dati.
* **thin client**: sfruttando strutture pre-esistenti (es. web browser), l'applicazione può risparmiare sulla logica applicativa e migliorare le prestazioni anche per computer datati.

