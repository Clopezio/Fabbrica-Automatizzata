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

TODOLIST EFFETTIVA

## 1. Umut  🇹🇷🖕🏿
### Architettura generale
- [ ] Analizzare tutti i requisiti del progetto.
- [ ] Definire la struttura generale del programma.
- [ ] Definire la comunicazione tra produttori e consumatori.
- [ ] Definire la struttura dati `Product`.
- [ ] Definire la struttura dati del buffer condiviso.
- [ ] Stabilire le interfacce delle funzioni utilizzate dagli altri membri.
- [ ] Definire le variabili globali condivise.
- [ ] Definire le regole di accesso alle risorse condivise.

### Buffer condiviso
- [ ] Creare la struttura dati del buffer.
- [ ] Definire la capacità massima del buffer.
- [ ] Implementare il buffer tramite array o buffer circolare.
- [ ] Implementare l'indice di inserimento.
- [ ] Implementare l'indice di prelievo.
- [ ] Implementare un contatore degli elementi presenti.
- [ ] Gestire il riutilizzo delle posizioni del buffer.
- [ ] Impedire inserimenti quando il buffer è pieno.
- [ ] Impedire prelievi quando il buffer è vuoto.

### Mutex
- [ ] Dichiarare il mutex.
- [ ] Inizializzare il mutex.
- [ ] Proteggere le operazioni di inserimento.
- [ ] Proteggere le operazioni di prelievo.
- [ ] Proteggere le variabili condivise del buffer.
- [ ] Evitare accessi concorrenti non protetti.
- [ ] Assicurarsi che il mutex venga sempre rilasciato.
- [ ] Verificare l'assenza di race condition.

### Semafori
- [ ] Dichiarare il semaforo `empty`.
- [ ] Inizializzare `empty` con la capacità massima del buffer.
- [ ] Dichiarare il semaforo `full`.
- [ ] Inizializzare `full` a zero.
- [ ] Utilizzare `empty` per gestire gli spazi disponibili.
- [ ] Utilizzare `full` per gestire i prodotti disponibili.
- [ ] Coordinare correttamente mutex e semafori.
- [ ] Evitare situazioni di deadlock.
- [ ] Verificare che i valori dei semafori siano sempre coerenti.

### Terminazione e integrazione
- [ ] Definire una strategia di terminazione dei thread.
- [ ] Gestire la comunicazione della fine della produzione.
- [ ] Evitare che i consumatori rimangano bloccati su un buffer vuoto.
- [ ] Gestire correttamente la conclusione dei produttori.
- [ ] Coordinare la terminazione dei consumatori.
- [ ] Effettuare il `join` di tutti i thread.
- [ ] Distruggere mutex e semafori dopo la terminazione dei thread.
- [ ] Integrare i moduli sviluppati dagli altri membri.
- [ ] Eseguire test di sincronizzazione.
- [ ] Verificare l'assenza di deadlock e race condition.

## 2. Hu    🇨🇳🤬

### Progettazione
- [ ] Analizzare il funzionamento del buffer.
- [ ] Concordare con Umut le interfacce per l'inserimento dei prodotti.
- [ ] Definire il comportamento dei macchinari.
- [ ] Stabilire il numero di prodotti da generare.
- [ ] Definire gli identificativi dei prodotti.
- [ ] Definire eventuali tempi di produzione.

### Implementazione dei thread
- [ ] Creare la funzione dei produttori.
- [ ] Implementare almeno 2 thread produttori.
- [ ] Assegnare un ID a ciascun produttore.
- [ ] Implementare la generazione dei prodotti.
- [ ] Assegnare un ID univoco a ogni prodotto.
- [ ] Simulare il tempo di produzione.
- [ ] Gestire la produzione concorrente.
- [ ] Evitare conflitti tra produttori.

### Inserimento nel buffer
- [ ] Utilizzare la funzione condivisa per inserire i prodotti.
- [ ] Attendere quando il buffer è pieno.
- [ ] Utilizzare correttamente il semaforo `empty` tramite il modulo buffer.
- [ ] Inserire il prodotto nella posizione corretta.
- [ ] Proteggere l'inserimento tramite mutex.
- [ ] Aggiornare il numero di prodotti presenti.
- [ ] Segnalare la presenza di un nuovo prodotto.
- [ ] Evitare di sovrascrivere prodotti esistenti.

### Gestione della produzione
- [ ] Definire un limite massimo di prodotti da generare.
- [ ] Implementare la condizione di arresto.
- [ ] Gestire la conclusione del ciclo di produzione.
- [ ] Comunicare la terminazione del thread.
- [ ] Evitare nuove produzioni dopo la richiesta di arresto.

### Output e test
- [ ] Visualizzare quando un macchinario inizia a produrre.
- [ ] Visualizzare l'ID del produttore.
- [ ] Visualizzare l'ID del prodotto generato.
- [ ] Visualizzare quando un prodotto viene inserito nel buffer.
- [ ] Visualizzare quando il produttore deve attendere.
- [ ] Testare più produttori contemporaneamente.

## 3. Klodian   🇽🇰🔥

### Progettazione
- [ ] Analizzare il funzionamento del buffer.
- [ ] Concordare con Umut le interfacce per il prelievo dei prodotti.
- [ ] Definire il comportamento degli addetti al confezionamento.
- [ ] Stabilire il numero di prodotti da elaborare.
- [ ] Definire eventuali tempi di confezionamento.
- [ ] Stabilire le informazioni da visualizzare.

### Implementazione dei thread
- [ ] Creare la funzione dei consumatori.
- [ ] Implementare almeno 2 thread consumatori.
- [ ] Assegnare un ID a ciascun consumatore.
- [ ] Implementare il ciclo di prelievo.
- [ ] Simulare il tempo di confezionamento.
- [ ] Gestire il lavoro concorrente.
- [ ] Evitare che due consumatori elaborino lo stesso prodotto.

### Prelievo dal buffer
- [ ] Utilizzare la funzione condivisa per prelevare i prodotti.
- [ ] Attendere quando il buffer è vuoto.
- [ ] Utilizzare correttamente il semaforo `full` tramite il modulo buffer.
- [ ] Prelevare il prodotto dalla posizione corretta.
- [ ] Proteggere il prelievo tramite mutex.
- [ ] Aggiornare il numero di prodotti presenti.
- [ ] Segnalare la disponibilità di uno spazio libero.
- [ ] Evitare prelievi duplicati.

### Confezionamento
- [ ] Simulare il processo di confezionamento.
- [ ] Visualizzare l'ID del prodotto prelevato.
- [ ] Visualizzare l'ID del consumatore.
- [ ] Simulare eventuali tempi di lavorazione.
- [ ] Aggiornare il numero totale di prodotti confezionati.
- [ ] Gestire la terminazione del consumatore.
- [ ] Verificare che tutti i prodotti validi vengano elaborati.

### Output e test
- [ ] Visualizzare quando un consumatore inizia a lavorare.
- [ ] Visualizzare quando viene prelevato un prodotto.
- [ ] Visualizzare quando inizia il confezionamento.
- [ ] Visualizzare quando termina il confezionamento.
- [ ] Visualizzare quando il consumatore deve attendere.
- [ ] Testare più consumatori contemporaneamente.

## 4. Alessio   🇮🇹🦧

### Progettazione
- [ ] Analizzare la struttura dati `Product`.
- [ ] Concordare con Hu come identificare i prodotti difettosi.
- [ ] Definire il sistema di simulazione dei difetti.
- [ ] Stabilire una probabilità di produzione di prodotti difettosi.
- [ ] Definire le condizioni per identificare un prodotto valido.
- [ ] Definire le condizioni per identificare un prodotto difettoso.

### Implementazione
- [ ] Creare la funzione `quality_check()`.
- [ ] Implementare il controllo qualità dei prodotti.
- [ ] Generare casualmente prodotti difettosi.
- [ ] Assegnare uno stato di validità a ogni prodotto.
- [ ] Distinguere prodotti validi e difettosi.
- [ ] Implementare lo scarto dei prodotti difettosi.
- [ ] Impedire che i prodotti scartati vengano confezionati.
- [ ] Aggiornare il contatore dei prodotti scartati.
- [ ] Aggiornare il contatore dei prodotti validi.

### Output e statistiche
- [ ] Visualizzare quando inizia il controllo qualità.
- [ ] Visualizzare l'ID del prodotto controllato.
- [ ] Visualizzare se il prodotto è valido.
- [ ] Visualizzare quando un prodotto viene scartato.
- [ ] Visualizzare il motivo dello scarto, se previsto.
- [ ] Contare il numero totale di prodotti controllati.
- [ ] Contare il numero totale di prodotti difettosi.
- [ ] Contare il numero totale di prodotti validi.
- [ ] Verificare che i contatori siano aggiornati correttamente.

### Test
- [ ] Testare prodotti tutti validi.
- [ ] Testare prodotti tutti difettosi.
- [ ] Testare una produzione con prodotti misti.
- [ ] Verificare che nessun prodotto difettoso venga confezionato.
- [ ] Verificare che il sistema non perda prodotti validi.

## 5. Jason 🇳🇬🥷🏿

### Output del programma
- [ ] Definire un formato uniforme per i messaggi.
- [ ] Visualizzare l'inizio della produzione.
- [ ] Visualizzare l'ID del produttore.
- [ ] Visualizzare l'ID del prodotto generato.
- [ ] Visualizzare l'inserimento del prodotto nel buffer.
- [ ] Visualizzare il numero di prodotti presenti nel buffer.
- [ ] Visualizzare quando il buffer è pieno.
- [ ] Visualizzare quando un produttore è in attesa.
- [ ] Visualizzare il prelievo di un prodotto.
- [ ] Visualizzare l'ID del consumatore.
- [ ] Visualizzare l'inizio del confezionamento.
- [ ] Visualizzare la fine del confezionamento.
- [ ] Visualizzare quando il buffer è vuoto.
- [ ] Visualizzare quando un consumatore è in attesa.
- [ ] Visualizzare il risultato del controllo qualità.
- [ ] Visualizzare quando un prodotto viene scartato.

### Statistiche finali
- [ ] Creare una funzione per stampare il riepilogo finale.
- [ ] Visualizzare il numero totale di prodotti generati.
- [ ] Visualizzare il numero totale di prodotti inseriti nel buffer.
- [ ] Visualizzare il numero totale di prodotti consumati.
- [ ] Visualizzare il numero totale di prodotti confezionati.
- [ ] Visualizzare il numero totale di prodotti scartati.
- [ ] Visualizzare il numero di prodotti ancora presenti nel buffer.
- [ ] Verificare la coerenza dei risultati.
- [ ] Assicurarsi che le statistiche siano aggiornate correttamente.

### Test
- [ ] Eseguire il programma con almeno 2 produttori.
- [ ] Eseguire il programma con almeno 2 consumatori.
- [ ] Testare il buffer pieno.
- [ ] Testare il buffer vuoto.
- [ ] Testare una produzione più veloce del consumo.
- [ ] Testare un consumo più veloce della produzione.
- [ ] Testare la presenza di prodotti difettosi.
- [ ] Verificare la corretta terminazione del programma.

### Documentazione
- [ ] Scrivere una descrizione generale del progetto.
- [ ] Spiegare il funzionamento dei thread produttori.
- [ ] Spiegare il funzionamento dei thread consumatori.
- [ ] Spiegare il funzionamento del buffer condiviso.
- [ ] Spiegare il funzionamento del mutex.
- [ ] Spiegare il funzionamento dei due semafori.
- [ ] Descrivere il sistema di controllo qualità.
- [ ] Descrivere la strategia di terminazione.
- [ ] Inserire esempi di output del programma.
- [ ] Preparare una breve spiegazione per la presentazione.

## 6. Stato di avanzamento

- [ ] Umut 
- [ ] Hu 
- [ ] Klodian
- [ ] Alessio
- [ ] Jason 
- [ ] Progetto pronto per la consegna.
