1. Nella agende dei piloti, droni e addetti al drone ci va un array con un oggetto di tipo **Slot**. All'interno avremo lo stato della risorsa e un riferimento al task. In questo modo il pilota ( e allo stesso modo l'addetto al drone e il drone ) sanno non solo che sono impegnati ma anche cosa devono fare. 

2. In futuro sarà necessaria una classe GestoreTask per gestire un buffer con all'interno i tasks e eventualmente cambiare lo stato nelle agende dei piloti, droni e addetti al drone.
