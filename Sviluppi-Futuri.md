# Sviluppi Futuri

Il framework è stato progettato con l'obiettivo di consentire l'integrazione di nuove funzionalità senza richiedere modifiche sostanziali all'architettura esistente.

Durante questa prima fase di sviluppo, l'attenzione si è concentrata principalmente sul sistema di rendering, sulla gestione della scena e sugli strumenti necessari alla realizzazione di ambienti in pixel art.

Questa scelta deriva anche da un interesse personale per la grafica computerizzata, la modellazione 3D con Blender e il background design.

Le principali estensioni previste sono le seguenti.

## Sistema di materiali

Una prima implementazione sperimentale del sistema di materiali è stata sviluppata e conservata nel branch `feature/materials`.

L'obiettivo è consentire agli sprite di utilizzare materiali differenti, introducendo proprietà come normal map, emissive map e modalità di blending.

### Integrazione con Blender

Un possibile sviluppo consiste nell'integrare il sistema di materiali con il workflow di creazione degli asset in Blender.

Attraverso il Compositor è possibile esportare, oltre alla texture principale, anche le informazioni relative alle normali delle superfici. Queste potrebbero essere utilizzate dal framework per ricostruire l'orientamento delle superfici degli sprite e calcolare la loro risposta all'illuminazione.

In particolare, l'obiettivo sarebbe realizzare un sistema di **cel shading in tempo reale**, quantizzando l'intensità dell'illuminazione in un numero limitato di livelli.

Questo permetterebbe di modificare dinamicamente le luci della scena, mantenendo un'estetica coerente con quella degli asset pixel art prodotti in Blender.

L'integrazione richiederebbe inoltre una gestione coerente dello spazio di riferimento delle normali tra Blender e il framework.

## Sistema di illuminazione

Un'altra estensione prevista è l'introduzione di un sistema di illuminazione che supporti più sorgenti luminose all'interno della scena.

Il sistema dovrebbe permettere di gestire differenti tipologie di luci e di calcolare la loro interazione con i materiali degli sprite.

L'implementazione potrebbe sfruttare la Scriptable Rendering Pipeline per introdurre pass dedicate all'elaborazione dell'illuminazione, mantenendo separata la logica delle luci dal disegno degli oggetti.

In combinazione con le normal map esportate da Blender, questo sistema permetterebbe di ottenere ombre e variazioni luminose stilizzate senza dover generare nuove texture per ogni condizione di illuminazione.

## Gestione centralizzata della fisica e delle collisioni

Attualmente il framework non dispone di un sistema centralizzato per la gestione delle collisioni.

Una possibile estensione consiste nell'introduzione di un sottosistema dedicato, responsabile del rilevamento delle collisioni e dell'aggiornamento degli oggetti fisici.

Una prima implementazione potrebbe utilizzare collider rettangolari e algoritmi di intersezione AABB, per poi essere estesa a forme e comportamenti più complessi.

L'obiettivo è evitare che ogni oggetto debba gestire autonomamente le interazioni fisiche, centralizzando tali operazioni in un sistema riutilizzabile.

## Supporto per backend alternativi

Il framework utilizza attualmente JavaFX come backend grafico.

La separazione tra il core e le implementazioni specifiche della libreria permette di prevedere l'integrazione di backend alternativi.

Un possibile sviluppo futuro consiste quindi nell'implementazione delle interfacce di rendering, gestione delle texture, input e finestra attraverso altre librerie o piattaforme.

Questo consentirebbe di riutilizzare una parte significativa della logica del framework su dispositivi differenti, pur richiedendo adattamenti per le caratteristiche specifiche di ciascuna piattaforma.

## Considerazioni finali

Le funzionalità descritte rappresentano possibili estensioni dell'architettura attuale, non caratteristiche già disponibili nella versione consegnata.

La priorità dello sviluppo è stata realizzare una base modulare, con particolare attenzione al rendering 2D e alla rappresentazione grafica degli ambienti.

Una direzione di sviluppo particolarmente interessante è l'integrazione tra gli strumenti procedurali realizzati in Blender e il sistema di rendering del framework, con l'obiettivo di combinare la flessibilità della modellazione 3D con un'illuminazione dinamica e stilizzata in pixel art.