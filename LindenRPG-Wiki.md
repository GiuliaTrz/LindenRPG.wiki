<img width="800" height="533" alt="Wiki" src="https://github.com/user-attachments/assets/33d49dbf-7052-4f63-927b-02ca8a35fe87" />

# LindenRPG

## 1. Funzionalità implementate

Il progetto implementa una demo giocabile di un RPG con:

- **Creazione del personaggio**: l’utente inserisce un nome valido (solo caratteri alfanumerici, `-` e `_`, lunghezza massima 50).
- **Scelta del tipo di mago**: durante il dialogo iniziale il giocatore sceglie tra quattro elementi, associati a quattro tipi di mago diversi: Emberweaver (fuoco), Tideweaver (acqua), Gustweaver (vento), Earthweaver (terra). Ogni tipo ha statistiche e abilità diverse.
- **Dialoghi ramificati**: il flusso narrativo è definito in un file JSON (`dialogues.json`). Ogni nodo può avere testo, speaker, opzioni multiple, condizioni di visibilità ed effetti.
- **Sistema di condizioni**: le opzioni di dialogo possono essere mostrate solo se il giocatore soddisfa determinati requisiti (es. possedere un oggetto, essere di un certo tipo di mago).
- **Sistema di effetti**: la scelta di un’opzione può applicare modifiche al personaggio (es. impostare il tipo di mago).
- **Combattimento a turni**: il giocatore seleziona una skill e infligge danni al nemico; il nemico risponde con un attacco dopo un breve ritardo.
- **Persistenza**: lo stato di gioco (personaggio, nemico, ID dialogo corrente) viene salvato automaticamente in un file JSON. È possibile caricare una partita esistente o eliminare i salvataggi.
- **Interfaccia grafica JavaFX**: menu principale, finestra di gioco, gestione dei salvataggi.
- **Supporto per UI alternative**: l’interfaccia `GameUI` astrae le operazioni di I/O, permettendo di aggiungere in futuro una UI testuale o web.

## 2. Responsabilità individuate

Il progetto è stato suddiviso in package con le seguenti responsabilità:

- **`battle`** – Gestisce il combattimento a turni, l’uso delle skill e il turno del nemico.
- **`character`** – Rappresenta i personaggi giocanti e non giocanti, con attributi e azioni.
- **`dialogue`** – Carica ed esegue i dialoghi, gestisce condizioni ed effetti sulle scelte.
- **`engine`** – Coordina il flusso di gioco: dialoghi, battaglie, salvataggi.
- **`models`** – Contiene enumerazioni e classi di supporto (Skill, MageType, Item, Equip).
- **`persistence`** – Gestisce salvataggio e caricamento dello stato di gioco su file JSON.
- **`ui`** – Fornisce l’astrazione dell’interfaccia utente e le implementazioni concrete.

## 3. Classi ed interfacce sviluppate

### Package `battle`

- **BattleManager**  
  Gestisce un combattimento a turni tra il giocatore e un nemico.  
  Metodi principali: `startBattle(GameState)`, `executeTurn(...)`, `useSkill(...)`.

- **EnemyFactory**  
  Crea una lista di nemici predefiniti per la demo.

### Package `character`

- **CombatCharacter** (astratta)  
  Classe base per personaggi che partecipano ai combattimenti. Contiene HP, MP, nome, immagine e metodi per subire danni, curarsi e consumare MP.

- **Nemico**  
  Estende `CombatCharacter` e aggiunge un valore di attacco fisso.

- **NPC**  
  Rappresenta un personaggio non giocante usato nei dialoghi, non combatte.

- **Personaggio**  
  Estende `CombatCharacter` e rappresenta il giocatore. Gestisce il tipo di mago, l’inventario e l’arma (queste ultime due non ancora implementate: sono state inizializzate per mostrare possibili sviluppi futuri).

### Package `dialogue`

- **Dialogue**  
  Modella un nodo di dialogo con id, testo, speaker, opzioni e flag per battaglia.

- **Option**  
  Rappresenta una scelta possibile: testo, prossimo nodo, effetto e condizione.

- **DialoguePlayer**  
  Esegue il flusso di dialogo a partire da un nodo, gestendo condizioni e scelte dell’utente.

- **DialogueLoader**  
  Carica i dialoghi da un file JSON nel classpath.

- **DialogueResult** (record)  
  Risultato dell’esecuzione di un dialogo: effetto selezionato, ultimo nodo visitato, flag battaglia.

- **ConstantManager**  
  Sostituisce i segnaposto/placeholder nei testi dei dialoghi, per esempio per sostituire `$playerName$`.

- **ConditionFactory**  
  Mappa chiavi stringa a condizioni di dialogo concrete.

- **DialogueCondition** (interfaccia)  
  Contratto per le condizioni di visibilità delle opzioni.

- **HasItemCondition**  
  Verifica se il giocatore possiede un oggetto specifico.

- **HasMageTypeCondition**  
  Verifica se il giocatore è di un determinato tipo di mago.

### Package `dialogue.effects`

- **EffectFactory**  
  Mappa chiavi stringa a effetti concreti.

- **DialogueEffect** (interfaccia)  
  Contratto per gli effetti applicabili al personaggio.

- **SetMageEffect**  
  Implementazione che imposta il tipo di mago del giocatore.

### Package `engine`

- **GameEngine**  
  Orchestratore principale: crea nuove partite, carica/salva, esegue dialoghi e avvia battaglie.

### Package `models`

- **MageType** (enum)  
  Definisce i quattro tipi di mago con HP, MP, skill e flavour text.

- **Skill** (enum)  
  Elenco di abilità con danno, cura, costo MP.

- **Item**  
  Oggetto generico con nome, descrizione, tipo e valore.

- **ItemType** (enum)  
  Tipologie di oggetti: HEAL, RESTORE_MP, QUEST.

- **Equip** (enum)  
  Armi disponibili (Spada, Arco, Bastone Magico). Non ancora utilizzate.

### Package `persistence`

- **GameState**  
  Contenitore dei dati da salvare: personaggio, nemico, ID dialogo corrente.

- **SaveManager** (interfaccia)  
  Astrazione per le operazioni di salvataggio/caricamento.

- **JsonSaveManager**  
  Implementazione di `SaveManager` che usa Gson per serializzare in JSON.

- **SaveLoadException**  
  Eccezione personalizzata per errori di I/O.

### Package `ui`

- **GameUI** (interfaccia)  
  Astrazione delle operazioni di interazione con l’utente: messaggi, scelte, aggiornamenti di stato.

- **ConsoleUI**  
  Implementazione testuale di `GameUI` per il debugging o uso da terminale.

- **JavaFXUI**  
  Implementazione di `GameUI` che delega a un controller JavaFX.

- **MainWindowController**  
  Controller del menu principale: crea/carica partite, gestisce salvataggi.

- **GameWindowController**  
  Controller della finestra di gioco: mostra dialoghi, opzioni, stato battaglia.

- **DeleteSaveController**  
  Controller per la finestra di eliminazione dei salvataggi.

- **App**  
  Classe main che avvia l’applicazione JavaFX.

## 4. Organizzazione dei dati e persistenza

I dati di gioco vengono salvati in formato JSON tramite la libreria Gson.  
La classe `GameState` contiene:

- `Personaggio player` – il personaggio del giocatore (inclusi HP, MP, tipo di mago, inventario)
- `Nemico enemy` – il nemico corrente (se presente)
- `String currentDialogueId` – l’ultimo nodo di dialogo raggiunto (checkpoint)

L’interfaccia `SaveManager` definisce i metodi `save` e `load`.  
L’implementazione `JsonSaveManager` scrive/legge da un file specificato nel costruttore.  
I file di salvataggio vengono memorizzati nella cartella `saves/` con estensione `.json`.  
Il salvataggio automatico avviene dopo ogni dialogo o battaglia, a meno che il gioco non sia terminato o il giocatore sia stato sconfitto.

## 5. Meccanismi per integrare nuove funzionalità

Il progetto è progettato per essere estendibile:

- **Nuovi tipi di mago**: aggiungere una costante in `MageType` con HP, MP, skill e testo descrittivo. Le skill vanno aggiunte in `Skill`.
- **Nuovi nemici**: modificare `EnemyFactory.createDefaultEnemies()` aggiungendo nuovi oggetti `Nemico`.
- **Nuovi dialoghi**: inserire nuovi nodi nel file `dialogues.json`, rispettando la struttura esistente.
- **Nuove condizioni**: implementare l’interfaccia `DialogueCondition` e registrare la classe in `ConditionFactory` con una chiave univoca.
- **Nuovi effetti**: implementare `DialogueEffect` e registrare la classe in `EffectFactory`.
- **Nuove UI**: implementare l’interfaccia `GameUI` (es. per un’interfaccia web o mobile). La logica di gioco rimane invariata.
- **Nuovi sistemi di persistenza**: implementare `SaveManager` (es. database relazionale o cloud) e sostituire l’istanza in `MainWindowController`.

**Nota importante su Equipaggiamento e Inventario**  
Al momento l’inventario e l’equipaggiamento non sono stati ancora implementati a livello di gameplay, ma sono già presenti nella struttura del personaggio. `Personaggio` possiede una lista di `Item` e un campo `weapon` di tipo `Equip`, con metodi come `addItem`, `removeItem`, `useItem` e `setWeapon`.  
In futuro si potranno aggiungere nuovi tipi di oggetti equipaggiabili (armi, armature, accessori) e realizzare un sistema di equipaggiamento a slot, ad esempio tramite un’interfaccia `Equippable` o l’introduzione di bonus alle statistiche.

## 6. Dichiarazione dettagliata di uso di strumenti di AI

Durante la realizzazione del progetto sono stati utilizzati strumenti di intelligenza artificiale generativa, in particolare **ChatGPT** (modello conversazionale), per i seguenti scopi:

- **Progettazione dell’architettura**: suggerimenti per favorire l’estendibilità.
- **Scrittura di codice**: boilerplate CSS, correzioni per la parte grafica, porzioni di logica per la gestione asincrona (CompletableFuture).
- **Refactoring**: proposte di miglioramento del codice per aderire ai principi SOLID e ridurre duplicazioni.
- **Debugging**: supporto nell’identificazione di bug.
- **Generazione immagini**: creazione di asset grafici e sprite.
- **Documentazione**: assistenza nella stesura di README e Wiki.

Nessuna porzione di codice è stata copiata senza comprenderne il funzionamento.

---

**Nota:** questa Wiki riflette lo stato attuale della demo (agosto 2026). Sarà aggiornata in futuro con nuove funzionalità.