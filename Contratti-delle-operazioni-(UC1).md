# CO1: nuovoOrdine

**Operazione** nuovoOrdine()

**Riferimenti** caso d'uso: Richiedi Trasporto Merci

**Precondizioni** nessuna

**Postcondizioni** 
* E' stato creata un'istanza ordine di tipo **Ordine** ( creazione istanza )
* E' stato associato ordine con centralinista di tipo **Centralinista** ( associazione formata )
* E' stata associata la classe descrizioneProdotto di tipo **DescrizioneProdotto** con la classe catalogoProdotti  di tipo **CatalogoProdotti** ( associazione formata )
* E' stata associata la classe catalogoProdotti con la classe impresa ( associazione formata )

# CO2: inserisciDestinazione

**Operazione** inserisciDestinazione(indirizzo:Indirizzo)

**Riferimenti** caso d'uso: Richiedi Trasporto Merci

**Precondizioni** è in corso la verifica delle specifiche dell'ordine.

**Postcondizioni** 
* E' stata creata un'istanza destinazione di tipo **Destinazione** ( creazione istanza )
* E' stato associato destinazione con normative di tipo **Normative** ( associazione formata )
* E' stato associato ordine con destinazione ( associazione formata )
* E' stato inizializzato l'attributo destinazione.indirizzo con l'indirizzo di destinazione ( modifica attributo )
* E' stata istanziata la classe listaMerce di tipo **ListaMerce**  ( creazione istanza )
* E' stato associato listaMerce con ordine ( associazione formata )

# CO3: selezionaProdotto

**Operazione** selezionaProdotto(idProdotto:IdProdotto, quantità:integer)

**Riferimenti** caso d'uso: Richiedi Trasporto Merci

**Precondizioni** è in corso la verifica delle specifiche dell'ordine.

**Postcondizioni** 

* E' stata istanzata la classe merce di tipo **Merce** ( creazione di istanza )
* E' stata associata la classe listaMerce con la classe merce ( associazione formata )
* E' stata associata la classe descrizioneProdotto con la classe merce ( associazione formata )
* E' stato inizializzato l'attributo merce.idProdotto ( modifica attributo )
* E' stato modificato l'attributo merce.quantità ( modifica attributo )
* E' stato modificato l'attributo ordine.numeroDroni ( modifica attributo )
* E' stato modificato l'attributo ordine.TipoDroni ( modifica attributo )
* E' stato modificato l'attributo ordine.prezzoTotale ( modifica attributo )

# CO4: confermaMerce

**Operazione** confermaMerce()

**Riferimenti** caso d'uso: Richiedi Trasporto Merci

**Postcondizioni** 

* E' stato modificato l'attributo ordine.stato ( modifica attributo )

# CO5: confermaOrdine

**Operazione** confermaOrdine()

**Riferimenti** caso d'uso: Richiedi Trasporto Merci

**Postcondizioni** 

* E' stato modificato l'attributo ordine.stato ( modifica attributo )