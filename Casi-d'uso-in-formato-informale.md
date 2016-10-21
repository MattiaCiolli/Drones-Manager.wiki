# Ideazione
## UC1 Consegna merce
Un cliente (della piccola-media impresa) richiede la consegna della merce a domicilio tramite drone. 
L'impresa invia la richiesta di consegna merci al sistema.
Il sistema analizza la lista della marce e l'indirizzo del destinatario per verificare i tempi di disponibiltà di droni, addetti ai droni e piloti.
L'impresa conferma la richiesta la sistema.
Il sistema notifica ai piloti e agli addetti i parametri della missione (configurazioni droni, orario partenza, indirizzo desrinazione, ...).

##  UC2 Amministra drone
L'addetto al drone riceve i parametri di configurazione del drone dal sistema.
L'addetto si reca presso il magazzino e prende il drone assegnato.
L'addetto controlla lo status del drone, ovvero se ci sono parti esterne visibilmente danneggiate.
Il drone è in buono stato e l'addetto utilizza il suo terminale per confermare l'effettivo utilizzo del veicolo assegnato.
L'addetto ripete la stessa procedura per tutte le parti necessarie per la missione (batteria, vano refrigerato, videocamera, ...).
L'addetto assembla il drone presso una postazione libera all'interno del magazzino.
Si reca con il veicolo assemblato presso la pista di decollo assegnata alla missione. L'addetto posiziona il drone e notifica al sistema che il veicolo è pronto al decollo.

## UC3 Esegui missione
Il sistema invia al pilota tutti gli step della missione. Il pilota fa decollare il drone e notifica al sistema il decollo stesso. Il drone notifica periodicamente la sua posizione GPS al sistema. Il sistema mostra tale posizione al pilota. Il pilota notifica al sistema l'atterraggio nella zona di carico. L'addetto carica il drone e una volta finito notifica al sistema che il drone è pronto al decollo (tramite pulsante fisico sul drone stesso). Il sistema notifica al pilota lo stato del drone. Il pilota porta il drone alla destinazione del cliente. Il pilota notifica al sistema l'atterraggio a destinazione. Il sistema notifica alla piccola-media impresa che il drone ha consegnato la merce. Il pilota cambia lo status e riporta il veicolo al magazzino. Il pilota notifica l'atterraggio presso il magazzino al sistema.

## UC4 Prenota drone
L'azienda richiede un servizio e viene riservato un drone per tale servizio in modo da far determinare al sistema se in un determinato momento sono disponibili droni.
L'azienda richiede un servizio (indipendentemente riprese, sorveglianza o pubblicità) al sistema che cerca un drone disponibile per la data del servizio richiesto. Insieme al drone prenota anche un pilota per quella data. Il sistema può prenotare lo stesso drone per più servizi in un giorno, facendo una stima sui tempi di ogni singola missione. Lo stato e la configurazione necessaria del drone sono salvati nel sistema e il drone rimane "occupato" da un'ora prima della missione fino alla fine della missione stessa più un ora. Il pilota "libererà" il drone una volta compiuta la missione. Nell'ora prima di questa, il drone viene preparato dall'addetto. Il sistema fornisce un preventivo all'azienda.
Le ore prima e dopo sono ore di "servizio" in cui i droni vengono configurati, riparati e ricaricati. Inoltre i piloti si prendono una pausa. Forse basta mezz'ora se le batterie sono smontabili.

## UC5 Gestisci merce
L'azienda effettua il login sul sistema e carica il proprio DB di prodotti, corredato da tipologie droni per ogni oggetto, sul DB del sistema (così basta comunicare data, posizione e codice prodotto). In questo modo l'addetto sa già come configurare il drone.

## UC6 Gestisci utenti
L'azienda richiede l'iscrizione al servizio all'amministratore. L'amministratore inserisce le credenziali dell'azienda nel sistema e le fornisce l'accesso alla parte "utente", quindi ai servizi dei droni. L'iscrizione viene notificata all'azienda dal sistema comunicandole le credenziali d'accesso via mail. I clienti sono salvati nel DB: Admin può modificare e cancellare i clienti tramite il sistema su richiesta dell'azienda o per motivi vati. 