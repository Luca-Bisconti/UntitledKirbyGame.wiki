# Guida all'utilizzo del Framework

## Introduzione

Il framework permette di sviluppare giochi 2D in Java, organizzando gli oggetti attraverso un Scene Graph e definendone il comportamento tramite componenti.

Il rendering è gestito separatamente dalla logica di gioco, attraverso una pipeline configurabile. Questo permette di utilizzare più layer, risoluzioni differenti ed effetti di post-processing senza modificare il funzionamento degli oggetti della scena.

Questa guida mostra come creare una scena, aggiungere elementi grafici, gestire l'input e utilizzare le principali funzionalità del framework.

## 1. Avviare il progetto

Per compilare ed eseguire il progetto è necessario utilizzare il Gradle Wrapper incluso nella repository.

Dalla directory principale:

```bash
./gradlew build
./gradlew run
```

Il primo comando compila il progetto ed esegue i test configurati, mentre il secondo avvia la demo attraverso JavaFX.

La classe `JavaFXLauncher` si occupa dell'inizializzazione della finestra, dell'input e del ciclo di gioco.

La scena utilizzata dalla demo viene invece costruita da `DemoSceneFactory`.

Per sviluppare una scena personalizzata è possibile modificare questa factory oppure crearne una nuova.

## 2. Creare una scena

Ogni scena è rappresentata dalla classe `Scene`, che richiede un nodo radice e una camera.

```java
Node root = new Node("Root") {};

Camera camera = new Camera(
    "MainCamera",
    320,
    180
);

Scene scene = new Scene(root, camera, true);
```

`Node` è la classe fondamentale del Scene Graph. Può contenere altri nodi e componenti, permettendo di organizzare gli oggetti in una struttura gerarchica.

La camera definisce l'area visibile del mondo. Nell'esempio utilizziamo una risoluzione logica di 320×180, particolarmente adatta alla pixel art.

Per impostazione predefinita, la camera utilizza un ancoraggio centrale. È possibile modificarlo:

```java
camera.setAnchor(0, 0);
```

In questo modo la posizione della camera corrisponde all'angolo superiore sinistro dell'area visualizzata.

## 3. Caricare una texture e creare uno sprite

Le risorse grafiche vengono gestite attraverso `TextureStore`, che si occupa di caricare e conservare le texture.

Utilizzando il backend JavaFX:

```java
TextureStore textures = new TextureStore(
    new JavaFXTextureLoader()
);

String path = "/assets/environment/moon.png";

textures.load(path);

Texture texture = textures.get(path);
```

Le immagini devono essere collocate all'interno di `src/main/resources`, rispettando il percorso utilizzato nel codice.

Una volta caricata la texture, possiamo creare uno sprite:

```java
TextureRegion region = new TextureRegion(texture);

Sprite moon = new Sprite("Moon")
    .setRegion(region);

moon.setLocal(
    moon.getLocal().withPosition(100, 50)
);

root.addChild(moon);
```

`TextureRegion` rappresenta una porzione di una texture. Se non vengono specificati dei limiti, viene utilizzata l'intera immagine.

Lo sprite viene quindi posizionato nel mondo e aggiunto al nodo radice della scena.

### Origine delle texture

La posizione di uno sprite dipende anche dalla sua origine, definita attraverso `TextureRegion`.

Per esempio:

```java
region.setOrigin(32, 32);
```

Per una texture di 64×64 pixel, questo imposta l'origine al centro dell'immagine.

La scelta di mantenere l'origine nella `TextureRegion`, anziché nella trasformazione, permette di riutilizzare la stessa geometria di trasformazione per immagini con punti di riferimento differenti.

## 4. Trasformazioni e gerarchia

Ogni nodo possiede una trasformazione locale, rappresentata da `Transform2D`.

La trasformazione comprende posizione, rotazione e scala uniforme.

```java
sprite.setLocal(
    sprite.getLocal()
        .withPosition(120, 80)
        .withRotation((float) Math.PI / 4)
        .withScale(2f)
);
```

`Transform2D` è immutabile: i metodi `withPosition()`, `withRotation()` e `withScale()` restituiscono una nuova trasformazione.

Per questo motivo è necessario assegnare il risultato al nodo tramite `setLocal()`.

### Trasformazioni gerarchiche

I nodi possono essere raggruppati sotto un genitore:

```java
Node group = new Node("Group") {};

group.addChild(sprite);
root.addChild(group);
```

Spostando, ruotando o scalando `group`, anche lo sprite figlio erediterà la trasformazione.

È possibile ottenere:

- `getLocal()`: trasformazione relativa al genitore.
- `getWorld()`: trasformazione globale, risultante dalla composizione delle trasformazioni della gerarchia.

Questo meccanismo è utile per costruire oggetti composti da più elementi senza doverne aggiornare singolarmente le posizioni.

## 5. Aggiungere comportamenti tramite componenti

Il framework permette di associare comportamenti ai nodi utilizzando i componenti.

Un componente che deve essere aggiornato a ogni frame può implementare `Updatable`.

Ad esempio, il seguente componente sposta continuamente un nodo verso destra:

```java
public class MovementComponent implements Updatable {

    private final Node node;

    public MovementComponent(Node node) {
        this.node = node;
    }

    @Override
    public void update(double dt) {
        float movement = (float) (50 * dt);

        node.setLocal(
            node.getLocal().translate(movement, 0)
        );
    }
}
```

Per associarlo a uno sprite:

```java
sprite.addComponent(new MovementComponent(sprite));
```

Il parametro `dt` rappresenta il tempo trascorso dall'aggiornamento precedente, espresso in secondi.

Utilizzarlo permette di definire la velocità in unità al secondo, evitando che il movimento dipenda direttamente dal numero di frame renderizzati.

I componenti vengono aggiornati automaticamente durante l'aggiornamento della scena.

## 6. Gestire l'input

Il sistema di input utilizza azioni astratte, definite nell'enumerazione `Action`.

L'implementazione JavaFX associa queste azioni ai tasti della tastiera attraverso `JavaFXInputAdapter`.

Per leggere lo stato dell'input, un componente può implementare `InputHandler`:

```java
public class MovementInput implements InputHandler {

    @Override
    public void handleInput(InputState input) {

        if (input.isDown(Action.RIGHT)) {
            // Il tasto associato a RIGHT è premuto
        }

        if (input.isPressed(Action.JUMP)) {
            // Il tasto associato a JUMP
            // è stato appena premuto
        }
    }
}
```

Il framework distingue tre condizioni:

- `isDown()`: l'azione è attualmente premuta.
- `isPressed()`: l'azione è stata appena premuta.
- `isReleased()`: l'azione è stata appena rilasciata.

Questa distinzione è particolarmente utile per gestire azioni continue, come il movimento, e azioni istantanee, come il salto.

Per realizzare un controller è possibile implementare contemporaneamente `InputHandler` e `Updatable`, utilizzando il primo per leggere i comandi e il secondo per aggiornare il movimento.

Un esempio completo è disponibile in `PlayerController`, utilizzato per il controllo di Kirby nella demo.

## 7. Animare uno sprite

Il framework supporta animazioni basate su Sprite Atlas.

Uno `SpriteAtlas` permette di suddividere una texture in celle e ottenere i singoli fotogrammi attraverso un indice.

```java
SpriteAtlas atlas = new SpriteAtlas(
    texture,
    26,
    23,
    13,
    23
);
```

I parametri indicano rispettivamente la texture, la larghezza e l'altezza delle celle e le coordinate dell'origine.

Una volta creato l'atlas, è possibile costruire un'animazione:

```java
List<TextureRegion> frames = new ArrayList<>();

for (int i = 0; i < 10; i++) {
    frames.add(atlas.frame(i));
}

SpriteAnimation walk = new SpriteAnimation(
    frames,
    0.12,
    true
);
```

Il secondo parametro rappresenta la durata di ciascun fotogramma in secondi; il terzo indica se l'animazione deve ripetersi.

Per riprodurla si utilizza `SpriteAnimator`:

```java
SpriteAnimator animator = new SpriteAnimator(sprite);

sprite.addComponent(animator);

animator.play(walk);
```

L'animator aggiorna automaticamente la regione dello sprite durante il ciclo di gioco.

Sono disponibili anche i metodi `pause()` e `resume()`, oltre alla possibilità di ribaltare orizzontalmente i fotogrammi attraverso `setFlippedHorizontally()`.

## 8. Camera e parallasse

La camera può essere spostata come un normale nodo, modificandone la trasformazione.

Per seguire automaticamente un oggetto è disponibile `CameraFollowComponent`.

```java
CameraFollowComponent follow =
    new CameraFollowComponent(
        camera,
        sprite,
        -160,
        0,
        1000
    );

root.addComponent(follow);
```

In questo esempio, la camera segue lo sprite lungo l'asse orizzontale, rispettando i limiti del livello indicati.

Il componente utilizza la fase di post-update, in modo da aggiornare la camera dopo il movimento degli oggetti.

### Parallasse

Per ottenere un effetto di profondità è disponibile `ParallaxComponent`.

```java
ParallaxComponent parallax =
    new ParallaxComponent(
        background,
        camera,
        0.2f
    );

background.addComponent(parallax);
follow.addParallax(parallax);
```

Il fattore determina la velocità apparente dello sfondo rispetto alla camera.

Valori bassi permettono di simulare elementi lontani, mentre valori più vicini a 1 producono uno spostamento relativo maggiore rispetto allo schermo.

Il componente viene registrato nel sistema di camera follow, che ne coordina l'aggiornamento dopo il movimento della camera.

## 9. Configurare il rendering

Il sistema di rendering separa la raccolta degli oggetti dalla loro rappresentazione grafica.

`DrawCollector` attraversa automaticamente il Scene Graph e produce le `DrawCall` degli elementi visibili.

Le draw call vengono ordinate per `layer` e `zIndex` e successivamente elaborate dal `Renderer`.

### Layer e Render Target

Gli sprite possono essere assegnati a layer differenti:

```java
background.setLayer(-1);
sprite.setLayer(0);
foreground.setLayer(1);
```

Ogni layer utilizzato deve avere un render target configurato nel renderer.

I render target rappresentano superfici sulle quali disegnare gli elementi prima della composizione finale.

```java
RenderTarget backgroundTarget =
    new JavaFXRenderTarget(640, 360);

RenderTarget gameTarget =
    new JavaFXRenderTarget(320, 180);
```

La possibilità di utilizzare risoluzioni differenti permette di scegliere il livello di dettaglio appropriato per ogni elemento.

Nell'implementazione attuale, i render target utilizzati nella configurazione a layer devono rispettare il rapporto d'aspetto 16:9.

### Scriptable Rendering Pipeline

La pipeline viene configurata attraverso una lista di `PassBinding`.

Ogni binding collega una `RenderPass` a un target di input e a uno di output.

Ad esempio:

```java
new PassBinding(
    new Compositor(),
    gameTarget,
    screen,
    true
);
```

`Compositor` copia e adatta il contenuto del target di input a quello di output.

Il parametro `clearOutput` indica se il target di destinazione debba essere cancellato prima dell'esecuzione della pass.

È possibile combinare più pass per applicare effetti a determinati layer prima della composizione finale.

La demo mostra un esempio più articolato, in cui cielo e luna vengono elaborati mediante `JavaFXNativeBloomPass`.

La configurazione completa è disponibile in `DemoSceneFactory`.

## 10. Il Game Loop

Una volta costruita la scena e configurato il renderer, l'esecuzione viene gestita da `GameLoop`.

```java
GameLoop gameLoop = new GameLoop(
    renderer,
    scene,
    input
);
```

Il launcher JavaFX richiama:

```java
gameLoop.update(now);
```

a ogni aggiornamento di `AnimationTimer`.

Il ciclo si occupa automaticamente di elaborare l'input, aggiornare i nodi e i componenti, raccogliere gli oggetti visibili ed eseguire il rendering.

Per aggiungere un nuovo oggetto di gioco non è quindi necessario modificare il Game Loop: è sufficiente inserirlo nella scena e, se necessario, associargli dei componenti.

## 11. Estendere il framework

Il framework è stato progettato per consentire l'aggiunta di funzionalità senza dover modificare necessariamente i sottosistemi esistenti.

Le principali possibilità di estensione comprendono:

- **Nuovi comportamenti:** implementando componenti personalizzati.
- **Nuovi elementi grafici:** creando nodi che implementano `Drawable`.
- **Nuovi effetti:** implementando l'interfaccia `RenderPass`.
- **Nuovi backend:** fornendo implementazioni delle astrazioni grafiche, delle texture e della finestra.
- **Nuove scene:** costruendo gerarchie indipendenti attraverso `Scene` e `Node`.

Il framework non fornisce attualmente un sistema generale di persistenza pronto all'uso. Eventuali meccanismi di salvataggio e caricamento devono essere sviluppati e integrati nell'applicazione.