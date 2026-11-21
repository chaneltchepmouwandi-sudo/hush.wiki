# Hush

Gioco di ruolo in Java (Swing) realizzato per il corso di Metodologie di Programmazione, A.A. 2025/26.

## Trama

La protagonista è una bambina rinchiusa in un ospedale psichiatrico insieme al fratello. Una notte il fratello scompare senza spiegazioni: nessuno le risponde con chiarezza, e lei deve scoprire da sola cosa è successo, aiutando gli altri pazienti (tutti bambini) in cambio di indizi, usando chiavi e pillole e conquistando la fiducia del personale. Alcuni sanno cosa è successo e lo nascondono, altri sospettano qualcosa, altri non ne sanno nulla.

## Come eseguirlo

`./gradlew build` e `./gradlew run`. Le istruzioni complete sono nel README del repository.

## Indice della Wiki

- [[Funzionalità implementate]]
- [[Responsabilità delle classi]]
- [[Organizzazione dei dati e persistenza]]
- [[Meccanismi di estensione]]
- [[Uso di strumenti di AI]]

## Architettura in breve

Il progetto separa la logica di gioco dall'interfaccia e dalla persistenza:

| Package | Responsabilità |
|---|---|
| `core.model` | Il dominio: mondo (stanze, ostacoli), personaggi, oggetti, effetti, richieste degli NPC e stato della partita |
| `core.action` | Le azioni che il giocatore può compiere |
| `core.rule` | Regole sostituibili: rilevamento da parte delle guardie e conseguenze della cattura |
| `core.event` | Eventi emessi dal motore, per far reagire le viste senza accoppiarle alla logica |
| `controller` | Orchestra un turno di gioco |
| `content` | Caricamento dei contenuti statici (livello, NPC, oggetti, protagonista) da file JSON |
| `persistence` | Salvataggio e caricamento delle partite |
| `ui.swing` | Interfaccia grafica (Swing) |

Regola delle dipendenze: `core` non conosce nessun altro package; `controller` dipende solo da `core`; `content` e `persistence` dipendono solo da `core`; `ui.swing` dipende da `controller` e `core`. La classe `Main` assembla le parti. Per questo una futura interfaccia mobile o web richiederebbe solo un nuovo package accanto a `ui.swing`, senza modificare la logica di gioco.