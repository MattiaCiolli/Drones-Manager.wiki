# CO1: nuovoOrdine

**Operazione** newOrder()

**Riferimenti** caso d'uso: Richiedi Trasporto

**Precondizioni** 
* Il maitre ha effettuato il login 

**Postcondizioni** 
* E' stato creata un'istanza ord di tipo **TransportOrder** ( creazione istanza )
* ord è stata associata con maitre  ( associazione formata )

# CO2: insertAddress

**Operazione** insertAddress(deliverAddress, enterpriseAddress)

**Riferimenti** caso d'uso: Richiedi Trasporto

**Precondizioni** è stato creato un nuovo ordine.

**Postcondizioni** 
* E' stata creata un'istanza addr di tipo **Address** ( creazione istanza )
* E' stato associato order con addr ( associazione formata )
* E' stata creata un'istanza path di tipo **Path** ( creazione istanza )
* E' stato associato order con path ( associazione formata )
* E' stato inizializzato l'attributo path.addressDestination con la geometria del path ( modifica attributo )

# CO3: insertProducts

**Operazione** productAnalysis(product:List)

**Riferimenti** caso d'uso: Richiedi Trasporto

**Precondizioni** è stato creato un nuovo ordine e verificato l'indirizzo di destinazione.

**Postcondizioni** 

* E' stata istanziata la classe carr di tipo **Carrier**  ( creazione istanza )
* E' stata istanziata la classe prod di tipo **Product**  ( creazione istanza )
* E' stato associato prod con carr ( associazione formata )
* E' stato associato carr con order ( associazione formata )
* E' stato modificato l'attributo carr.orderId ( modifica attributo )
* E' stata istanziata la classe price di tipo **Price** ( creazione di istanza )
* E' stata associata price con order ( associazione formata )


# CO4: orderSummary

**Operazione** orderSummary()

**Riferimenti** caso d'uso: Richiedi Trasporto

**Precondizioni** è stato creato un nuovo ordine, verificato l'indirizzo di destinazione e confermata lista dei prodotti.

**Postcondizioni** 
*Le post-condizioni per questa operazione vengono rimandate alla prossima iterazione.