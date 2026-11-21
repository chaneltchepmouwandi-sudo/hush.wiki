# Organizzazione dei dati e persistenza

## Dati statici: i contenuti

Le definizioni del mondo di gioco sono separate dal codice e vivono in file JSON sotto `src/main/resources/content`:

| File | Contenuto | Loader |
|---|---|---|
| `level1.json` | stanze, uscite e ostacoli | `LevelLoader` |
| `npcs.json` | NPC, posizione, richieste e battute | `NpcLoader` |
| `items.json` | oggetti, pillole (con il loro effetto) e documenti | `ItemLoader` |
| `player.json` | nome e statistiche iniziali della protagonista | `PlayerLoader` |

Ogni loader legge il file con Gson in classi dati (DTO: solo campi, nessuna logica) e le traduce negli oggetti del dominio. Un campo `type` sceglie la classe concreta (vedi [[Meccanismi di estensione]]). Aggiungere stanze, NPC, oggetti o pillole significa modificare i file JSON, senza scrivere codice Java.

I contenuti vengono caricati da zero a ogni partita, così gli oggetti con stato (le pillole contano i turni rimanenti del loro effetto) non sono condivisi tra partite diverse.

## Stato dinamico: GameState

Tutto ciò che cambia durante una partita è in un unico oggetto, `GameState`: la protagonista (con le sue statistiche), la posizione, l'inventario, gli oggetti ancora presenti nelle stanze, le conoscenze sbloccate, la fiducia verso gli NPC, gli effetti attivi e le richieste completate. Le classi di definizione (`Room`, `Npc`, `Request`) non hanno stato che cambi nel tempo, con un'eccezione nota: `Door` tiene al suo interno se è aperta (vedi "Limiti noti").

## Persistenza

- Il salvataggio è esplicito (pulsante "Salva partita") e a slot singolo: il file `hush-save.json`, nella cartella da cui si avvia il gioco.
- `GameStateMapper` converte lo stato in un `GameSnapshot`, una classe di soli id e valori semplici, che `JsonSaveRepository` scrive in JSON.
- Il caricamento fa il percorso inverso: gli id dello snapshot vengono risolti con le stanze e gli oggetti appena caricati da `content`. Il salvataggio quindi non duplica le definizioni del mondo, contiene solo ciò che è cambiato rispetto all'inizio.
- `SaveRepository` è un'interfaccia: un supporto diverso (più slot, un database) si ottiene con una nuova implementazione, senza modificare il resto.

Cosa viene salvato: nome e statistiche di base, stanza corrente, inventario, oggetti ancora nelle stanze, conoscenze sbloccate, fiducia verso gli NPC e richieste completate.

## Limiti noti

- Gli effetti attivi (ad esempio una pillola ancora in corso) non vengono salvati: dopo un caricamento sono considerati scaduti.
- Lo stato delle porte non viene salvato: dopo un caricamento tornano chiuse. La chiave resta nell'inventario, quindi si possono riaprire.
- Il salvataggio non è versionato: un salvataggio creato prima dell'aggiunta di nuovi oggetti nei contenuti non li contiene.