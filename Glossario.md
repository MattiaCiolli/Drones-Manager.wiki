# Glossario

## Ideazione 

**Maître:** è colui che interagisce con il sistema per verificare la disponibilità dei droni per il trasporto della merce all'indirizzo specificato. Non necessariamente coincide con la persona a cui arriverà la merce. Ad esempio il cliente che utilizza l'applicazione smartphone coincide con la persona a cui arriverà la merce. In altri casi, ad esempio quello della pizzeria, colui che interagisce con il software ( un addetto all'interno della pizzeria ) non è la persona a cui consegnare la merce.

**Stallo:** Un risorsa entra nello stato di "stallo" nel momento in cui il sistema sta verificando se è possibile prendere in carico la lavorazione dell'ordine. 

**Drone:** un velivolo caratterizzato dall'assenza del pilota umano a bordo. Il suo volo è controllato dal computer a bordo del velivolo, sotto il controllo remoto di un navigatore o pilota, sul terreno o in un altro veicolo.

## Iterazione 1

**inviaSpecificheOrdine:** contratto delle operazioni in cui per specifiche ordine si intende la lista della merce e l'indirizzo di destinazione che l'impresa invia al sistema.

**validità:** è un attributo di Destinazione. E' una stringa che contiene il risultato della verifica della destinazione. Potrebbe essere ad esempio "OK" oppure "Troppo Distante" ecc ecc.

**tipoTrasporto:** è un attributo della classe DescrizioneProdotto che determina la configurazione necessaria del drone per trasportare la merce a cui si riferisce.

**tipo-quantitaMezzo** è un attributo della classe Ordine che specifica quanti droni (mezzi di trasporto) di ogni tipo servono.

**tempoStimato** è un attributo della classe Ordine che esprime ( in minuti ) il tempo totale necessario per evadere l'ordine, ovvero il tempo per arrivare al magazzino, il tempo per arrivare a destinazione e infine il tempo di rientro.  

**Scheduler** è colui che verifica la disponibilità delle risorse ( Piloti, Droni e Addetti ) e li sincronizza tra di loro.

**Planner** modelizza "l'agenda" di ciascuna risorsa specificando se in una determinato slot temporale questa è libera, occupata o in stallo.

**listaStep** rappresenta la sincronizzazione tra i droni, gli addetti e i piloti relativi all'ordine.

**ContatoreDroni** la classe incaricata di valutare il numero dei droni, il tipo e il prezzo relativi alla lista merce dell'ordine.

**Centralinista** la classe che rappresenta gli addetti dell'impresa che prendono gli ordini dai clienti e richiedono i servizi all'impresa che impiegano droni.

