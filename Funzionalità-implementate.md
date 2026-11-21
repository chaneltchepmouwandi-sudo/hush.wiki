# Funzionalità implementate

## Interfaccia

- Schermata del titolo, menu principale (nuova partita, carica partita se esiste un salvataggio, guida, esci) e schermata di guida.
- Vista grafica della stanza: la protagonista si muove con frecce o WASD; raggiungendo un bordo con un'uscita passa alla stanza successiva. Un segno verde indica un passaggio libero, uno rosso un passaggio chiuso. NPC e oggetti presenti sono disegnati nella stanza.
- Pulsanti di azione (parla, raccogli, apri, usa, leggi), pannello di stato (statistiche, fiducia, inventario) e log degli eventi.

## Mondo di gioco

- Un livello di tre stanze (corridoio, sala comune, ufficio dell'infermiera), definito in JSON, con un passaggio chiuso a chiave.
- Gioco a turni: ogni azione fa passare un turno, mentre muoversi all'interno di una stanza no.

## Personaggi e interazioni

- Tre NPC: Elio (nessuna richiesta, mostra la sua descrizione), Nadia (parla solo se le si porta un oggetto) e l'infermiera Calla (si apre solo se la protagonista ha abbastanza carisma).
- Le richieste degli NPC hanno una condizione e delle ricompense (consegna di un oggetto, fiducia, conoscenza), si completano una sola volta e hanno battute definite nel JSON.
- Fiducia per ogni NPC e "conoscenze" sbloccate parlando con gli NPC o leggendo documenti.

## Oggetti

- Oggetti generici, chiavi (aprono i passaggi chiusi), documenti (si leggono e sbloccano conoscenze) e pillole.
- Due pillole: la pillola azzurra (carisma +2 per 6 turni) e la pillola grigia (confusione: percezione -2 e agilità -1 per 5 turni).

## Statistiche

- Quattro statistiche (carisma, forza, percezione, agilità), con valori iniziali in `player.json`.
- Gli effetti modificano le statistiche per un numero di turni e poi scadono da soli; il pannello di stato mostra il modificatore tra parentesi.

## Salvataggio

- Salvataggio esplicito (pulsante "Salva partita") su file JSON a slot singolo, con caricamento dal menu. Dettagli in [[Organizzazione dei dati e persistenza]].

## Predisposto ma non ancora attivo nel gioco

Queste parti esistono nel codice e sono testate, ma non sono ancora presenti nel gioco che si avvia, oppure mancano del tutto:

- **Guardie e cattura**: `Guard`, `PatrolBehavior` (pattuglia lungo un percorso di stanze), `DetectionRule` e `CapturePolicy` sono implementate, collegate al `GameController` e testate. Il livello attuale però non contiene guardie: `Main` passa una lista vuota. Aggiungerle richiede di costruirle e passarle al controller; un loader da JSON, sul modello degli altri, sarebbe il passo naturale.
- **Rilevamento con raggio visivo**: oggi una guardia vede la protagonista se è nella stessa stanza (`SameRoomDetectionRule`). Una regola basata sulla distanza richiede coordinate nel modello, che oggi esistono solo nella vista come dettaglio grafico.
- **Fine della partita**: non c'è ancora una condizione di vittoria (l'uscita dall'ospedale).
- **Confusione sui comandi**: la pillola grigia riduce solo le statistiche; l'inversione o la sostituzione dei comandi di movimento è un'estensione prevista in `Confusion`.
- **Diario**: le conoscenze sbloccate non sono ancora visibili nell'interfaccia.

## Test

I test JUnit coprono la logica di dominio, le azioni, le regole, il controller, i loader dei contenuti e la persistenza. Le classi di `ui.swing` non hanno test automatici: contengono solo disegno e collegamento ai pulsanti, mentre la logica è nel controller, già testato; la loro verifica è giocando.