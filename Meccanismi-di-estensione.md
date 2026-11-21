# Meccanismi di estensione

Il progetto è costruito attorno a diverse interfacce che permettono di aggiungere nuovo comportamento senza modificare le classi esistenti:

| Interfaccia | Dove si trova | Implementazioni attuali | Come estenderla |
|---|---|---|---|
| Effect | core.model.effect | StatModifier, Confusion | Creare una nuova classe e aggiungere un `case` in `createEffect` di `ItemLoader` |
| Obstacle | core.model.world | Door | Creare una nuova classe (es. Puzzle) e aggiungere un `case` in `createObstacle` di `LevelLoader` |
| Item | core.model.item | GenericItem, Key, Pill, Document | Creare una nuova classe e aggiungere un `case` in `createItem` di `ItemLoader` |
| Behavior | core.model.character | PatrolBehavior | Creare una nuova classe (es. RandomBehavior) |
| Condition | core.model.interaction | HasItemCondition, StatCondition | Creare una nuova classe e aggiungere un `case` in `createCondition` di `NpcLoader` |
| Reward | core.model.interaction | TakeItemReward, TrustReward, KnowledgeReward | Creare una nuova classe e aggiungere un `case` in `createReward` di `NpcLoader` |
| GameAction | core.action | MoveAction, PickUpAction, TryUnlockAction, ReadAction, UsePillAction, TalkAction | Creare una nuova classe |
| DetectionRule | core.rule | SameRoomDetectionRule | Creare una nuova classe (es. basata su distanza/raggio visivo) |
| CapturePolicy | core.rule | ReturnToRoomCapturePolicy | Creare una nuova classe, o comporre più CapturePolicy insieme |
| SaveRepository | persistence | JsonSaveRepository | Creare una nuova classe (es. salvataggio su database, su più slot) |

## Estendere i contenuti

I contenuti del gioco sono definiti in file JSON (vedi [[Organizzazione dei dati e persistenza]]). Quando serve un nuovo *tipo* di contenuto, si aggiunge un `case` nel metodo del loader che traduce il campo `type` del JSON nella classe del dominio:

| Cosa aggiungere | Dove | Tipi attuali |
|---|---|---|
| Tipo di ostacolo | `createObstacle` in `LevelLoader` | `door` |
| Tipo di oggetto | `createItem` in `ItemLoader` | `generic`, `key`, `pill`, `document` |
| Tipo di effetto | `createEffect` in `ItemLoader` | `statModifier`, `confusion` |
| Tipo di condizione | `createCondition` in `NpcLoader` | `hasItem`, `statAtLeast` |
| Tipo di ricompensa | `createReward` in `NpcLoader` | `takeItem`, `trust`, `knowledge` |

Ad esempio `statAtLeast`, la condizione sul valore minimo di una statistica, è stata aggiunta con un `case` in `createCondition`, senza modificare `Request` né `TalkAction`.

## Estendibilità su più dispositivi

`core` (modello, azioni) non dipende da nessun altro package: non conosce né l'interfaccia grafica (`ui`) né la persistenza (`persistence`). Una futura versione mobile o web richiederebbe solo un nuovo package sotto `ui` che usi le stesse classi di `core`, senza modificarle.

Le coordinate usate da GameCanvas per disegnare il movimento del personaggio sono puramente cosmetiche e vivono solo nella UI: non fanno parte del modello di gioco (GameState, Room), che continua a ragionare solo per stanze. È per questo che DetectionRule (vedi sopra) non le utilizza ancora.