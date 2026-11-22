# Creazione degli Asset

## Workflow di sviluppo

Le texture degli elementi di background della demo sono state realizzate attraverso un workflow basato sulla modellazione 3D in **Blender** e sul successivo rendering a bassa risoluzione, per ottenere un'estetica pixel art.

Questo approccio permette di sfruttare gli strumenti di modellazione, illuminazione e generazione procedurale del software, mantenendo il controllo sulla resa finale degli asset.

Per rendere il processo più efficiente sono stati sviluppati alcuni strumenti personalizzati attraverso il Compositor e i Geometry Nodes.

## Compositor personalizzato

### Problema

Un limite del normale workflow consiste nella difficoltà di valutare la resa pixel art durante la modellazione.

Utilizzando il Realtime Compositor con un semplice ridimensionamento dell'immagine, la dimensione apparente dei pixel varia quando si modifica lo zoom della viewport.

Viceversa, lavorare esclusivamente attraverso una camera a risoluzione fissa permette di controllare correttamente il risultato, ma limita la libertà di navigazione durante la modellazione.

### Soluzione

È stato sviluppato un sistema di compositing personalizzato basato sul **Realtime Compositor**, introdotto in Blender 3.5.

Il sistema permette di visualizzare l'asset con un effetto pixel art direttamente nella viewport, mantenendo stabile la dimensione apparente dei pixel durante la navigazione.

Questo consente di modellare, ruotare e osservare gli oggetti da diverse angolazioni senza dover eseguire continuamente rendering di prova.

### Funzionamento

Il sistema utilizza due camere con responsabilità differenti:

- **Reference Camera:** definisce una distanza di riferimento, utilizzata per determinare inizialmente la dimensione dei pixel.
- **Render/Model Camera:** permette di navigare liberamente nella scena e di renderizzare gli asset mantenendo coerente la risoluzione apparente dei pixel.

Il compositor utilizza i parametri di riferimento per compensare le variazioni introdotte dal movimento della camera di lavoro.

In questo modo il risultato pixel art può essere osservato direttamente durante la modellazione, senza rinunciare alla normale libertà di navigazione della viewport.

## Sistemi procedurali con Geometry Nodes

I Geometry Nodes sono stati utilizzati per realizzare strumenti procedurali difficilmente ottenibili attraverso il solo Modifier Stack tradizionale.

### Generazione procedurale delle stelle

Il sistema genera una distribuzione di stelle attraverso il posizionamento casuale di punti su una superficie.

La distribuzione viene successivamente filtrata utilizzando una Noise Texture, combinata con una soglia regolabile (*bias*).

Questo permette di ottenere regioni con concentrazioni differenti di stelle, evitando una distribuzione puramente uniforme e producendo raggruppamenti visivamente più naturali.

### Edge Wear procedurale

È stato sviluppato un sistema per generare irregolarità e segni di usura lungo i bordi delle mesh, senza dover intervenire manualmente sulla geometria.

Il funzionamento prevede:

1. Creazione di una copia della mesh originale.
2. Suddivisione della superficie per aumentarne il dettaglio geometrico.
3. Applicazione di un displacement controllato da una Noise Texture.
4. Utilizzo di un'operazione booleana per modificare la geometria originale.

Il sistema risulta particolarmente utile per gli asset pixel art, dove le variazioni della silhouette rimangono riconoscibili anche a basse risoluzioni, mentre i dettagli superficiali più piccoli tendono a scomparire.

## Tecniche di Shading

Per velocizzare la realizzazione degli asset è stato adottato un sistema di shading condiviso, basato principalmente sul controllo dell'illuminazione anziché sull'utilizzo di numerosi materiali specifici.

### Illuminazione e controllo del colore

La maggior parte degli oggetti utilizza superfici bianche illuminate da una luce direzionale colorata.

Questa soluzione permette di controllare rapidamente la colorazione e le ombre degli asset attraverso un unico elemento della scena, riducendo il lavoro necessario per configurare i singoli materiali.

L'approccio consente inoltre di concentrarsi maggiormente sulla modellazione e sulla composizione, senza richiedere una gestione particolarmente complessa dei materiali.

### Quantizzazione delle normali

Un materiale condiviso utilizza la quantizzazione delle normali delle superfici per ottenere transizioni di illuminazione più nette e stilizzate.

La quantizzazione riduce le variazioni continue dell'orientamento delle normali, producendo una resa dell'illuminazione più semplificata, coerente con l'estetica pixel art.

Materiali più complessi vengono utilizzati soltanto per gli elementi che richiedono caratteristiche visive specifiche.