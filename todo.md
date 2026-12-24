Requisiti funzionali:

I macchinari che producono gli oggetti devono essere rappresentati da thread produttori.
Gli addetti al confezionamento devono essere rappresentati da thread consumatori.
I prodotti devono essere inseriti in un buffer condiviso.
Il buffer deve avere una capacità massima prestabilita.
I produttori devono attendere quando il buffer è pieno.
I consumatori devono attendere quando il buffer è vuoto.
Il programma deve visualizzare la produzione e il consumo degli oggetti.

Vincoli tecnici:
Utilizzare almeno 2 thread produttori.
Utilizzare almeno 2 thread consumatori.
Implementare un buffer condiviso.
Utilizzare un mutex per proteggere il buffer.
Utilizzare due semafori per gestire gli spazi liberi e gli elementi disponibili.
Gestire correttamente la terminazione dei thread.

Sfida aggiuntiva:
Prevedere un sistema di controllo qualità che possa scartare i prodotti difettosi.




--- TODOLIST EFFETTIVA ---


"*" = CONSIDERARE NUOVE SOTTOTASK DOPO QUESTA TAPPA DELLA CHECKLIST

## FRONTEND

- [ ] Creato progetto su figma
- [ ] Capire come fare un design integrabile al codice
- [ ] Fare il design di un sito (solo per desktop 1920x1080 va bene) *
- [ ] Concordarsi con il team backend per capire come struttureranno il sito, di conseguenza strutturare il frontend
- [ ] Fare una nuova repository dedicata al frontend con a capo il piu bravo del team frontend
- [ ] Cominciare a programmare la parte grafica del sito *
- [ ] Aura progetto finito

## BACKEND

- [ ] Fare un diagramma UML rudimentale *
- [ ] Strutturare il codice in modo tale da capire input e output come saranno *
- [ ] Concordarsi con il team frontend per capire come integrare tutto nel sito
- [ ] Fare una repository si github con a capo il piu' bravo del team backend
- [ ] Cominciare a definire tutte le variabili inizializzare i thread e gestire il buffer
- [ ] Strutturare un algoritmo di media complessita' per gestire il quality control
- [ ] Fare diversi bracket di commenti dove si spiega la logica applicata alle funzioni scritte
- [ ] Aiutare il team frontend se si finisce
- [ ] Aura progetto finito

