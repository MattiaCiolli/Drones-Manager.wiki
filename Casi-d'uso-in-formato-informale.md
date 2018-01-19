# Ideazione
## UC1 Richiedi Trasporto
Il maitre accede al software, si identifica e richiede un nuovo servizio di trasporto tramite droni, iniziando un nuovo ordine; inserisce un indirizzo di destinazione che viene analizzato dal sistema per verificare che ricada in una zona raggiungibile, quindi valida. 
Il maitre visualizza la lista di prodotti dell’impresa a cui afferisce e inserisce la quantità di ciascun prodotto che vuole includere nell’ordine. 
Il sistema mostra il prezzo totale con il rispettivo costo di trasporto ed eventuali sconti applicati. 

##  UC2 Sincronizza risorse
Il Maitre richiede il tempo necessario per l'invio dei prodotti da ordinare. Il sistema sincronizza l'addetto, il pilota e i droni tramite le loro agende, cercando gli slot di tempo ottimali per eseguire l'ordine. Una volta trovati tali slot, mette in stallo le risorse e comunica il tempo preventivato per l'esecuzione dell'ordine al Maitre. Il Maitre conferma l'ordine accettando il tempo di esecuzione comunicato. Il sistema cambia lo stato delle risorse individuate da “reserved” a “busy”.


##  UC3 Amministra drone
L'addetto al drone visualizza la sua agenda.
L'addetto si reca presso il magazzino e prende il drone assegnato.
L'addetto controlla lo status del drone, ovvero se ci sono parti esterne visibilmente danneggiate.
Il drone è in buono stato e l'addetto utilizza il suo terminale per confermare l'effettivo utilizzo del veicolo assegnato.
L'addetto ripete la stessa procedura per tutte le parti necessarie per la missione (batteria, vano refrigerato, videocamera, ...).
L'addetto assembla il drone presso una postazione libera all'interno del magazzino.
Si reca con il veicolo assemblato presso la pista di decollo assegnata alla missione. L'addetto posiziona il drone e notifica al sistema che il veicolo è pronto al decollo.

## UC4 Esegui missione
Il sistema invia al pilota tutti gli step della missione. Il pilota fa decollare il drone e notifica al sistema il decollo stesso. Il drone notifica periodicamente la sua posizione GPS al sistema. Il sistema mostra tale posizione al pilota. Il pilota notifica al sistema l'atterraggio nella zona di carico. L'addetto carica il drone e una volta finito notifica al sistema che il drone è pronto al decollo (tramite pulsante fisico sul drone stesso). Il sistema notifica al pilota lo stato del drone. Il pilota porta il drone alla destinazione del cliente. Il pilota notifica al sistema l'atterraggio a destinazione. Il sistema notifica alla piccola-media impresa che il drone ha consegnato la merce. Il pilota cambia lo status e riporta il veicolo al magazzino. Il pilota notifica l'atterraggio presso il magazzino al sistema.

## UC5 Riserva drone
Un piccola media impresa ha bisogno di un servizio per il quale è necessario riservare uno o più droni in delle date specifiche.
L'amministratore di sistema inserisce i dati del contratto stipulato (indipendentemente riprese, sorveglianza o pubblicità) al sistema che cerca un drone disponibile per la data del servizio richiesto. Insieme al drone prenota anche un pilota per quella data. Il sistema può prenotare lo stesso drone per più servizi in un giorno, facendo una stima sui tempi di ogni singola missione. Lo stato e la configurazione necessaria del drone sono salvati nel sistema e il drone rimane "occupato" da un'ora prima della missione fino alla fine della missione stessa più un ora. Il pilota "libererà" il drone una volta compiuta la missione. Nell'ora prima di questa, il drone viene preparato dall'addetto.
Le ore prima e dopo sono ore di "servizio" in cui i droni vengono configurati, riparati e ricaricati. Inoltre i piloti si prendono una pausa. Forse basta mezz'ora se le batterie sono smontabili.

## UC6 Gestisci merce
L'amministratore della piccola media impresa effettua il login sul sistema. Carica, sul database di drones manager, la lista della merce che intende trasportare. Questi oggetti hanno 3 caratteristiche: 
* "Peso" ( Light, normal, heavy)
* "Dimensioni" (Small, medium, large)
* "Tipologia Trasporto" (Caldo, Freddo, Normale)
Per ogni prodotto l'operatore sceglie un valore di ciascuna delle tre caratteristiche sopra elencate.

## UC7 Gestisci utenti
L'azienda richiede l'iscrizione al servizio all'amministratore. L'amministratore inserisce le credenziali dell'azienda nel sistema e le fornisce l'accesso alla parte "utente", quindi ai servizi dei droni. L'iscrizione viene notificata all'azienda dal sistema comunicandole le credenziali d'accesso via mail. I clienti sono salvati nel DB: Admin può modificare e cancellare i clienti tramite il sistema su richiesta dell'azienda o per motivi vati. 