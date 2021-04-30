# Brainstorming euristica

## Considerazioni generali

Ogni giocatore massimizza nella sua euristica, quindi va creata una sola euristica e cambiare il segno dei punti da dare/togliere in base al ruolo del giocatore (bianco/nero) passato come parametro. I ragionamenti seguenti verranno condotti per i bianchi.
Per tenere conto del fatto che non si deve tornare allo stesso stato forse bisognerebbe utilizzare grafi?

### Valori per euristica in positivo

Ordinati secondo quantitativo di punti da dare (più in alto, do più punti, più in basso, do meno punti)

1. Quanto il re è vicino ad un escape (in caselle)
2. Nemico nelle direzioni ortogonali attorno alla pedina (raggio 1), ma alleato/ostacolo nella direzione opposta di raggio 2 (possibile nemico mangiato **NB questo valore è sempre positivo, invariante rispetto al ruolo**)
3. Pedine mangiate


### Valori per euristica in negativo

Ordinati secondo quantitativo di punti da togliere (più in alto, tolgo più punti, più in basso, tolgo meno punti)

1. Re accerchiato (**considerare la vicinanza del re alla fortezza**)
2. Ostacolo nelle direzioni ortogonali attorno alla pedina ( raggio 1. **NB questo valore è sempre negativo, invariante rispetto al ruolo**)
3. Nemico nelle direzioni ortogonali attorno alla pedina (raggio 1) e altro nemico nella direzione opposta (raggio infinito. **NB questo valore è sempre negativo, invariante rispetto al ruolo**)
4. Neri vicino ad escape in direzione del re (da annullare in caso di re in fortezza, aumentare quanto più il re è vicino agli escape)
5. Pedine perse (**NB questo valore è sempre negativo, invariante rispetto al ruolo**)