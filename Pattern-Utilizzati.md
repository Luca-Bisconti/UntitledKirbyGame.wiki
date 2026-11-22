# Design Patterns e Scelte Architetturali

## Framework

Il framework è stato progettato per lo sviluppo di giochi 2D, con particolare attenzione alla pixel art, alla modularità e alla separazione delle responsabilità.

L'architettura si basa su un Scene Graph gerarchico, un sistema di componenti e una Scriptable Rendering Pipeline (SRP) configurabile.

### Composite

Il pattern **Composite** costituisce la base del Scene Graph.

La classe `Node` gestisce una gerarchia di nodi attraverso una relazione padre-figlio. Ogni nodo può contenere altri nodi, permettendo di rappresentare oggetti complessi come composizioni di elementi più semplici.

Le trasformazioni locali vengono combinate con quelle degli antenati mediante `Transform2D.compose()`, producendo la trasformazione globale.

`Node` impedisce inoltre la creazione di cicli nella gerarchia e non permette a un nodo di appartenere contemporaneamente a più genitori.

`Scene` mantiene un riferimento al nodo radice e coordina l'elaborazione della gerarchia.

### Component Pattern

Il **Component Pattern** permette di estendere il comportamento dei nodi attraverso la composizione anziché ricorrere esclusivamente all'ereditarietà.

La classe `Node` mantiene una collezione di oggetti che implementano `Component`.

Le interfacce specializzate definiscono le capacità dei componenti:

- `Updatable`: aggiornamento durante il ciclo ordinario.
- `PostUpdatable`: aggiornamento nella fase successiva.
- `InputHandler`: gestione dell'input.

Alcune implementazioni concrete sono:

- `SpriteAnimator`, responsabile delle animazioni.
- `CameraFollowComponent`, responsabile dell'inseguimento della camera.
- `ParallaxComponent`, utilizzato per il posizionamento degli sfondi.
- `PlayerController`, responsabile del controllo del personaggio nella demo.

Un componente può implementare più interfacce, anche se l'attuale gestione dell'aggiornamento assegna priorità alla fase `PostUpdatable` quando entrambe le interfacce sono implementate.

L'approccio permette di associare comportamenti diversi allo stesso nodo senza moltiplicare le sottoclassi.

### Strategy

Il pattern **Strategy** viene utilizzato nel sistema di rendering attraverso l'interfaccia `RenderPass`.

Ogni implementazione definisce un'operazione grafica eseguibile su un render target.

Tra le implementazioni disponibili:

- `Compositor`, per la composizione delle immagini.
- `JavaFXNativeBloomPass`, per l'applicazione dell'effetto bloom.

Il `Renderer` esegue le pass attraverso l'interfaccia comune, senza dipendere direttamente dalla loro implementazione.

Le operazioni possono essere sostituite o riorganizzate modificando la configurazione della pipeline.

### Pipeline

Il rendering è organizzato secondo un'architettura **Pipeline**, che suddivide l'elaborazione grafica in fasi distinte.

Il flusso principale comprende:

1. Attraversamento del Scene Graph mediante `DrawCollector`.
2. Verifica della visibilità degli sprite attraverso frustum culling.
3. Generazione e ordinamento delle `DrawCall`.
4. Rendering degli elementi nei rispettivi `RenderTarget`.
5. Esecuzione delle `RenderPass` configurate.
6. Composizione dell'immagine finale.

Il `Renderer` riceve una `DrawList` già costruita e ordinata per layer e `zIndex`.

Le pass vengono configurate attraverso `PassBinding`, che associa:

- L'operazione da eseguire.
- Il render target di input.
- Il render target di output.
- L'eventuale cancellazione del contenuto precedente dell'output.

Le `RenderPass` sono intenzionalmente indipendenti dalla `DrawList` e dal Scene Graph.

Questo consente di applicare effetti grafici a immagini precedentemente renderizzate, senza conoscere gli oggetti che le hanno generate.

La pipeline supporta inoltre render target a risoluzioni differenti, purché rispettino i vincoli di configurazione previsti dal renderer.

### Adapter e astrazione del backend

Il framework utilizza interfacce per separare il nucleo applicativo dalle API di JavaFX.

Tra le principali astrazioni:

- `DrawContext`, per le operazioni grafiche.
- `RenderTarget`, per le superfici di rendering.
- `TextureLoader`, per il caricamento delle texture.
- `Window`, per la gestione della finestra.

Le implementazioni JavaFX traducono queste operazioni nelle chiamate specifiche della libreria.

`JavaFXInputAdapter` rappresenta un esempio particolarmente diretto del pattern **Adapter**: converte gli eventi della tastiera JavaFX nelle azioni definite dall'enumerazione `Action`, aggiornando `PolledInput`.

Le altre implementazioni del backend seguono principalmente un'architettura basata su interfacce e implementazioni intercambiabili, non necessariamente il pattern Adapter nella sua forma canonica.

### Factory

Il principio di **Factory** viene utilizzato nella costruzione delle scene attraverso `DemoSceneFactory`.

La classe centralizza la creazione della scena dimostrativa, occupandosi dell'inizializzazione di:

- Scene Graph e camera.
- Texture e sprite.
- Componenti e animazioni.
- Render target.
- Scriptable Rendering Pipeline.

La factory restituisce una `Scene` configurata, separando la logica di costruzione dalla gestione del ciclo di gioco.

Si tratta di una factory applicativa, non di un'implementazione canonica del pattern Factory Method.

### Registry e Caching

Il sistema di gestione delle texture utilizza `TextureStore` come registro delle risorse.

Le texture sono associate a una chiave costituita dal percorso del file e vengono recuperate attraverso `get()`.

La classe implementa anche un meccanismo di caching tramite `computeIfAbsent()`, evitando di caricare ripetutamente la stessa risorsa attraverso lo store.

Il caricamento effettivo viene delegato all'interfaccia `TextureLoader`.

`TextureStore` permette inoltre di rimuovere singole associazioni o svuotare la cache.

Queste operazioni eliminano i riferimenti mantenuti dallo store, senza implicare necessariamente la distruzione immediata delle texture ancora utilizzate altrove.

### Lazy Evaluation e Cache Invalidation

La classe `Node` utilizza un meccanismo di valutazione differita per le trasformazioni globali.

La trasformazione `world` viene calcolata attraverso `getWorld()` soltanto quando il valore non è già disponibile nella cache.

Quando una trasformazione locale cambia oppure viene modificata la gerarchia, `markDirty()` invalida la trasformazione globale del nodo e di tutti i discendenti.

Questo evita di ripetere inutilmente la composizione delle trasformazioni quando la gerarchia rimane invariata.

Il meccanismo combina **Lazy Evaluation**, caching e propagazione dell'invalidazione.

### Data-Oriented Rendering

Il sistema grafico separa la struttura della scena dalle informazioni necessarie al rendering.

`DrawCollector` attraversa i nodi e raccoglie le informazioni di disegno in oggetti `DrawCall`.

Una `DrawCall` contiene:

- `TextureRegion`.
- `Transform2D`.
- `layer`.
- `zIndex`.

Durante la raccolta, per gli oggetti `Sprite`, viene costruito un Axis-Aligned Bounding Box (AABB) a partire dai quattro vertici trasformati della texture.

Il bounding box viene confrontato con la regione visibile della camera per stabilire se lo sprite debba essere incluso.

Per gli altri tipi di `Drawable` non viene effettuato lo stesso controllo geometrico specifico.

Le draw call risultanti vengono ordinate per layer e `zIndex`.

Questa soluzione riprende alcuni principi del Data-Oriented Design, senza implementare un'architettura completamente data-oriented.

---

## Note

### Gestione del Game Loop

Il ciclo principale è coordinato da `GameLoop`.

Ogni frame esegue le seguenti operazioni:

1. Acquisizione dello stato dell'input.
2. Elaborazione dell'input nella scena.
3. Aggiornamento della logica di gioco.
4. Aggiornamento dei componenti `PostUpdatable`.
5. Raccolta delle draw call.
6. Rendering.
7. Conclusione del frame di input.

Il delta time viene calcolato utilizzando i timestamp forniti dall'host e limitato a un massimo di 0,05 secondi.

Il limite evita che ritardi particolarmente elevati producano singoli aggiornamenti con intervalli temporali eccessivi.

### Aggiornamento in due fasi

`Scene.update()` distingue l'aggiornamento ordinario dal post-aggiornamento.

Nella prima fase vengono eseguiti i componenti `Updatable` e visitati i nodi figli.

Nella seconda vengono eseguiti i componenti `PostUpdatable`.

La distinzione permette di rimandare alcune operazioni finché la logica principale non è stata aggiornata.

Un esempio è `CameraFollowComponent`, che modifica la camera dopo l'aggiornamento degli oggetti di gioco e successivamente aggiorna gli sfondi associati.

La struttura richiama alcuni principi di orchestrazione del Template Method, ma il suo comportamento è definito principalmente dalle interfacce dei componenti e dal ciclo di aggiornamento della scena.

### Responsabilità di Node

`Node` concentra alcune responsabilità strettamente correlate:

- Gestione della gerarchia.
- Trasformazioni locali e globali.
- Gestione dei componenti.
- Propagazione dell'input.
- Aggiornamento dei nodi figli.

Questa scelta è intenzionale.

Separare ulteriormente tali responsabilità avrebbe richiesto un maggiore numero di oggetti intermedi e avrebbe complicato alcune operazioni fondamentali del Scene Graph.

Si è preferito mantenere in `Node` le funzionalità strutturali, delegando ai componenti i comportamenti specifici.

### Alternative al Component Pattern

Un'alternativa sarebbe stata utilizzare una gerarchia di classi specializzate per ogni combinazione di funzionalità.

Questo avrebbe prodotto un numero crescente di sottoclassi, con il rischio di duplicare comportamenti comuni.

La composizione permette invece di combinare funzionalità indipendenti sullo stesso nodo.

### Alternative alla Scriptable Rendering Pipeline

Una soluzione alternativa sarebbe stata utilizzare un renderer monolitico, incaricato sia del disegno della scena sia degli effetti di post-processing.

Questo avrebbe semplificato inizialmente l'implementazione, ma avrebbe aumentato l'accoppiamento tra le diverse operazioni grafiche.

La pipeline adottata permette di configurare pass riutilizzabili, applicare effetti a layer specifici e comporre risultati ottenuti a risoluzioni differenti.

Il principale compromesso è una maggiore complessità nella gestione dei render target e delle dipendenze tra le pass.

### Gestione delle dipendenze

Il framework evita di imporre un sistema globale di Dependency Injection o un Service Locator centralizzato.

Le dipendenze principali vengono fornite esplicitamente ai costruttori o ai metodi di configurazione.

Ad esempio:

- `Renderer` riceve un `DrawContext` e i render target.
- `TextureStore` riceve un `TextureLoader`.
- `GameLoop` riceve `Renderer`, `Scene` e `PolledInput`.

Questo limita la necessità di accedere a oggetti globali condivisi e rende più esplicite le dipendenze delle singole classi.