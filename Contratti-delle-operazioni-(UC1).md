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
* E' stato associata la classe d con n di tipo Normative ( associazione formata )
* E' stato modificato l'attributo d.validità ( modifica attributo )

# CO3: analizzaListaMerce

Il sistema analizza ciascun elemento della lista merce ed individua il drone e la sua configurazione necessaria.

**Operazione** analizzaListaMerce()

**Riferimenti** caso d'uso: Richiedi Trasporto Merci

**Precondizioni** è in corso la verifica delle specifiche dell'ordine.

**Postcondizioni** 
* E' stata associata la classe cp di tipo CatalogoProdotti con la classe dp di tipo DescrittoreProdotto ( associazione formata )
* E' stata associata la classe m di tipo Merce con la classe dp ( associazione formata )
* E' stata associata la classe m con la classe lm
* E' stata modificato l'attributo pesoTotale e volumeTotale in lm.pesoTotale e lm.volumeTotale
* E' stata modificato l'attributo tipo-quantitaMezzo di o.tipo-quantitaMezzo


# CO4: 

**Operazione** analizzaListaMerce()

**Riferimenti** caso d'uso: Richiedi Trasporto Merci

**Precondizioni** è in corso la verifica delle specifiche dell'ordine.

**Postcondizioni** 
* E' stata associata la classe cp di tipo CatalogoProdotti con la classe dp di tipo DescrittoreProdotto ( associazione formata )
* E' stata associata la classe m di tipo Merce con la classe dp ( associazione formata )
* E' stata associata la classe m con la classe lm

