# CO1: nuovoOrdine

**Operazione** nuovoOrdine()

**Riferimenti** caso d'uso: Richiedi Trasporto Merci

**Precondizioni** nessuna

**Postcondizioni** 
* E' stato creata un'istanza ordine di tipo **Ordine** ( creazione istanza )
* E' stato associato ordine con impresa di tipo **Impresa** ( associazione formata )

# CO2: inserisciDestinazione

**Operazione** inserisciDestinazione(indirizzo:Indirizzo)

**Riferimenti** caso d'uso: Richiedi Trasporto Merci

**Precondizioni** è in corso la verifica delle specifiche dell'ordine.

**Postcondizioni** 
* E' stata creata un'istanza destinazione di tipo **Destinazione** ( creazione istanza )
* E' stato associato destinazione con normative di tipo **Normative** ( associazione formata )
* E' stato associato ordine con destinazione ( associazione formata )
* E' stato inizializzato l'attributo destinazione.indirizzo con l'indirizzo di destinazione ( modifica attributo )

# CO3: selezionaProdotto

**Operazione** selezionaProdotto(idProdotto:IdProdotto, quantità:integer)

**Riferimenti** caso d'uso: Richiedi Trasporto Merci

**Precondizioni** è in corso la verifica delle specifiche dell'ordine.

**Postcondizioni** 
* E' stata associata la classe a di tipo **AddettoDrone** con la classe la di tipo **ListaAddetti** ( associazione formata )
* E' stata associata la classe p di tipo **Pilota** con la classe lp di tipo **ListaPiloti** ( associazione formata )
* E' stata associata la classe d di tipo **Drone** con la classe ld di tipo **ListaDroni** ( associazione formata )
* Sono state associate le classi la, lp, ld con la classe s di tipo Scheduler ( associazione formata )
* E' stato modificato l'attributo o.tempoStimato ( modifica attriuto )
# CO4: confermaMerce

**Operazione** confermaMerce()

**Riferimenti** caso d'uso: Richiedi Trasporto Merci


# CO5: confermaOrdine

**Operazione** confermaOrdine()

**Riferimenti** caso d'uso: Richiedi Trasporto Merci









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
* E' stato associato i di tipo **Impresa** con o di tipo **Ordine**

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
* E' stata associata la classe cp di tipo **CatalogoProdotti** con la classe dp di tipo **DescrittoreProdotto**( associazione formata )
* E' stata associata la classe m di tipo **Merce** con la classe dp ( associazione formata )
* E' stata associata la classe m con la classe lm ( associazione formata )
* E' stata modificato l'attributo pesoTotale e volumeTotale in lm.pesoTotale e lm.volumeTotale ( modifica attributo )
* E' stata modificato l'attributo o.tipo-quantitaMezzo ( modifica attributo )


# CO4: **verificaDisponibilitaRisorse**

**Operazione** verificaDisponibilitaRisorse()

**Riferimenti** caso d'uso: Richiedi Trasporto Merci

**Precondizioni** è in corso la verifica delle specifiche dell'ordine.

**Postcondizioni** 
* E' stata associata la classe a di tipo **AddettoDrone** con la classe la di tipo **ListaAddetti** ( associazione formata )
* E' stata associata la classe p di tipo **Pilota** con la classe lp di tipo **ListaPiloti** ( associazione formata )
* E' stata associata la classe d di tipo **Drone** con la classe ld di tipo **ListaDroni** ( associazione formata )
* Sono state associate le classi la, lp, ld con la classe s di tipo Scheduler ( associazione formata )
* E' stato modificato l'attributo o.tempoStimato ( modifica attributo )
* E' stato modificato l'attributo slot.stallo di listaSlot di PlannerAddetto, PlannerDrone, PlannerPilota ( modifica attributo )
* E' stato modificato l'attributo o.listaStep ( modifica attributo )

# CO5: ****

**Operazione**

**Riferimenti** caso d'uso: Richiedi Trasporto Merci

**Precondizioni** è in corso la verifica delle specifiche dell'ordine.

**Postcondizioni** 
* E' stata associata la classe a di tipo **AddettoDrone** con la classe la di tipo **ListaAddetti** ( associazione formata )
* E' stata associata la classe p di tipo **Pilota** con la classe lp di tipo **ListaPiloti** ( associazione formata )
* E' stata associata la classe d di tipo **Drone** con la classe ld di tipo **ListaDroni** ( associazione formata )
* Sono state associate le classi la, lp, ld con la classe s di tipo Scheduler ( associazione formata )
* E' stato modificato l'attributo o.tempoStimato ( modifica attriuto )



