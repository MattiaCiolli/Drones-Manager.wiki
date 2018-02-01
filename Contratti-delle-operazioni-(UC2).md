# CO1: getTimeDelivery

**Operazione** getTimeDelivery()

**Riferimenti** caso d'uso Synchronize resources

**Precondizioni** 
* E' stato completato il processo di creazione dell'ordine
* Il maitre ha richiesto il tempo stimato per la consegna dell'ordine

**Postcondizioni** 
* Viene modificato l'attributo DeliverTime dell'oggetto TransportOrder
* E' stato modificato l'attributo stato dello slot delle agende delle risorse Pilota, Drone e Addetto

# CO2: confirmOrder

**Operazione** confirmOrder()

**Riferimenti** caso d'uso Synchronize resources

**Precondizioni** 
* Il maitre, dopo aver visualizzato il tempo stimato per la consegna, conferma l'ordine

**Postcondizioni** 
* E' stato modificato l'attributo stato dello slot delle agende delle risorse Pilota, Drone e Addetto da stallo in occupato
* E' stata notificata la modifica delle agende delle risorse