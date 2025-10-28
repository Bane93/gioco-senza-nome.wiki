# TURNI

Il turno di ogni giocatore si suddivide in 4 sotto-fasi:

* fase iniziale
* fase di movimento
* fase di attacco
* fase finale

## **fase iniziale** 
Il giocatore di turno pesca una carta dal mazzo e riduce di 1 gli eventuali contatori presenti sulle proprie carte.


## **Fase di movimento:** 
In questa fase il giocatore di turno può spostare fino ad un massimo di 5 delle sue unità; non è possibile spostare unità al di fuori di questa fase.

### caselle controllo
<img width="737" height="663" alt="Screenshotcascontr" src="https://github.com/user-attachments/assets/0c5d2107-9670-4961-834f-f7be1d78ba26" />
La casella occupata da un'unità non può essere utilizzata per compiere movimenti da altre unità, siano esse amiche o nemiche.
Le caselle circostanti prendono il nome di "caselle di controllo" (colorate in rosso).
Se un'unità si trova in una casella di controllo di un'unità nemica che effettua un attacco ravvicinato:
-ed effettua un movimento verso un'altra casella 
-tenta di effettuare un attacco a distanza
in entrambi i casi dà la possibilità di effettuare unìattacco di opportunità

###  attacco di opportunità
La pedina può effettuare un attacco Bonus che si svolge nella fase di movimento, si rimanda al paragrafo successivo per la spiegazione del combattimento.
L'unica differenza è che l'attaccante in questo caso non può subire danni.
N.b. una singola unità può effettuare un solo attacco di opportunità rivolto ad una sola unità per turno.

## **Fase di attacco** 
in questa fase il giocatore può dichiarare nell’ordine che preferisce:
* un attacco ravvicinato
* un attacco a distanza
* un’azione speciale

**attacco**
Il giocatore di turno decide la pedina avversaria che intende attaccare ed il tipo di attacco che intende effettuare (Ranged o Melee); possono partecipare all’attacco tutte le pedine che hanno il tipo di attacco dichiarato e che soddisfano i requisiti di gittata.
Per ogni pedina che partecipa all’attacco il giocatore prende il dado di attacco di quella pedina e lo inserisce nel "pool di lancio"; per ogni attacco possono essere presi i dadi da massimo tre pedine differenti.
Il risultato del dado più alto (o dei dadi più alti se una pedina lanciava 2+ Dadi) sommato con gli eventuali modificatori costituisce l'**attacco**.
**difesa**
Il giocatore in difesa lancia il dado rappresentato sulla carta e se ha, nelle proprie caselle di controllo un'unità alleata che effettua un attacco ravvicinato, ottiene un bonus di +1 alla difesa.
Il valore del dado di Difesa sommato con gli eventuali modificatori è il valore di **Difesa**.

### **risultato attacco**
Per vedere il risultato dell'attacco si dovranno controntare L'attacco e la difesa.
Se l'attacco e la difesa sono uguali, nessuna delle due unità subisce dei danni.
Se i due valori sono diversi, chi ha effettuato il valore più basso subisce Ferite pari alla differenza tra il valore più alto ed il più basso.
Alle ferite andrà sottratto il valore armatura dell'unità che le sta subendo e la differenza andrà a diminuire i punti vita dell'unità.
quando i punti vita raggiungono lo 0 la pedina muore e viene rimossa dal campo di battaglia.
Nel caso che sia il giocatore in difesa a vincere lo scontro sarà lui a scegliere, tra le unità che hanno partecipato all'attacco, quella che subirà i danni.
NOTA BENE:
Le unità ibride possono partecipare a entrambi i tipi di attacco, sia ravvicinato che a distanza.
Le unità ravvicinate che si difendono da un attacco a distanz, non possono arrecare danni se vincono lo scontro in difesa.

Per le azioni speciali valgono le stesse regole degli attacchi ravvicinati/a distanza a seconda del tipo di azione speciale che si intende compiere.
per maggiori dettagli leggere il retro della carta che spiegherà nel dettaglio gli effetti dell'azione speciale.


## fase finale
In questa fase il giocatore può giocare carte dalla propria mano, poi dichiara la fine del suo turno ed inizierà il turno del giocatore alla sua sinistra.

# Grimorio
Il grimorio è composto dalle carte Fazione e dalle carte Eroe che devono essere mischiate insieme.
Le carte che lo compongono sono riconoscibili grazie al loro Dorso *immagine del dorso*
le carte del grimorio possono essere:
* Istantanee
* Continue

### Magia Istantanea
Le carte magia sono quelle carte che, una volta risolto il loro effetto, finiscono nel cimitero del giocatore che ha giocato la carta.

### Magia Continua
Le carte Permanente sono quelle che, una volta giocate, rimangono sul campo di battaglia e continuano a dispiegare il proprio effetto finchè non vengono rimosse

## costo
le carte per poter essere lanciate possono avere dei costi:
* Moneta: All'inizio del turno il giocatore guadagna 1 Token moneta. Quando una carta indica un costo di monete il giocatore perde tanti token quanti sonop quelli indicati nelcosto.
* Mana: Ogni giocatore avrà un mana massimo che sarà composto da: 1 (il valore iniziale da qualunque giocatore) + eventuali modificatori (poteri eroe e carte grimorio). All'inizio di ogni turno il giocatore ripristinerà il mana uguale al proprio valore di mana massimo.
se ad esempio il mana massimo di un giocatore è 3 ed il turno precedente ha speso 2 mana, il mana tornerà a 3.
* Fede: La fede iniziale di ogni giocatore è 0, giocando alcune carte sarà possibile aumentare il valore di fede. Alcune carte richiedono un costo di fede per essere lanciato oppure, in base ai vari valori di fede dispiegano effetti differenti, la fede NON viene consumata dal costo delle carte.
* Anime: Ogni volta che un'unità muore viene generato 1 Token Anima. I giocatori possono usare questi token per il costo delle carte.
N.B. I token anima sono in comune tra i giocatori
