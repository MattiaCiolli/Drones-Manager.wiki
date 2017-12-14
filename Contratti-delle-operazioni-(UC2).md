# CO1: getTimeDelivery

**Operazione** getTimeDelivery()

**Riferimenti** caso d'uso Sincronizza Risorse

**Precondizioni** 
* Il maitre ha richiesto il tempo stimato per la consegna dell'ordine

**Postcondizioni** 
* Viene creata un'associazione tra Pilota e Drone ( asssociazione formata )
* Viene creata un'associazione tra Addetto e Drone ( asssociazione formata )
* Viene modificato l'attributo DeliverTime dell'oggetto TransportOrder
* E' stato modificato l'attributo stato dello slot delle agende delle risorse Pilota, Drone e Addetto