# Plancia

**Web app personale per simulare partite di Warhammer 40.000 su un tavolo 3D, contro un avversario automatico.**

Stato: funziona in locale, in sviluppo · Anno: 2026 · Il codice è privato: questa pagina racconta il progetto.

> Progetto personale e non ufficiale, non affiliato a Games Workshop né approvato da Games Workshop. Warhammer 40.000 e i nomi di unità e fazioni appartengono ai rispettivi titolari.

<img src="../img/plancia-schieramento.jpg" width="800" alt="Tavolo 3D durante lo schieramento, con le due zone di partenza">

*Lo schieramento sul tavolo 3D.*

## Il problema
Provare una lista o una strategia richiede un tavolo, un avversario e diverse ore. Plancia permette di fare pratica da soli e di confrontare le scelte prima della partita vera.

## Cosa fa
- **Liste:** import da testo libero, editor e controllo dei punti.
- **Partite simulate:** turni, movimento, tiro, mischia e missioni, contro un avversario automatico.
- **Tavolo in 3D e in 2D:** anteprima delle mosse, misure e linea di vista con muri e miniature.
- **Simulazioni in serie** per confrontare i risultati.
- **Strategia da una foto:** l'AI riconosce le unità sul tavolo e propone un piano con le frecce; il codice misura e corregge gli ordini.

<img src="../img/plancia-mischia.jpg" width="800" alt="Fase di combattimento con le sagome che mostrano dove finirebbe l'unità">

*Prima di confermare una mossa, le sagome azzurre mostrano dove finirebbe l'unità.*

## Come è fatta
| Parte | Tecnologie |
|---|---|
| Interfaccia | React, TypeScript, Vite |
| Motore di gioco | TypeScript, separato dalla grafica |
| Tavolo | Three.js per il 3D, SVG per il 2D |
| AI sulle immagini | Gemini |
| Test | Vitest |

## Le scelte principali
1. **Le regole stanno nel codice, non nell'AI.** Dadi, distanze e linea di vista li calcola il motore di gioco.
2. **L'AI propone, il codice misura.** Un piano ricavato da una foto può essere impreciso: le distanze vengono controllate e gli ordini corretti.
3. **Vedere prima di decidere.** Ogni mossa ha un'anteprima sul tavolo.

**Cosa manca:** alcune abilità speciali non sono ancora automatiche.

## Il mio ruolo
Ho ideato, progettato e sviluppato l'app, usando agenti AI (Claude Code) per scrivere e rivedere il codice. Requisiti, scelte e prove di gioco sono miei.

---
[← Torna al profilo](https://github.com/Micene22) · Modelli 3D: [Mint.gg](https://mint.gg), [Poly Haven](https://polyhaven.com), Grab3D
