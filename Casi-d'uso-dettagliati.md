#Caso d'uso UC1: Transport Order 

**Portata:** Applicazione Drones-manager

**Livello:** Obiettivo utente

**Attore primario:** Maitre

**Parti interessate e interessi:** - Maitre: Vuole svolgere in maniera rapida ed efficiente il suo dovere, effettuando un ordine dal catalogo dei prodotti. 

**Pre-condizioni:** L'impresa è identificata e autenticata tramite login del maitre, ha accesso al servizio trasporto merci e ha già predisposto un catalogo di prodotti trasportabili.	

**Post-condizioni:** Il sistema prende in carico la gestione del trasporto della merce. Il sistema notifica all'addetto al drone i parametri necessari per il compimento del suo lavoro. Il sistema ha controllato il rispetto delle normative imposte. Le imposte sono state calcolate correttamente.

**Scenario principale di successo**

0. Maître richiede il servizio di trasporto.
1. Maître inizia un nuovo ordine.
2. Maître inserisce l'indirizzo di destinazione.
4. SYSTEM conferma che l'indirizzo di destinazione e l'itinerario di volo siano conformi alle normative vigenti.
5. Maître inserisce la quantità di ciascun prodotto da acquistare. 
6. SYSTEM mostra a runtime il prezzo finale, il costo dei prodotti e la quantità di carriers che verranno spediti.
7. Maître conferma la lista di prodotti da ordinare.
8. SYSTEM mostra un riepilogo di tutti i prodotti acquistati con relativa suddivisione nei carriers e costo dei prodotti, con informazioni su sconti applicati e costi di spedizione.

I punti 5 e 6 vengono ripetuti fino a che il Maître non conferma la lista dei prodotti da ordinare.
   
**Flussi alternativi:**

 4.a. L'indirizzo di destinazione immesso si trova ad una distanza maggiore di quella consentita oppure è in una zona soggetta a restrizioni sul volo.
      4.a.1. SYSTEM  notifica al Maître l'impossibilità di effettuare la consegna a tale indirizzo.
6.a. Maître non conferma la richiesta di trasporto merci
      6.a.1. SYSTEM annulla l’ordine

**Frequenza di ripetizione:** L'intero caso d'uso viene eseguito molteplici volte al giorno.

#Caso d'uso UC2: Sincronizza risorse 

**Portata:** Applicazione Drones-manager

**Livello:** Obiettivo utente

**Attore primario:** Maitre

**Parti interessate e interessi:** - Maitre: Vuole svolgere in maniera rapida ed efficiente il suo dovere, effettuando un ordine dal catalogo dei prodotti. 

**Pre-condizioni:** Il Maitre ha confermato la lista di prodotti da ordinare.	

**Post-condizioni:** Il sistema ha verificato la disponibilità in giornata di droni, addetti e piloti per l'esecuzione dell'ordine di consegna. Una volta individuate le risorse il sistema le ha associate temporaneamente all'ordine e ha notifica al Maitre il tempo stimato. Ricevuta la conferma dal Maitre il sistema le ha associate in modo definitivo.

**Scenario principale di successo**

0. Maître richiede il servizio di trasporto.
1. Maître inizia un nuovo ordine.
2. Maître inserisce l'indirizzo di destinazione.
4. SYSTEM conferma che l'indirizzo di destinazione e l'itinerario di volo siano conformi alle normative vigenti.
5. Maître inserisce la quantità di ciascun prodotto da acquistare. 
6. SYSTEM mostra a runtime il prezzo finale, il costo dei prodotti e la quantità di carriers che verranno spediti.
7. Maître conferma la lista di prodotti da ordinare.
8. SYSTEM mostra un riepilogo di tutti i prodotti acquistati con relativa suddivisione nei carriers e costo dei prodotti, con informazioni su sconti applicati e costi di spedizione.

I punti 5 e 6 vengono ripetuti fino a che il Maître non conferma la lista dei prodotti da ordinare.
   
**Flussi alternativi:**

 4.a. L'indirizzo di destinazione immesso si trova ad una distanza maggiore di quella consentita oppure è in una zona soggetta a restrizioni sul volo.
      4.a.1. SYSTEM  notifica al Maître l'impossibilità di effettuare la consegna a tale indirizzo.
6.a. Maître non conferma la richiesta di trasporto merci
      6.a.1. SYSTEM annulla l’ordine

**Frequenza di ripetizione:** L'intero caso d'uso viene eseguito molteplici volte al giorno.