# Caratteristiche delle unità
Ogni unità è definita dalle seguenti caratteristiche:
* **Punti Vita (❤️)**: numero di danni che l'unità può sopportare prima di essere uccisa. Quando si riducono a 0 l'unità è stata uccisa e viene rimossa dal gioco. 
* **Difesa (🛡️)**: dado da utilizzare per i tiri difensivi dell'unità
* **Movimento (👣)**: numero di caselle che l'unità può percorrere nella fase di movimento.

Ogni unità porta con se una o più armi che può usare nella fase di combattimento. Ogni arma ha le seguenti caratteristiche
* **Gittata (🏹)**: rappresenta il numero di caselle a cui l'arma può colpire. Alcune armi hanno una gittata minima, in questo caso l'arma non potrà essere usata contro nemici che si trovano più vicini della gittata minima.
* **Attacco (⚡)**: dado da utilizzare per i tiri di attacco con quest'arma. 

Infine le unità possono avere una o più abilità speciali (✨). La descrizione di ogni abilità contiene i dettagli sui suoi effetti. 

## Esempi
### Schütze (soldato) con fucile
<table>
   <thead><tr><th colspan="2">Unità</th><th colspan="2">Gewehr 1888</th></tr></thead>
   <tbody>
      <tr><td>❤️</td><td>1</td><td>🏹</td><td>6</td></tr>
      <tr><td>🛡️</td><td>D6</td><td>⚡</td><td>D6</td></tr>
      <tr><td>👣</td><td>3</td><td></td><td></td></tr>
   </tbody>
</table>

### Schütze (soldato) con mitraglietta
<table>
   <thead><tr><th colspan="2">Unità</th><th colspan="2">MP 40</th></tr></thead>
   <tbody>
      <tr><td>❤️</td><td>1</td><td>🏹</td><td>3</td></tr>
      <tr><td>🛡️</td><td>D6</td><td>⚡</td><td>D6</td></tr>
      <tr><td>👣</td><td>4</td><td></td><td></td></tr>
   </tbody>
</table>

### Maschinengewehr con MG42
<table>
   <thead><tr><th colspan="2">Unità</th><th colspan="2">MG-42</th><th colspan="2">Luger P08</th></tr></thead>
   <tbody>
      <tr><td>❤️</td><td>2</td><td>🏹</td><td>2-5</td><td>🏹</td><td>1</td></tr>
      <tr><td>🛡️</td><td>D6</td><td>⚡</td><td>D8</td><td>⚡</td><td>D4</td></tr>
      <tr><td>👣</td><td>2</td><td></td><td></td><td></td><td></td></tr>
   </tbody>
</table>

✨**Tempesta di fuoco (2)**: può effettuare 2 attacchi in un turno, ma deve dichiarare immediatamente la/le unità che intende attaccare (può attaccare 2 volte la stessa unità) 

✨**Stazionario (MG-42)**: l'mg-42 non può essere usata se l'unità si è mossa in questo turno.

### Walther Stennes (Eroe assaltatore)
<table>
   <thead><tr><th colspan="2">Unità</th><th colspan="2">Sturmgewehr 44</th></tr></thead>
   <tbody>
      <tr><td>❤️</td><td>3</td><td>🏹</td><td>3</td></tr>
      <tr><td>🛡️</td><td>D6</td><td>⚡</td><td>D8</td></tr>
      <tr><td>👣</td><td>4</td><td></td><td></td></tr>
   </tbody>
</table>

# Preparazione del gioco
All'inizio della partita si lancia una moneta per determinare quale sarà primo giocatore a piazzare le prime 3 unità nella sua area di schieramento. Successivamente ogni giocatore posizionerà 3 unità alla volta alternandosi fino a terminare le unità disponibili.

Terminato lo schieramento il giocatore che ha schierato per secondo inizia il proprio turno. 

# Gruppi di combattimento
Le unità controllate da un giocatore vengono raggruppate in "Gruppi di combattimento" (GDC). Ogni GDC è composto da un numero predeterminato di unità in modo da rendere il gioco quanto più possibile bilanciato. 

Ogni GDC è formato da:
* Un gruppo base: circa 10 unità di fanteria (o equivalenti) ed un singolo eroe. 
* Uno o più rinforzo: da 1 a 5 unità di vario tipo. (es. cavalleria, veicolo, gigante ecc.)

I giocatori devono schierare lo stesso numero di GDC e lo stesso numero di componenti che li formano. 

> [!WARNING]
> Come facciamo a bilanciare la cosa? Se ad esempio un rinforzo può essere un aereo da caccia quanta roba dobbiamo mettere di fanteria per bilanciarla? Forse un sistema a punti sarebbe più intuitivo (ogni gruppo ha un punteggio associato e i giocatori devono giocare a parità di punti

## Esempio
> Paolo (che gioca con la Wehrmacht) schiera:
> - Un gruppo base formato da 3 mitraglieri, 7 fucilieri e un ufficiale delle SS
> - Un rinforzo formato da 2 mitragliatrici MG45
>
> Marco (United States Army) schiera:
> - Un gruppo base formato da 3 mitraglieri, 7 fucilieri e un Sergeant
> - Un rinforzo formato da 2 checchini armati di M1903A1 con ottica


# Turno di gioco
Il turno di gioco si articola in due fasi

## Fase 1: Movimento
Per ogni GDC il giocatore di turno può muovere fino a 5 unità. Ogni unità può muoversi fino alla distanza massima definita nella sua scheda. 

> [!WARNING]
> Qui il numero di unità da muovere è un pò spinoso. Se schiero unità molto forti e poco numerose mi ritroverei ad avere un grosso vantaggio di mobilità rispetto a un esercito più numeroso. Legare il numero di unità muovibili ai GDC sicuramente può velocizzare la partita ma non risolve il problema. 
>
> Magari potremmo specificare il numero di unità come "parametro" dei GDC.

## Fase 2: Combattimenti
Ogni unità capace di farlo **può** effettuare un combattimento durante questa fase. Per effettuare un combattimento si deve:
1. Selezionare un bersaglio
2. Dichiarare immediatamente tutte le unità che intendono attaccare quel bersaglio. 
   * Se una unità può utilizzare più armi si dovrà anche specificare l'arma in uso.
   * Non sarà possibile dichiarare nuovi attaccanti per un bersaglio che è già stato selezionato in precedenza.
   * Per poter attaccare un bersaglio questo deve essere visibile all'attaccante. Un bersaglio è visibile se è possibile tracciare una linea di caselle fra l'attaccante e il difensore senza incontrare ostacoli o nemici.  
3. Determinato il numero di attaccanti per un bersaglio, se è superiore a 3, questi verranno divisi in gruppi da 3.
   * Tutti i gruppi dovranno avere 3 attaccanti tranne l'ultimo che potrà averne meno. 

A questo punto per ogni gruppo di attaccanti:
1. Si lanciano i dadi degli attaccanti applicando eventuali modificatori
2. Si lanciano i dadi del difensore e si prende il risulato più alto, applicando eventuali modificatori. 
3. Si confrontano i risultati, per ogni dado degli attaccanti con un risultato superiore al risultato del difensore viene conteggiata una ferita.
4. Per ogni ferita conteggiata il difensore perde un punto vita. 

## Altre regole relative al combattimento
* Se il difensore si trova a contatto con un'unità alleata otterrà un modificatore di `+1` al proprio tiro difensivo
* Se all'interno della linea di vista di un'unità sono presenti unità alleate la gittata dell'attacco viene ridotta di 1 per ogni alleato presente. 
* Quando un effetto causa danni contemporanei su più unità i modificatori verranno calcolati prima di lanciare i dadi e saranno gli stessi per tutti gli attacchi. 


# Carte Abilità
Prima di iniziare la partita i giocatori devono selezionare a caso le carte abilità che potranno utilizzare durante la partita. Le carte abilità possono essere utilizzate in qualsiasi momento a meno che la loro descrizione non specifici delle restrizioni. 

Da definire quante carte si prendono.

## Carte Eroe
### Sparo a bruciapelo
Quando viene utilizzata l'eroe può, invece che combattere normalmente, attacare una unità che si trova in una casella adiacente. A questo attacco non si applica alcun modificatore migliorativo del tiro difensivo. 

Utilizzabile una volta ogni 3 turni. 

### Blitzkrieg
Da utilizzare nel propio turno durante il combattimento. Quando viene utilizzata il giocatore può decidere di assegnare un modificatore di `+2` ad un tiro di attacco. 

Utilizzabile una volta per partita

## Carte Esercito
### Granata
Una unità di fanteria, invece che combattere normalmente, può lanciare una granata che colpisce tutte le unità presenti in un'area triangolare di 3 caselle posizionata dall'attaccante. Una delle caselle della granata deve trovarsi entro un distanza di 3 caselle dall'unità che usa l'abilità. 

Ogni unità colpita subisce un attacco con un dado D6. Utilizzabile una volta per partita

## Carte Generiche
### Reroll
Una volta per partita il giocatore può decidere di rilanciare un dado. Una volta rilanciato deve accettare il nuovo risultato, anche se peggiore. 

--------------------------------------------------------
# Distribuzione

* Squadra: +- 10 unità di fanteria ed un 1 Eroe
* Rinforzo: 1-5 unità di vario genere (es. cavalleria, veicolo, gigante ecc.)

1 squadra + 2 rinforzi = *Plotone*

esempi Squadra:
* Soldati tedesci base: 5 mitraglieri, 4 fucilieri, 1 mg ed EROE ufficiale tedesco.
* Soldati americani: 3 mitraglieri, 5 fucilieri, 1 cecchino ed EROE ufficiale americano

esempi Rinforzi:
* 3 truppe lanciafiamme
* 1 carro-armato
* 2 caccia (aerei)
* 1 artiglieria fissa ed 1 truppa bazooka

# Combattimento
il giocatore di turno,  nel seguente ordine:
* turno movimento
* turno attacco a distanza
* turno attacchi ravvicinati

-->

# Movimenti
il movimento dipende dalla dimensione dell'esercito:
* 1 pacchetto base : fino a 5 unità diverse possono muoversi nella fase di movimento.
* 1 Plotone: fino a 7 unità diverse possono muoversi nella fase di movimento.
* 2+ Plotoni: I giocatori alternano il turno di un plotone ogni turno, fino a 7 unità diverse di quel plotone e quando muore l'eroe di quel plotone il giocatore perde permanentemente quel turno.
-->


## Combattimento
* Durante il turno di attacco, il giocatore attaccante sceglie l'unità che intende attaccare e tutte le unità che la attaccheranno (ogni unità attaccante deve rispettare i requisiti di gittata).

Il giocatore lancerà i  Dadi di ogni unità attaccante fino ad un massimo di 3 dadi per singolo lancio; se il giocatore deve tirarne di più, li divide in gruppi di lanci.
Per ogni gruppo di lanci verrà considerato solo il risultato più alto.
l'unità iin difesa lancerà un solo dado di attacco, 
* Se l'unità in difesa ha almeno un unità alleata in una delle caselle adiacenti, il giocatore in difesa lancerà il proprio dado e il dado di una delle unità adiacenti a sua scelta.

l'attacco si risolve  entrambe tirano i loro dadi, l'unità che farà il risultato più basso subirà i danni pari alla differenza dei risultati.
* Contro un unità contro la quale è stato dichiarato un attacco ed è sopravvissuta, non può essere dichiarato un'altro attacco nella stessa sottofase (distanza o ravvicinato)

esempio


<img width="313" height="184" alt="Screenshot 2025-11-09 at 21-08-54 84507362-hexagon-grid-cells-vector-seamless-pattern jpg (immagine JPEG 1300 × 1300 pixel) - Riscalata (56%) - Copia" src="https://github.com/user-attachments/assets/3257ebda-4de5-4cf6-b404-4695f1a72d09" />

### Tiro 
* Il giocatore contro cui è stato sparato non può uccidere/ferire il proprio attaccante
* Per poter tirare ad un'unità nemica deve esserci una linea di vista non ostruita.
* Per ogni unità amica nella linea di tiro Gittata -1

### Attacco di opportunità
Se un unità a contatto con un'unità nemica cerca di di spostarsi verso un'altra casella genera un'Attacco di opportunità per l'unità nemica che occupa quella casella (negli attacchi di opportunità l'attaccante non può subire danni)




# Risultato ATTACCO
L'unità che ha tirato il dado più basso subisce danni pari alla differenza tra il valore del dado avversario - il valore del suo dado (sommando eventuali modificatori).

A questo risultato andrà sottratto il valore dell'Armatura dell'unità.

I danni in eccesso andranno a diminuire i Punti Vita della pedina; quando i pv raggiungono lo 0 la pedina muore e viene rimossa dal gioco

# carte

Si tirano i dadi per estrarre a sorte: 
* 1 carta tra le carte eroe (Ogni eroe ne ha 5).
* 2 carte tra le carte Squadra (ogni squadra ne ha 12) 
* 1 carta tra le carte rinforzi (Ogni rinforzo ne ha 3)
* 1 carta Fissa Reroll 

*Se si gioca con 2+ pacchetti base le carte vanno mischiate e si gioca con altre regole





 






