# Uso di strumenti di AI

## Strumenti utilizzati

Per lo sviluppo di **Hush** sono stati utilizzati **Claude** (Anthropic) e **Gemini** (Google) tramite interfaccia conversazionale. I due strumenti sono stati impiegati in modo complementare come consulenti tecnici durante la progettazione e lo sviluppo — confrontando le diverse soluzioni e analisi proposte da entrambi i modelli — oltre che come supporto nella stesura dei test.

## Scopo dell'utilizzo

L'intelligenza artificiale è stata utilizzata come supporto consultivo per confrontare soluzioni tecniche e velocizzare l'analisi di specifici problemi, mantenendo interamente a carico dello studente la progettazione, la scrittura del codice applicativo e la realizzazione dell'interfaccia. Nello specifico, gli strumenti sono stati impiegati per:

* **Analisi architetturale:** confrontare pattern e strutture di package per garantire il disaccoppiamento tra logica di dominio, gestione del flusso e interfaccia grafica, in ottica di estendibilità futura e rispetto dei principi SOLID.
* **Consulenza su codice e interfaccia Swing:** ricevere suggerimenti puntuali, chiarimenti sull'uso delle API standard di Java/Swing e feedback su singole scelte implementative.
* **Testing e debugging:** ottenere supporto nella scrittura delle suite di test JUnit e nell'analisi delle cause di specifici errori emersi durante lo sviluppo.

## Ripartizione delle attività

| Ambito | Contributo dell'AI | Contributo dello studente |
| :--- | :--- | :--- |
| **Concept e requisiti** | Proposta di varianti narrative e spunti per i dialoghi degli NPC | Ideazione del concept di *Hush*, definizione delle meccaniche di gioco (esplorazione a turni, gestione risorse/statistiche, interazioni e progressione) e stesura dei contenuti |
| **Architettura e Design** | Confronto tra alternative strutturali, pattern e punti di estensione | Definizione dei requisiti, scelta della separazione tra *Model*, *View* e *Controller* per favorire future estensioni multipiattaforma, scelta della persistenza tramite JSON e definizione delle responsabilità delle classi |
| **Sviluppo del codice** | Supporto consultivo su sintassi, gestione del parsing JSON e suggerimenti su singole funzioni | Progettazione e scrittura del codice sorgente nel package `it.unicam.cs.mpgc.rpg129668`, implementazione delle classi, gestione della persistenza e rispetto dei principi SOLID |
| **Interfaccia grafica (Swing)** | Consulenza su componenti Swing, layout manager e gestione degli eventi | Progettazione e implementazione dell'intera interfaccia grafica (schermata del titolo, menu, area di gioco, dialoghi), scelte cromatiche e rifinitura visiva |
| **Testing e Debug** | Supporto nella scrittura dei casi di test JUnit e aiuto nell'analisi di specifici errori | Revisione, adattamento ed esecuzione delle suite di test, playtesting manuale delle funzionalità, individuazione e risoluzione dei bug |

## Controllo qualità e validazione

Ogni suggerimento e caso di test realizzato con il supporto dell'AI è stato revisionato e adattato manualmente prima dell'integrazione, verificando l'aderenza ai principi SOLID, la leggibilità e la coerenza con le responsabilità assegnate a ciascuna classe. Il corretto funzionamento dell'applicazione è stato validato tramite l'esecuzione dei test JUnit e attraverso sessioni di test manuale su tutte le funzionalità implementate (navigazione, raccolta e utilizzo oggetti, dialoghi, salvataggio e caricamento dello stato di gioco).