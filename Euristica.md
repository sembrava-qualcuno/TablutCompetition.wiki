# Brainstorming euristica

## Considerazioni generali

OSTACOLO (per una pedina che non è re): CAMPO, FORTEZZA.

**(Contare quante mosse è possibile fare per ogni mossa?)**

Ogni giocatore massimizza nella sua euristica, quindi va creata una sola euristica e cambiare il segno dei punti da dare/togliere in base al ruolo del giocatore (bianco/nero) passato come parametro. I ragionamenti seguenti verranno condotti per i bianchi.
Per tenere conto del fatto che non si deve tornare allo stesso stato forse bisognerebbe utilizzare grafi?

### Valori per euristica in positivo

(I valori **sottolineati** sono **sempre positivi** a prescindere dal ruolo)

| Importanza | Nome                  | Valore     | Descrizione                     |
|:----------:|:---------------------:|:----------:| ------------------------------- |
| 1          | **kingEscaped**       | 4000       | Re entra in escape              |
| 2          | **kingCouldEscape**   | 400        | Re in linea ad un escape libero |
| 3          | **<u>pawnsEaten</u>** | 10 + 20 \* | Pedine mangiate                 |

### Valori per euristica in negativo

(I valori **sottolineati** sono **sempre negativi** a prescindere dal ruolo)

| Importanza | Nome                       | Valore                                                                                                                                       | Descrizione                                                                                                                                                                     |
|:----------:|:--------------------------:|:--------------------------------------------------------------------------------------------------------------------------------------------:| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1          | **kingEaten**              | -4000                                                                                                                                        | Re mangiato                                                                                                                                                                     |
| 2          | **kingEatablePosition**    | -100                                                                                                                                         | Re in posizione mangiabile                                                                                                                                                      |
| 3          | **<u>eatablePosition</u>** | -20                                                                                                                                          | Nemico/ostacolo nelle direzioni ortogonali attorno alla pedina (raggio 1) e altro nemico nella direzione opposta (raggio infinito)                                              |
| 4          | **blackBlockingEscapes**   | -4 * numero di neri che bloccano<br/>-1 * numero di righe/colonne di lontananza da fortezza da parte del re e vicinanza agli escape bloccati | Neri vicino ad escape in direzione del re (da annullare in caso di re in fortezza, aumentare quanto più il re è vicino agli escape e quanti più neri stanno bloccando l'escape) |
| 5          | **<u>pawnsLost</u>**       | 20 + 30 \*                                                                                                                                   | Pedine perse                                                                                                                                                                    |
| 6          | **<u>nearObstacle</u>**    | -3                                                                                                                                           | Ostacolo nelle direzioni ortogonali attorno alla pedina (raggio 1)                                                                                                              |

### Valori per strategia dei neri

| Importanza | Nome                              | Valore     | Descrizione                     |
|:----------:|:---------------------------------:|:----------:| ------------------------------- |
|            | **blockKingCentralPositionValue** | 80         | Blocca il re se è in posizione centrale(colonna E o riga 5) e ha via libera per escape              |
|            | **surroundKingFortressValue**           | 100        | Se il re è nel castello tenta di accerchiarlo |
|            | **currentBlackBlockingEscapeValue**           | 80        | E' sempre bene per un nero bloccare un escape |
|            | **currentBlackNearKingValue**           | 80        | Se il re è fuori dal castello avvicinarsi al re |

### Valori per strategia dei bianchi

| Importanza | Nome                              | Valore     | Descrizione                     |
|:----------:|:---------------------------------:|:----------:| ------------------------------- |
|            | **defendKingValue** | 80         | Blocca la sottoporzione della mappa in cui il re si sta spostando verso gli escape |
|            | **kingInCentralPositionValue** | 80         | Le posizioni centrali sono favorevoli per il re: più possibilità di escape |


### Formule finali

blackBlockingKingHeuristic = nBlacks * blackBlockingValue + kingPosValue

kingHeuristicValue = kingEatablePositionValue + kingEatablePositionValue + blackBlockingKingHeuristic

areBlacksAlreadySurrounding = nBlacksSurroundingCastle >= 2 ? 2 : 1

blackStrategy = blockKingCentralPositionValue + surroundingKingFortressValue * areBlacksAlreadySurrounding + currentBlackNearKingValue

whiteStrategy = defendKingValue + kingInCentralPositionValue

fixedHeuristicsValue = eatablePositionValue + nearObstacleValue + kingHeuristicValue + [blackStrategy || whiteStrategy]

swappableHeuristicsValue = pawnsEatenValue + pawnsLostValue + kingCouldEscapeValue

heuristicValue = fixedHeuristicsValue +/- swappableHeuristicsValue