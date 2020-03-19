## Breve descrizione del progetto

La richiesta è stato presa in  considerazione in quanto risolve il problema fondamentale dell’organizzazione dei capi di abbigliamento in una complessa catena di negozi. Si vuole realizzare un server accessibile a qualunque sede, contenente le informazioni dei prodotti presenti nel magazzino, così da facilitare la prenotazione da parte del cliente che cerca un determinato capo. Ogni capo dovrà essere legato al negozio in cui è conservato.

Esisteranno due tipi di utenti che possono accedere al database: i commessi e gli utenti. I dipendenti dovranno avere un account, verificato al primo accesso al server. Gli utenti invece potranno cercare i capi presenti nel magazzino attraverso uno degli appositi terminali, che dovranno essere situati in ogni sede.

## Risultati attesi
Il progetto risulterà in una gestione di due parti fondamentali: il front-end e il back-end. I dati di ogni capo saranno salvati  in un database che conterrà le informazioni geografiche e fiscali dei negozi, la descrizione dei capi o accessori in vendita con i prezzi e taglia (se necessario). L'interfaccia utente dovrà essere differente per il tipo di utente che si considera:
 * per i dipendenti, si prevede un login che permetterà di accedere a funzionalità più avanzate, come l'aggiunta, la modifica e la rimozione di un capo.
 * per i clienti non è necessario il login, e avranno due scelte: cercare se un capo è disponibile in negozio e prenotarlo. Alla scelta di prenotazione l'utente dovrà compilare un form con le sue informazioni di contatto.

**Uno dei componenti principali a cui dedicare tempo è l’interfaccia front-end. Il prodotto finale dovrà essere user-friendly e facile da utilizzare anche per i meno esperti.**

## Obiettivi
1. Gestione capi di abbigliamento nei magazzini<br>
&emsp;I. Aggiunta di un prodotto nel sistema<br>
&emsp;&emsp;a. inserimento di un capo<br>
&emsp;&emsp;&emsp;- attributi: codice capo, sesso, tipo, taglia, marca, colore, costo, materiale e immagine<br>
&emsp;&emsp;b. inserimento di un prodotto generico (portafogli, borse, deodorante, trucchi, etc.)<br>
&emsp;&emsp;&emsp;- attributi: codice prodotto, tipo, marca, colore, costo, materiale e immagine <br>
&emsp;&emsp;c. inserimento di una calzatura<br>
&emsp;&emsp;&emsp;- attributi: codice calzatura, sesso, tipo, taglia, marca, colore, costo e immagine<br>
&emsp;II. Ricerca di un prodotto nel sistema<br>
&emsp;&emsp;i. ricerca con singolo elemento<br>
&emsp;&emsp;ii. ricerca con elementi multipli<br>
&emsp;&emsp;&emsp;a. tipo-marca<br>
&emsp;&emsp;&emsp;b. tipo-sesso<br>
&emsp;&emsp;&emsp;c. tipo-colore<br>
&emsp;&emsp;&emsp;d. tipo-costo<br>
&emsp;&emsp;&emsp;e. marca-colore<br>
&emsp;&emsp;&emsp;f. costo-materiale<br>
&emsp;III. Rimozione di un prodotto dal sistema<br>
&emsp;&emsp;a.rimozione dalla ricerca<br>
2. Terminale<br>
&emsp;I. Componenti Hardware<br>
&emsp;&emsp;a. Touchscreen<br>
&emsp;&emsp;b. Scanner codice a barre<br>
&emsp;&emsp;c. Collegamento alla rete interna tramite scheda Wireless<br>
&emsp;II. Software<br>
&emsp;&emsp;a. Interfaccia front-end dedicata ai clienti
3. Clothamatic<br>
&emsp;I. Pagina di login<br>
&emsp;&emsp;i. Login<br>
&emsp;&emsp;&emsp;a. Tramite ID & password<br>
&emsp;&emsp;&emsp;b. Tramite username & password<br>
&emsp;&emsp;ii. Richiesta di recupero ID/username<br>
&emsp;&emsp;iii. Richiesta di recupero password<br>
&emsp;II. Pagina di inserimento del prodotto<br>
&emsp;III. Pagina di ricerca del prodotto<br>
&emsp;&emsp;i. Ricerca prodotto<br>
&emsp;&emsp;ii. Eliminazione prodotto (per gli utenti autorizzati)<br>
&emsp;&emsp;iii. Prenotazione prodotto<br>

## Attori Principali e loro ruolo (stakeholders)<br>
1. Project Manager - Lorenzo Bafunno<br>
2. Cliente - Azienda Challenger Software<br>
3. Sviluppatori - Tutti i componenti dell'azienda BBT SaS<br>
4. Autori documenti - Tutti i componenti dell'azienda BBT SaS<br>
5. Utenti - Clienti che prenotano e comprano capi, amministratore sistema, dipendenti che gestiscono l'inserimento e la rimozione dei capi dal sistema DB, installatori e formatori (azienda IronBuild)<br>
6. Altri - Negozi che ospiteranno i terminali<br>

## Ambito del progetto<br>
I vincoli che l'azienda Challengers Software ci ha dato sono:<br>
&emsp;I. Interfaccia User-Friendly<br>
&emsp;&emsp;i. L'applicazione lato server deve essere preferibilmente essere scritta con Java<br>
&emsp;&emsp;ii. L'interfaccia deve essere semplice e intuitiva<br>
&emsp;&emsp;iii. L'interfaccia si deve basare sul colore viola (HTML color #482f8f)<br>
&emsp;II. Sicurezza nei login<br>
&emsp;III. Terminali in ogni negozio<br>
&emsp;&emsp;i. I terminali dovranno riconoscere e leggere i codici a barre<br>
&emsp;&emsp;ii. I terminali dovranno avere un touchscreen<br>
&emsp;&emsp;iii. I terminali dovranno essere collegati alla rete interna per connettersi al DB<br>
&emsp;IV. I clienti dovranno aggiungere le loro generalità alla fine della prenotazione del capo richiesto<br>
&emsp;V. Per i dipendenti che perdono le loro credenziali di accesso dovrà essere disponibile un richiesta di recupero credenziali<br>

## Analisi dei rischi<br>
I rischi in cui possiamo incorrere durante lo sviluppo e la progettazione di questo progetto sono:<br>
&emsp;I. Mancanza di dettagli importanti causati da un'incomprensione o da una mancata richiesta specifica<br>
&emsp;II. La qualità del prodotto finale potrebbe non soddisfare le aspettative del cliente<br>
&emsp;III. Superamento dei tempi previsti a causa di cambi di idee improvvisi del cliente<br>
&emsp;IV. Superamento del budget causa spese impreviste<br>
&emsp;V. Imprevisti tecnici (perdita di dati, errori hardware)<br>
&emsp;VI. Compromissioni nella sicurezza dei sistemi (accessi non autorizzati al sistema, errori nella gestione della sicurezza)<br>

![WBS-Clothamatic](https://user-images.githubusercontent.com/43414688/77064095-1c33c600-69df-11ea-86bf-6e1f7042b9d7.png)


## Piano logico-temporale<br>

## Piano dei costi<br>

## Milestones<br>

