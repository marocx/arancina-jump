# Account: nome utente e password

## Come funziona

- In alto a destra ci sono i pulsanti **Accedi / Registrati**. Per giocare serve un account.
- **Nome utente**: 3–14 caratteri (lettere, numeri, `_`). È unico anche senza distinguere maiuscole e minuscole, non può contenere parolacce e non si può cambiare. È anche il nome che vedono gli altri giocatori.
- **Password**: 6–72 caratteri. Viene salvata solo come hash (scrypt), mai in chiaro.
- Dopo 10 accessi sbagliati con lo stesso nome utente dallo stesso indirizzo, quel nome viene bloccato per 15 minuti. Gli altri utenti non sono toccati e gli accessi riusciti non contano.
- Il tasto **Esci** chiude la sessione.

## Configurazione sul server

| Variabile | Cosa è |
|---|---|
| `DATA_DIR` | Cartella dove salvare account e progressi. Di default è `data/` dentro il progetto. Su hosting con disco temporaneo puntala a un disco persistente. |
| `SESSION_SECRET` | Facoltativa. Se manca, la chiave viene creata una volta e salvata in `DATA_DIR/session.key`, così le sessioni restano valide anche dopo un riavvio. |

Esempio: `DATA_DIR=/var/data/climb npm start`

## Dati

- Account e progressi: `data/accounts.json` (creato automaticamente).
- Gli account vengono scritti su disco subito dopo ogni registrazione, cambio password o sblocco oggetti.
- Su piattaforme con disco temporaneo (Heroku, Render free, ecc.) i dati si perdono a ogni riavvio o deploy: in quel caso serve un disco persistente e `DATA_DIR` che lo punta.
- Fai una copia di `DATA_DIR` per non perdere gli account.

## Profili

- Premi **E** vicino a un giocatore per vedere la sua mini scheda: nome, altezza migliore, pestate, checkpoint e oggetti equipaggiati.
- Il nome sopra il personaggio degli altri appare solo quando sei vicino.
