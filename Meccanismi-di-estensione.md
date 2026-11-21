# Meccanismi di estensione

Il progetto è costruito attorno a diverse interfacce che permettono di aggiungere nuovo comportamento senza modificare le classi esistenti:

| Interfaccia | Dove si trova | Implementazioni attuali | Come estenderla |
|---|---|---|---|
| Effect | core.model.effect | StatModifier, Confusion | Creare una nuova classe che implementa Effect |
| Obstacle | core.model.world | Door | Creare una nuova classe (es. Puzzle) |
| Behavior | core.model.character | PatrolBehavior | Creare una nuova classe (es. RandomBehavior) |
| Condition | core.model.interaction | HasItemCondition, StatCondition | Creare una nuova classe e aggiungere un `case` in `createCondition` di `NpcLoader` |
| Reward | core.model.interaction | TakeItemReward, TrustReward, KnowledgeReward | Creare una nuova classe |
| GameAction | core.action | MoveAction, UseKeyAction, ReadAction, UsePillAction, TalkAction | Creare una nuova classe |
| DetectionRule | core.rule | SameRoomDetectionRule | Creare una nuova classe (es. basata su distanza/raggio visivo) |
| CapturePolicy | core.rule | ReturnToRoomCapturePolicy | Creare una nuova classe, o comporre più CapturePolicy insieme |
| SaveRepository | persistence | JsonSaveRepository | Creare una nuova classe (es. salvataggio su database, su più slot) |

## Organizzazione dei dati

Le definizioni statiche del mondo di gioco (stanze, collegamenti, ostacoli, NPC, richieste, oggetti, pillole) sono separate dal codice e vivono in file JSON sotto `src/main/resources/content` (`level1.json`, `npcs.json`, `items.json`, `player.json`). Ogni file è letto da un loader (`LevelLoader`, `NpcLoader`, `ItemLoader`) tramite Gson, che costruisce gli oggetti del dominio corrispondenti. Aggiungere un nuovo livello, un nuovo NPC o un nuovo oggetto significa modificare i file JSON, senza scrivere codice Java aggiuntivo.
Le statistiche iniziali della protagonista si cambiano modificando `player.json`, senza toccare il codice.

Quando serve un nuovo *tipo* di contenuto, si aggiunge un `case` nel metodo del loader che traduce il campo `type` del JSON nella classe del dominio:

| Cosa aggiungere | Dove | Tipi attuali |
|---|---|---|
| Tipo di ostacolo | `createObstacle` in `LevelLoader` | `door` |
| Tipo di oggetto | `createItem` in `ItemLoader` | `generic`, `key`, `pill`, `document` |
| Tipo di effetto | `createEffect` in `ItemLoader` | `statModifier`, `confusion` |
| Tipo di condizione | `createCondition` in `NpcLoader` | `hasItem`, `statAtLeast` |
| Tipo di ricompensa | `createReward` in `NpcLoader` | `takeItem`, `trust`, `knowledge` |

Ad esempio `statAtLeast`, la condizione sul valore minimo di una statistica, è stata aggiunta con un `case` in `createCondition`, senza modificare `Request` né `TalkAction`.

Tutto lo stato dinamico della partita (inventario, oggetti nelle stanze, conoscenze, fiducia, effetti attivi, richieste completate) è centralizzato in `GameState`. Le classi di definizione statica (`Room`, `Npc`, `Request`) non hanno stato proprio che cambi nel tempo: questo rende `persistence` più semplice, perché basta serializzare un unico oggetto.
## Estendibilità su più dispositivi

`core` (modello, azioni) non dipende da nessun altro package: non conosce né l'interfaccia grafica (`ui`) né la persistenza (`persistence`). Una futura versione mobile o web richiederebbe solo un nuovo package sotto `ui` che usi le stesse classi di `core`, senza modificarle.

Le coordinate usate da GameCanvas per disegnare il movimento del personaggio sono puramente cosmetiche e vivono solo nella UI: non fanno parte del modello di gioco (GameState, Room), che continua a ragionare solo per stanze. È per questo che DetectionRule (vedi sopra) non le utilizza ancora.

Nuovi tipi di ostacolo si aggiungono con un nuovo `case` nel metodo `createObstacle` di `LevelLoader`. Lo stesso pattern vale per nuovi tipi di Condition e Reward, aggiunti con un nuovo `case` nei metodi corrispondenti di `NpcLoader`.

## Persistenza

Lo stato dinamico della partita (GameState) viene convertito in un GameSnapshot serializzabile tramite GameStateMapper, e salvato come file JSON da JsonSaveRepository. Il salvataggio è esplicito (pulsante "Salva partita" in gioco) e a slot singolo. Gli effetti attivi non vengono ancora salvati: dopo un caricamento sono considerati scaduti (vedi TODO in GameSnapshot).