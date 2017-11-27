#Drones Manager#
**Document Vision 1.0**

![](https://github.com/MattiaCiolli/Drones-Manager/blob/master/Immagini%20Documento%20Visione/drone.jpg)

Matteo Polsinelli Davide Giancola Mattia Ciolli

## Introduzione

Questo documento di visione riguarda il progetto Drones Manager che verrà sviluppato da Matteo Polsinelli, Davide Giancola, Mattia Ciolli e Giovanna Melchiorre. Il team realizzerà un software di tipo client-server ideato per una società che fornisce servizi, ad altre aziende, mediante l’impiego di droni. Le tipologie di servizio sono diversificate:

1. consegna a domicilio di merci che possono richiedere anche particolari condizioni di trasporto (prodotti che devono essere conservati ad una fissata temperature e medicinali);
2. servizi di videosorveglianza e di ripresa eventi;
3. servizi di tipo pubblicitario ( tramite ad esempio striscioni );

**Perché i droni?**
Il drone è un velivolo estremamente versatile. Con piccole riconfigurazioni può essere trasformato da un mezzo di trasporto merci a un sistema di video sorveglianza e monitoraggio. Grandi compagnie di vendita online, come Amazon e Walmart, stanno sperimentando ad esempio servizi di consegna a domicilio proprio attraverso questi velivoli. Drones Deliver è pensato per quelle aziende che si stanno interessando a questo mercato emergente. Lo scopo del software è quello di permettere una efficiente e organizzata gestione della flotta dei droni. Inoltre si occupa dello scambio di informazioni tra l’azienda che possiede i velivoli e i propri clienti. I potenziali clienti sono piccole-medie imprese che vogliono, ad esempio, fornire servizi di consegna a domicilio ma che non possono permettersi un proprio sistema di trasporto.
Generalmente è possibile prevedere con una certa precisione i tempi di consegna, dato che, per quanto possibile, i droni si muovono in linea retta. Inoltre non sono soggetti ai “ritardi” tipici di altri sistemi (come ad esempio il traffico, lavori in corso, incidenti stradali).
Inoltre pensiamo a situazioni di emergenza (alluvioni, sismi, smottamenti ecc. ecc.) dove la rete stradale potrebbe essere compromessa. In questi casi l’utilizzo dei droni per la consegna di medicinali e beni di prima necessità si presta benissimo.

## Obiettivi del software

Drones Manager si pone come intermediario tra le piccole-medie imprese che hanno un contratto con la società che gestisce la flotta di droni.
Ad esempio supponiamo che arrivi un ordine di trasporto da uno dei clienti, in questo caso la Conad. Quest’ultima, tramite un software, comunicherà la destinazione e la merce da trasportare. Il Core Software di Drones Manager deve essere in grado di leggere l’ordine e selezionare la configurazione di drone adatta a quei prodotti. Ad esempio se nella lista ci sono surgelati, il drone dovrà avere un vano refrigerato. Quindi il core software segnalerà al client “Addetti ai droni” tutti gli step necessari per il completamento della missione.

![](https://github.com/MattiaCiolli/Drones-Manager/blob/master/Immagini%20Documento%20Visione/schema.png)

Il core software deve essere flessibile in quanto deve gestire e smistare richieste che arrivano da clienti eterogenei e che hanno quindi bisogni diversi. In più deve essere efficiente nelle strategie di impiego dei droni al fine di ottimizzare l’utilizzo dell’intera flotta.

## Stakeholder e Utenti

In questo progetto tra gli Stakeholders fondamentali identifichiamo i fruitori finali dei servizi, come ad esempio la persona a cui viene consegnato la merce trasportata. Questi individui sono coloro che fanno partire la catena di eventi al quale il software deve rispondere. L’obbiettivo finale del software, per il soddisfacimento dei bisogni dei Stakeholders, è quello di far arrivare un drone nella posizione e nel tempo richiesti.
Gli Stakeholders secondari da tenere in considerazione sono le leggi sull’aviazione, le quali possono variare di stato in stato e allo stesso tempo le leggi fiscali.
Una fetta degli utenti del software sono le piccole-medie imprese che vogliono usufruire dei servizi. Questi hanno bisogno di un’interfaccia che gli permetta la pianificazione delle attività in maniera pratica e veloce, nascondendo tutta la complessità che si cela dietro queste operazioni.
L’altra fetta di utenti è rappresentata da tutto il personale dell’azienda che possiede la flotta di droni. Tra questi possiamo menzionare l’amministratore di sistema, gli addetti ai droni (si occupano della configurazione fisica dei droni e della loro manutenzione) e i piloti.
Gli utenti sono ora meglio descritti nella seguente tabella.

|Utente        | Descrizione     | Responsabilità  |
| ------------- |:-------------| :-----|
| Piccole-medie imprese      | Utente che richiede servizi | Utente che richiede servizi|
| Amministratore del sistema     |  Gestisce i permessi per l’accesso al software dei vari utenti.  |   Gestisce i permessi per l’accesso al software dei vari utenti.|
| Addetto al drone     |  Gestisce gli aspetti logistici del drone. |   Riceve la missione (dal software) e prepara la configurazione fisica del drone per tale compito. A questo punto notifica al software che il velivolo è pronto alla partenza. In più esegue la manutenzione batterie ad qualora si necessario.|
| Pilota     |  Pilota il drone |  Riceve dal software la richiesta da portare a termine. Guida il drone attraverso gli step necessari e ne notifica di volta in volta lo status al software (in consegna, in rientro ecc).|