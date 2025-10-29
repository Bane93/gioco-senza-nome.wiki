Di seguito una proposta per un sistema di combattimento che permetta di superare il limite di 3 unità attaccanti e al contempo mantenga la partita sufficientemente veloce.

### Considerazioni e obiettivi
* Non voglio che passi troppo tempo nell'eseguire gli attacchi 
* Voglio che ci sia un vantaggio ad attaccare con più unità da tiro lo stesso obiettivo
* Voglio evitare l'abuso di attaccare con una unità alla volta per massimizzare il numero di lanci difensivi 
* Deve essere possibile lanciare un numero ragionevole di dadi in contemporanea per velocizzare le cose

## Movimenti
Tutte le unità possono muoversi nella fase di movimento a patto che rispettino il loro raggio massimo di movimento. 

## Combattimenti
* Ogni unità può effettuare un attacco da tiro o un combattimento da mischia, non entrambi

### Tiro
* Tutte le unità da tiro possono tirare nel turno 
* Se una unità è adiacente ad un nemico DEVE combattere in mischia, non può tirare.
* Per poter tirare ad un'unità nemica deve esserci una linea di vista non ostruita.
* Per ogni unità bersaglio l'attaccante dichiara immediatamente tutte le unità tiratrici.
* Le unità tiratrici vengono divise in gruppi da 3 quanto più possibili omogeinei in termini di dadi e per ogni gruppo si tirano gli attacchi e la difesa.

### Mischia
* Quando una unità si trova in una casella adiacente a quella di un'unità nemica DEVONO combattere in mischia.
* Quando sono presenti più possibilità di distribuire gli attacchi l'attaccante decide come avvengono i singoli combattimenti. La dichiarazione deve avvenire prima di iniziare a lanciare i dadi.
* Ogni unità DEVE combattere almeno con un'altra, non è possibile assegnare 3 attacchi ad una e 0 ad un'altra.  

## Esempi
Negli esempi seguenti ci saranno due giocatori, Rosso e Blu. Per semplicità tutte le unità hanno le seguenti caratteristiche:
| Dado Mischia     | Dado Tiro | Dado difesa | Difesa | HP |
| ---------------- | --------  | ----------- | ------ | -- |
| 1D6              | 1D4       | 1D6         | 1      | 1  |


### Tiro 
<img width="572" height="572" alt="Firing Grid" src="https://github.com/user-attachments/assets/56b2152a-022a-4847-9bbe-3c011cb187d1" />

**Scenario 1: Tutti contro `A`**

1. Rosso dichiara di attaccare con tutte le sue unità (`1`,`2`,`3`,`4`,`5`,`6`) l'unità `A`. Per farlo:
1. Rosso lancia 3D4 e Blu 1D6. Si risolvono i danni.
1. Se `A` è ancora viva Rosso lancia 3D4 e Blu 1D6. Si risolvono i danni.

**Scenario 2: A deve morire, ma anche B...**

1. Rosso dichiara di attaccare con `1` e `2` `A`
1. Rosso lancia 2D4 e Blu 1D6. Si risolvono i danni.
1. A questo punto anche se `A` è ancora viva non può più esser presa di mira quindi Rosso dichiara di tirare a `B` con le restanti unità
1. Rosso lancia 3D4 e Blu 1D6. Si risolvono i danni.
1. Se `B` è ancora viva Rosso lancia 1D4 e Blu 1D6. Si risolvono i danni.

### Mischia
<img width="572" height="572" alt="Melee Grid" src="https://github.com/user-attachments/assets/cd19c514-3cdb-4fa7-b338-52de721fdd5f" />

**Scenario 1: "Tutti" contro `A`**

In questo scenario Rosso vuole dare la priorità ad eliminare `A`. Per farlo:
1. Rosso dichiara che `1`,`2` e `3` andranno a combattere contro `A`.
1. Poiché non sono a contatto con `A`, `4` e `5` non possono combatterci, per questa ragione Rosso dichiara che `4` combatterà con `B` e `5` con `C`. 
1. Per la mischia con A Rosso lancia 3D6 e Blu 1D6
1. Per la mischia con B Rosso lancia 1D6 e Blu 1D6
1. Per la mischia con C Rosso lancia 1D6 e Blu 1D6

> [!IMPORTANT]
> Rosso non avrebbe potuto dichiarare un attacco di `4` e `5` verso `B` o `C` in quanto ogni unità in mischia deve combattere almeno un nemico.

**Scenario 2: `B` è tranquillo**

In questo scenario Rosso non ha necessità di utilizzare molte risorse per eliminare `B`. Pertanto: 
1. Rosso dichiara che `1` e `2`andranno a combattere contro `A`. 
1. Rosso dichiara che `3` andrà a combattere contro `B`. 
1. Rosso dichiara che `4` e `5`andranno a combattere contro `C`. 
1. Per la mischia con A Rosso lancia 2D6 e Blu 1D6
1. Per la mischia con B Rosso lancia 1D6 e Blu 1D6
1. Per la mischia con C Rosso lancia 2D6 e Blu 1D6
