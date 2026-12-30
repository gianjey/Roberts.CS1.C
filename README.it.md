# Roberts.CS1.C

[English](README.md) | **Italiano**

## Informazioni su questo repository

<img src="images/cover.jpg" alt="Copertina di The Art and Science of C di Eric S. Roberts" width="200" align="right">

Questo è un fork di [xuehao/Roberts.CS1.C](https://github.com/xuehao/Roberts.CS1.C). Raccoglie la libreria `cslib` che Eric Roberts ha scritto per i suoi libri di testo *The Art and Science of C: A Library-Based Approach* e *Programming Abstractions in C: A Second Course in Computer Science*, in modo da poterla compilare con `gcc` e `make` come libreria statica, `libcs.a`. I sorgenti della libreria sono di Eric Roberts (le intestazioni dei file sono datate 1994); i makefile, la struttura del repository e il README originale, scritto in inglese e cinese, sono di xuehao (dicembre 2019). Il repository contiene un file `LICENSE` con la GPL-3.0.

Cosa contiene il repository:

- `cslib/`: la libreria, 6 file `.c` e 7 header, con il `Makefile` che compila `libcs.a` e la raccoglie, insieme agli header, in una cartella `root` (`root/lib` e `root/include/cs`).
  - `genlib`: definizioni di base (`bool`, `string`, allocazione di memoria, segnalazione degli errori).
  - `simpio`: lettura semplificata dell'input.
  - `strlib`: stringhe come tipo astratto.
  - `random`: numeri pseudocasuali.
  - `graphics`: disegno di linee e archi. Questa implementazione non apre una finestra: scrive un file PostScript di nome `graphics.ps`.
  - `exception`: un meccanismo di gestione delle eccezioni per il C.
  - `gcalloc.h`: un'interfaccia stub per un allocatore con garbage collection, che non fa parte della libreria.
- `test-cslib/`: `house.c`, un programma che disegna una casetta con la libreria grafica, e un `Makefile` con le opzioni di compilatore e linker necessarie per usare la libreria installata.
- `archive.zip` (249 file): la distribuzione originale della libreria, versione 3.1 secondo il suo file `VERSION`. Contiene le implementazioni per le varie piattaforme (`standard`, `simplified`, `unix-xwindows`, `mac-think-c`, `pc-borland`, `pc-turbo`), una cartella `documents` con 8 file di testo e una cartella `programs` con 90 programmi di esempio `.c` per i capitoli da 2 a 17 di *The Art and Science of C*. I file in `cslib/` hanno gli stessi nomi di quelli della sua cartella `standard`.

I passaggi per compilare e usare la libreria sono nel README originale.

Verifica di compilazione (29 dicembre 2026, MinGW gcc 15.2 e `mingw32-make` su Windows, eseguiti da una shell POSIX). Il `Makefile` originale di `cslib` falliva con un semplice `make`: gcc 15 usa per impostazione predefinita lo standard C23, in cui `bool` è una parola chiave, e `genlib.h` definisce un proprio tipo `bool`. In questo fork il `Makefile` ora passa `-std=gnu11`, e `make` produce `libcs.a` e la cartella `root`; `house.c` poi compila con il `Makefile` di `test-cslib` e, eseguito, scrive `graphics.ps`. I 90 programmi di esempio in `archive.zip` superano un controllo di sintassi (`gcc -std=gnu89 -fsyntax-only`) con gli header di `cslib`; non sono stati collegati né eseguiti, e le altre implementazioni contenute nell'archivio non sono state compilate. Nessun altro file è stato modificato.

Il 30 dicembre 2026 la libreria è stata ricompilata con gli stessi strumenti e con essa sono stati eseguiti tre programmi: `house.c` di `test-cslib` e due dei programmi di esempio di `archive.zip`, `calendar.c` (capitolo 5) e `piglatin.c` con il suo `scanner.c` (capitolo 10), compilati con `gcc -std=gnu89` e collegati con `libcs.a`.

| | |
|---|---|
| <img src="images/make-cslib.png" alt="Output di make nella cartella cslib: i sei sorgenti vengono compilati, libcs.a viene creata e spostata in root/lib" width="460"><br>`make` in `cslib`: produce `libcs.a` e la cartella `root` | <img src="images/house.png" alt="Disegno al tratto di una casa con una porta e quattro finestre" width="300"><br>Il disegno prodotto da `test-cslib/house.c`, convertito in immagine dal file `graphics.ps` che il programma scrive |
| <img src="images/example-programs.png" alt="Output su console di calendar.c, che stampa il calendario di un anno, e di piglatin.c, che traduce una riga in Pig Latin" width="330"><br>Due programmi di esempio dell'archivio che usano `simpio`, `strlib` e `genlib`: `calendar.c` e `piglatin.c` (il calendario è tagliato dopo febbraio) | |

La copertina è una piccola riproduzione, mostrata solo per identificare il libro; appartiene al suo editore e non è coperta dalla licenza di questo repository.

Il README originale, in inglese e cinese, si trova in [README.md](README.md), dopo la sezione in inglese che corrisponde a questa.
