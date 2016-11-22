# CO1: nuovoOrdine

**Operazione** nuovoOrdine()

**Riferimenti** caso d'uso: Richiedi Trasporto

**Precondizioni** nessuna

**Postcondizioni** 
* E' stato creata un'istanza ord di tipo **Ordine** ( creazione istanza )
* ord è stata associata con maitre  ( associazione formata )
* ord è stata associata con Impresa ( associazione formata )

# CO2: inserisciItinerario

**Operazione** inserisciItinerario(indrizzoConsegna, indirizzoMagazzino)

**Riferimenti** caso d'uso: Richiedi Trasporto

**Precondizioni** è in corso la verifica delle specifiche dell'ordine.

**Postcondizioni** 
* E' stata creata un'istanza itiner di tipo **Itinerario** ( creazione istanza )
* E' stato associato itiner con normative di tipo **Normative** ( associazione formata )
* E' stato associato ordine con itiner ( associazione formata )
* E' stato inizializzato l'attributo itiner.indirizzoDestianzione con l'indirizzo di destinazione ( modifica attributo )
* E' stato inizializzato l'attributo itiner.indirizzoMagazzino con l'indirizzo del magazzino ( modifica attributo )
* E' stata istanziata la classe pacco di tipo **Pacco**  ( creazione istanza )
* E' stato associato pacco con ord ( associazione formata )

# CO3: selezionaPacchi

**Operazione** selezionaPacchi(pacchi:arrayList)

**Riferimenti** caso d'uso: Richiedi Trasporto

**Precondizioni** è in corso la verifica delle specifiche dell'ordine.

**Postcondizioni** 

* E' stato modificato l'attributo ord.listaPacchi ( modifica attributo )
* E' stata istanziata la classe preventivo di tipo **Preventivo** ( creazione di istanza )
* E' stata associata ord con preventivo ( associazione formata )
* E' stata istanziata la classe fasciaOraria di tipo **FasciaOraria** ( creazione di istanza )
* E' stata associata fasciaOraria con ord ( associazione formata )

# CO4: confermaOrdine

**Operazione** confermaOrdine()

**Riferimenti** caso d'uso: Richiedi Trasporto

**Postcondizioni** 

* E' stato modificato l'attributo ord.confermanto a true ( modifica di attributo )