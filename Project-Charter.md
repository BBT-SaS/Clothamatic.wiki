## Breve descrizione del problema

Il  progetto è stato preso in  considerazione in quanto risolve il problema fondamentale dell’organizzazione dei capi di abbigliamento in una complessa catena di negozi. Si vuole realizzare un server centralizzato, contenente le informazioni dei prodotti presenti nel magazzino di ogni negozio, così da facilitare la prenotazione da parte del cliente che cerca un determinato capo. Ogni capo dovrà essere legato al negozio in cui è conservato. 

I commessi saranno gli unici ad accedere al server. Dovranno avere un account, verificato al primo accesso al server. L’accesso dovrebbe quindi essere criptato per garantire sicurezza, attraverso algoritmi di criptazione a chiave asimmetrica.

## Risultati attesi
Il progetto risulterà in una gestione dei dati attraverso un DataBase che conterrà le informazioni geografiche e fiscali dei negozi, la descrizione dei capi o accessori in vendita con i prezzi e taglia (se necessario). L’applicazione che gestirà le manipolazioni dei dati nel DB sarà scritta con Java, e comunicherà con le applicazioni client attraverso il protocollo TCP, che permette ai pacchetti di arrivare sicuramente a destinazione. Quindi non bisognerà preoccuparsi per una possibile dispersione di file. 

Il prodotto finale dovrà essere alla portata anche dei meno esperti, implementando la velocità e facilità di ricerca. Quindi uno dei componenti principali a cui dedicare tempo è l’interfaccia front-end, che deve essere user-friendly e facile da utilizzare.

## Obiettivi
1. Gestione capi di abbigliamento nei magazzini

    I. Aggiunta di un prodotto nel sistema

        a. inserimento di un capo
            - attributi: codice capo, sesso, tipo, taglia, marca, colore, costo, materiale e immagine
        b. inserimento di un prodotto generico (portafogli, borse, deodorante, trucchi, etc.)
            - attributi: codice prodotto, tipo, marca, colore, costo, materiale e immagine 
        c. inserimento di una calzatura
            - attributi: codice calzatura, sesso, tipo, taglia, marca, colore, costo e immagine
    II. Ricerca di un prodotto nel sistema

        i. ricerca con singolo elemento
        ii. ricerca con elementi multipli
            a. tipo-marca
            b. tipo-sesso
            c. tipo-colore
            d. tipo-costo
            e. marca-colore
            f. costo-materiale