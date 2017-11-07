# CO1: nuovoOrdine

**Operazione** newOrder()

**Riferimenti** caso d'uso: Richiedi Trasporto

**Precondizioni** 
* Il maitre ha effettuato il login 

**Postcondizioni** 
* E' stato creata un'istanza ord di tipo **TransportOrder** ( creazione istanza )
* ord è stata associata con maitre  ( associazione formata )

# CO2: insertAddress

**Operazione** insertAddress(deliverAddress, enterpriseAddress, hangarAddress)

**Riferimenti** caso d'uso: Richiedi Trasporto

**Precondizioni** è stato creato un nuovo ordine.

**Postcondizioni** 
* E' stata creata un'istanza addr di tipo **Address** ( creazione istanza )
* E' stato associato addr con regulations di tipo **Regulations** ( associazione formata )
* E' stato associato order con addr ( associazione formata )
* E' stata creata un'istanza path di tipo **Path** ( creazione istanza )
* E' stato associato path con regulations di tipo **Regulations** ( associazione formata )
* E' stato associato order con path ( associazione formata )

# CO3: selezionaPacchi

**Operazione** productAnalysis(ProductService $productService, CarrierService $carrierService, OrderService $orderService, PriceService $priceService, Request $request)

**Riferimenti** caso d'uso: Richiedi Trasporto

**Precondizioni** è in corso la verifica delle specifiche dell'ordine.

**Postcondizioni** 

* E' stata istanziata la classe carr di tipo **Carrier**  ( creazione istanza )
* E' stata istanziata la classe pack di tipo **Package**  ( creazione istanza )
* E' stato associato pack con carr ( associazione formata )
* E' stato associato carr con order ( associazione formata )
* E' stato modificato l'attributo carr.orderId ( modifica attributo )
* E' stata istanziata la classe price di tipo **Price** ( creazione di istanza )
* E' stata associata price con order ( associazione formata )
* E' stata istanziata la classe fasciaOraria di tipo **FasciaOraria** ( creazione di istanza )
* E' stata associata fasciaOraria con ord ( associazione formata )

# CO4: confermaOrdine

**Operazione** confirmOrder()

**Riferimenti** caso d'uso: Richiedi Trasporto

**Postcondizioni** 

* E' stato modificato l'attributo ord.confirmed a true ( modifica di attributo )