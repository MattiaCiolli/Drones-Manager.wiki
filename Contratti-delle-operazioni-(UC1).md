# CO1: nuovoOrdine

**Operazione** nuovoOrdine()

**Riferimenti** caso d'uso: Richiedi Trasporto Merci

**Precondizioni** nessuna

**Postcondizioni** 
* E' stato creata un'istanza ord di tipo **Ordine** ( creazione istanza )
* ord è stata associata con maitre  ( associazione formata )
* ord è stata associata con Impresa ( associazione formata )

# CO2: inserisciDestinazione

**Operazione** inserisciDestinazione(indirizzo:Indirizzo)

**Riferimenti** caso d'uso: Richiedi Trasporto Merci

**Precondizioni** è in corso la verifica delle specifiche dell'ordine.

**Postcondizioni** 
* E' stata creata un'istanza itiner di tipo **Itinerario** ( creazione istanza )
* E' stato associato itiner con normative di tipo **Normative** ( associazione formata )
* E' stato associato ordine con itiner ( associazione formata )
* E' stato inizializzato l'attributo itiner.indirizzo con l'indirizzo di destinazione ( modifica attributo )
* E' stata istanziata la classe lMerce di tipo **ListaMerce**  ( creazione istanza )
* E' stato associato lMerce con ord ( associazione formata )

# CO3: selezionaProdotto

**Operazione** selezionaProdotto(idMerce:integer, quantità:integer)

**Riferimenti** caso d'uso: Richiedi Trasporto Merci

**Precondizioni** è in corso la verifica delle specifiche dell'ordine.

**Postcondizioni** 

* E' stata istanziata la classe merce di tipo **Merce** ( creazione di istanza )
* E' stata associata la classe lMerce con la classe merce ( associazione formata )
* E' stata associata la classe descrizioneMerce con la classe merce ( associazione formata )
* E' stato modificato l'attributo merce.quantità ( modifica attributo )
* E' stata associata la classe DroniNecessari con ord ( associazione formata )
* E' stata istanziata la classe preventivo di tipo **Preventivo** ( creazione di istanza )
* E' stata associata ord con preventivo ( associazione formata )

# CO4: confermaMerce

**Operazione** confermaMerce()

**Riferimenti** caso d'uso: Richiedi Trasporto Merci

**Postcondizioni** 

* E' stata istanziata la classe task di tipo **Task** ( creazione di istanza )
* E' stato associata ord con task ( associazione formata )
* E' stato associato task con **Scheduler** ( associazione formata )
* task.droniAssegnati, task.addettiDroniAssegnati, task.pilotiAssegnati sono state inizializzate ( modifica di attributo )
* agendaPilota.slot[], agendaDrone.slot[], agendaAddettoDrone.slot[] è stato assegnato il valore stallo ( modifica di attributo ) 

# CO5: confermaOrdine

**Operazione** confermaOrdine()

**Riferimenti** caso d'uso: Richiedi Trasporto Merci

**Postcondizioni** 

* E' stato modificato l'attributo ordine.stato ( modifica attributo )
* agendaPilota.slot[], agendaDrone.slot[], agendaAddettoDrone.slot[] è stato assegnato il valore occupato ( modifica di attributo )
* E' stata associata pilota, drone, addetto al drone a task ( associazione formata )
