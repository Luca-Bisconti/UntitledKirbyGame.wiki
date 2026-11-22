### Framework

Il framework è stato progettato per lo sviluppo di giochi 2D, con particolare attenzione alla pixel art, alla modularità e alla separazione delle responsabilità.

L'architettura si basa su un Scene Graph gerarchico, un sistema di componenti e una Scriptable Rendering Pipeline (SRP) configurabile.

## Composite

Il pattern Composite costituisce la base dello Scene Graph.

La classe Node gestisce una gerarchia di nodi attraverso una relazione padre-figlio. Ogni nodo può contenere altri nodi, permettendo di rappresentare oggetti complessi come composizioni di elementi più semplici.

Le trasformazioni locali vengono combinate con quelle degli antenati mediante Transform2D.compose(), producendo la trasformazione globale.

Node impedisce inoltre la creazione di cicli nella gerarchia e non permette a un nodo di appartenere contemporaneamente a più genitori.

Scene mantiene un riferimento al nodo radice e coordina l'elaborazione della gerarchia.