# CO1: inviaSpecificheOrdine

**Operazione** inviaSpecificheOrdine()

**Riferimenti** caso d'uso: Richiedi Trasporto Merci

**Precondizioni** nessuna

**Postcondizioni** 
* E' stato creato un'istanza lm di tipo **ListaMerce** ( creazione istanza )
* E' stato inizializzato l'attributo lm.listaId  ( modifica attributo )
* E' stato associato lm con o di tipo **Ordine** ( associazione formata )
* E' stato creato un'istanza d di tipo **Destinazione** ( creazione istanza) 
* E' stato inizializzato l'attributo d.indirizzo  ( modifica attributo )
* E' stato associato d con o ( associazione formata )
* E' stato inizializzato o.stato con "In Verifica"

# CO2: verificaDestinazione

**Operazione** verificaDestinazione()

**Riferimenti** caso d'uso: Richiedi Trasporto Merci

**Precondizioni** è in corso la verifica delle specifiche dell'ordine.

**Postcondizioni** 
* E' stato modificato l'attributo d.validità ( modifica attributo )
* 
* E' stato creato un'istanza lm di tipo **ListaMerce** ( creazione istanza )
* E' stato inizializzato l'attributo lm.listaId  ( modifica attributo )
* E' stato associato lm con o di tipo **Ordine** ( associazione formata )
* E' stato creato un'istanza d di tipo **Destinazione** ( creazione istanza) 
* E' stato inizializzato l'attributo d.indirizzo  ( modifica attributo )
* E' stato associato d con o ( associazione formata )
* E' stato inizializzato o.stato con "In Verifica"


