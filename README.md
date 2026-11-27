# Space Game

Piccolo gioco arcade 2D sviluppato in Java con Swing. Guida l'astronave evitando gli ostacoli che scendono dall'alto e cerca di resistere il più a lungo possibile.

## Funzionalità

- Movimento del giocatore verso sinistra e destra.
- Discesa automatica del giocatore e degli ostacoli.
- Ostacoli generati casualmente.
- Punteggio che aumenta durante la partita.
- Schermata di Game Over in caso di collisione.

## Requisiti

- Java Development Kit (JDK) 17 o successivo.
- Una schermata grafica: il gioco usa Java Swing e non è pensato per ambienti senza interfaccia grafica.

## Avvio con Eclipse

1. Clona o scarica questo repository.
2. In Eclipse scegli **File → Import → Existing Projects into Workspace** e seleziona la cartella del progetto.
3. Verifica che il progetto usi JDK 17.
4. Apri `src/Main/Main.java` e scegli **Run As → Java Application**.

## Avvio da terminale

Dalla cartella principale del repository, compila le classi e copia le immagini richieste nel percorso delle risorse:

```bash
mkdir -p bin
javac -d bin -sourcepath src src/Main/Main.java
mkdir -p bin/view
cp src/view/*.png bin/view/
java -cp bin Main.Main
```

Su Windows PowerShell, per copiare le risorse usa:

```powershell
New-Item -ItemType Directory -Force bin, bin/view | Out-Null
javac -d bin -sourcepath src src/Main/Main.java
Copy-Item src/view/*.png bin/view/
java -cp bin Main.Main
```

## Controlli

- **Freccia sinistra**: sposta il giocatore a sinistra.
- **Freccia destra**: sposta il giocatore a destra.

Il giocatore avanza automaticamente verso il basso; la partita termina quando collide con un ostacolo.

## Struttura del progetto

```text
src/
├── Main/Main.java              # Avvio e ciclo di aggiornamento
├── Model/SpaceModel.java       # Ostacoli e logica del modello
├── control/                    # Input e schermata Game Over
└── view/                       # Finestra, pannello e immagini
```

La documentazione Java generata è disponibile nella cartella `doc/`, se inclusa nel repository.

## Autori

- Alberto Zanatta
- Giovanni Bergamo
- Massimo Candoni
