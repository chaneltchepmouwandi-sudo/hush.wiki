# Responsabilità delle classi

## core.model.character

- **Stat**: enum delle statistiche della protagonista (carisma, forza, percezione, agilità).
- **StatBlock**: valori base e modificatori temporanei di ogni statistica; calcola il valore effettivo.
- **Player**: identità e statistiche della protagonista.
- **Npc**: identità, descrizione e posizione (stanza) di un personaggio non giocante.
- **Behavior**: contratto per il movimento autonomo di una guardia.
- **Guard**: una guardia che pattuglia, delegando il movimento a un Behavior.
- **PatrolBehavior**: muove una guardia lungo un percorso fisso di stanze.

## core.model.effect

- **Effect**: contratto per un effetto temporaneo applicabile a uno StatBlock.
- **StatModifier**: aumenta o riduce una statistica per un numero di turni.
- **Confusion**: riduce una o più statistiche legate al disorientamento.

## core.model.item

- **Item**: contratto per un oggetto raccoglibile.
- **Pill**: trasporta un Effect; non lo applica da sola (lo fa UsePillAction tramite GameState, così l'effetto scade dopo i turni previsti).
- **Key**: sblocca un Obstacle con lo stesso codice.
- **Readable**: contratto per un contenuto leggibile che sblocca una conoscenza.
- **Document**: un documento raccoglibile e leggibile.
- **GenericItem**: oggetto senza comportamento proprio, usato come oggetto da consegnare (es. il peluche di Nadia).

## core.model.world

- **Room**: una stanza, con le sue uscite verso altre stanze.
- **Obstacle**: contratto per qualcosa che blocca un passaggio.
- **Door**: una porta apribile con un codice/chiave corrispondente.
- **Position**: la posizione corrente della protagonista.

## core.model.state

- **GameState**: stato dinamico della partita — protagonista, posizione, inventario, oggetti ancora presenti nelle stanze, conoscenze sbloccate, fiducia verso gli NPC, effetti attivi, richieste completate.

## core.model.interaction

- **Condition**: contratto per una condizione verificabile sullo stato di gioco.
- **HasItemCondition**: verifica il possesso di un oggetto.
- **Reward**: contratto per una ricompensa concessa al giocatore.
- **TakeItemReward / TrustReward / KnowledgeReward**: tolgono un oggetto, aumentano la fiducia, sbloccano una conoscenza.
- **Request**: un favore richiesto da un NPC, con le sue battute; senza stato proprio, chiede a GameState se è già stata completata.
- **StatCondition**: verifica che una statistica della protagonista abbia almeno un certo valore effettivo, modificatori temporanei compresi.
- **Dialogue**: le battute di un NPC per una sua Request (in attesa, soddisfatta, già completata), con valori di default.

## core.action

- **GameAction**: contratto per un'azione del giocatore.
- **MoveAction**: sposta il giocatore tra stanze.
- **ReadAction**: legge un Readable dall'inventario.
- **UsePillAction**: usa una pillola: passa l'effetto a GameState e la toglie dall'inventario.
- **TalkAction**: parla con un NPC; se ha una Request prova a soddisfarla e risponde con le battute della Request, altrimenti mostra la sua descrizione.
- **PickUpAction**: raccoglie un oggetto dalla stanza corrente, spostandolo nell'inventario.
- **TryUnlockAction**: prova ad aprire l'ostacolo in una direzione usando ogni chiave posseduta dal giocatore.

## core.rule

- **DetectionRule**: contratto per decidere se una guardia individua la protagonista.
- **SameRoomDetectionRule**: individua la protagonista se si trova nella stessa stanza della guardia.
- **CapturePolicy**: contratto per decidere cosa succede quando la protagonista viene scoperta.
- **ReturnToRoomCapturePolicy**: riporta la protagonista in una stanza designata, senza far perdere oggetti o conoscenze già ottenuti.

## core.event

- **EventType**: tipi di evento emessi dal motore di gioco: risultato di un'azione, cattura del giocatore e fine del turno (per aggiornare le viste dopo che effetti e guardie sono avanzati).
- **GameEvent**: un evento con tipo e messaggio descrittivo.
- **GameEventListener**: contratto per chi vuole essere notificato degli eventi.

## controller

- **GameController**: orchestra un turno di gioco — esegue l'azione del giocatore, fa avanzare effetti e guardie, verifica la cattura, espone gli NPC e gli oggetti nella stanza corrente, notifica gli ascoltatori e la fine del turno.

## ui.swing

- **GameWindow**: finestra principale; mostra titolo, menu, guida e partita tramite CardLayout, gestisce il focus della tastiera tra i pannelli e costruisce la partita solo quando il giocatore la sceglie.
- **UiTheme**: colori e stili condivisi da tutte le schermate, per un aspetto visivo coerente.

## ui.swing.panel

- **TitlePanel**: schermata iniziale, invita a premere un tasto per continuare.
- **MenuPanel**: menu principale (nuova partita, carica partita e guida non ancora implementate, esci).
- **GamePanel**: contiene GameCanvas e StatusPanel, i pulsanti per parlare con gli NPC, raccogliere oggetti, aprire i passaggi bloccati, usare le pillole e leggere i documenti, un pulsante per salvare e un log testuale degli eventi.
- **GameCanvas**: vista grafica della stanza corrente; il personaggio si muove con frecce/WASD, con transizione visiva tra stanze. La posizione a schermo è puramente cosmetica, il modello di gioco ragiona solo per stanze.
- **StatusPanel**: pannello laterale con statistiche (valore effettivo e modificatori temporanei), fiducia degli NPC e inventario; si ridisegna a ogni evento leggendo lo stato dal controller.
- **GuidePanel**: schermata con obiettivo, comandi e consigli, con un pulsante per tornare al menu.
- **MenuPanel**: menu principale (nuova partita, carica partita se esiste un salvataggio, guida, esci).

## content.level

- **LevelData / RoomData / ExitData / ObstacleData**: rappresentazioni grezze (DTO) della struttura di un livello così come appare nel JSON; usate solo per il parsing.
- **LevelLoader**: legge un file JSON e costruisce le vere Room del dominio, collegando le uscite e creando gli Obstacle corrispondenti.
- **Level**: risultato del caricamento di un livello — stanza di partenza e tutte le stanze indicizzate per id.

## content.npc

- **NpcData / NpcListData / RequestData / ConditionData / RewardData / DialogueData**: rappresentazioni grezze (DTO) di NPC, richieste e battute così come appaiono nel JSON.
- **NpcLoader**: legge un file JSON e costruisce i veri Npc del dominio, oltre alle Request associate (tenute separate da Npc per non far dipendere core.model.character da core.model.interaction).
- **NpcContent**: risultato del caricamento degli NPC — gli Npc e le Request associate, indicizzate per id dell'NPC.

## content.item

- **ItemData / ItemListData**: rappresentazioni grezze (DTO) degli oggetti raccoglibili così come appaiono nel JSON.
- **ItemLoader**: legge un file JSON e costruisce i veri Item del dominio (oggetti generici, documenti, chiavi, pillole con il loro Effect), raggruppati per stanza e indicizzati per id.
- **ItemContent**: risultato del caricamento degli oggetti — raggruppati per stanza (per posizionarli a inizio partita) e indicizzati per id (per ricostruire un salvataggio).
- **EffectData / PenaltyData**: rappresentazioni grezze (DTO) dell'effetto di una pillola così come appare nel JSON.

## content.player

- **PlayerData**: rappresentazione grezza (DTO) della protagonista così come appare nel JSON (nome e statistiche di base).
- **PlayerLoader**: legge un file JSON e costruisce una nuova Player con le statistiche iniziali.

## persistence

- **GameSnapshot**: istantanea serializzabile dello stato dinamico della partita (solo id e valori primitivi).
- **SaveRepository**: contratto per salvare e caricare un'istantanea.
- **JsonSaveRepository**: implementazione su file JSON, con un unico slot di salvataggio.
- **GameStateMapper**: converte tra GameState (oggetti veri) e GameSnapshot (serializzabile), usando le stanze e gli oggetti già caricati da content per ricostruire i riferimenti.

## Main

- **Main**: punto di avvio; carica i contenuti, prepara il salvataggio e apre la finestra, senza contenere logica di gioco.