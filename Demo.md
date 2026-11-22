# Demo — Stato Attuale

## Panoramica

La demo è stata realizzata per mostrare il funzionamento del framework e verificare l'integrazione tra i suoi principali sottosistemi.

L'ambiente rappresenta una scena bidimensionale in pixel art, nella quale è possibile controllare Kirby e attraversare un ponte, mentre la camera segue il personaggio e gli elementi dello sfondo si muovono con differenti fattori di parallasse.

La demo non costituisce un gioco completo, ma un'applicazione dimostrativa pensata principalmente per mettere alla prova il Scene Graph, il sistema di animazione e la pipeline di rendering.

## Controlli

Nella versione attuale sono disponibili i seguenti comandi:

- **A** — Movimento verso sinistra.
- **D** — Movimento verso destra.

Il movimento è limitato ai confini del livello.

Quando Kirby si muove viene riprodotta l'animazione di camminata. Quando si ferma viene utilizzato il nono fotogramma della stessa animazione come posa di *idle*.

Il personaggio viene inoltre ribaltato orizzontalmente in base alla direzione di movimento.

Il controller supporta internamente anche altre azioni, come il salto, ma queste sono disabilitate nella configurazione attuale della demo.

## Ambiente di gioco

La scena è composta da diversi elementi grafici organizzati attraverso il Scene Graph.

- **Ponte:** costituisce il piano sul quale si muove Kirby ed è realizzato ripetendo più volte la stessa texture.
- **Montagne:** formano uno dei livelli dello sfondo e si spostano attraverso un effetto di parallasse.
- **Luna:** è rappresentata su un layer dedicato, al quale viene applicato un effetto bloom.
- **Cielo:** utilizza un'animazione ciclica ottenuta da uno Sprite Atlas e un effetto bloom separato.

Gli elementi dello sfondo sono stati realizzati attraverso il workflow di modellazione 3D e rendering pixel art sviluppato in Blender, descritto nella pagina dedicata alla creazione degli asset.

## Funzionalità del framework dimostrate

### Scene Graph e componenti

Gli elementi della scena sono organizzati attraverso nodi gerarchici.

I comportamenti vengono associati agli oggetti tramite componenti, evitando di inserire tutta la logica di gioco direttamente nelle classi grafiche.

### Animazioni

Kirby e il cielo utilizzano `SpriteAnimator` e `SpriteAnimation` per gestire la riproduzione dei fotogrammi.

Il sistema permette di utilizzare animazioni cicliche e di modificare dinamicamente la regione della texture visualizzata.

### Camera e parallasse

La camera segue Kirby durante il movimento orizzontale, rispettando i limiti del livello.

Gli elementi dello sfondo utilizzano differenti fattori di parallasse per simulare la profondità della scena.

### Rendering e post-processing

La demo utilizza la Scriptable Rendering Pipeline per disegnare e comporre i diversi layer.

Il rendering avviene su render target separati, con risoluzioni logiche differenti:

- **320 × 180:** rendering di Kirby.
- **640 × 360:** rendering degli elementi dell'ambiente.

Il bloom viene applicato selettivamente al cielo e alla luna attraverso `JavaFXNativeBloomPass`, prima della composizione finale.

Questa configurazione permette di gestire gli effetti grafici senza applicarli necessariamente all'intera scena.

## Stato attuale e limitazioni

La demo rappresenta una dimostrazione tecnica delle funzionalità grafiche del framework.

Attualmente non sono presenti obiettivi di gioco, nemici, combattimenti o sistemi di progressione. Non è inoltre implementato un sistema centralizzato di fisica e collisioni.

Il movimento di Kirby viene gestito direttamente dal controller, utilizzando limiti predefiniti per impedirgli di uscire dall'area percorribile.

La scelta di realizzare una demo relativamente semplice ha permesso di concentrare lo sviluppo sulla qualità della rappresentazione grafica, sull'organizzazione del framework e sull'integrazione dei diversi sottosistemi.

