# ATS Breaker

**App desktop per Windows che aiuta chi cerca lavoro a trovare offerte, valutarle, adattare il CV e seguire le candidature.**

Stato: in sviluppo attivo · Anno: 2026 · Il codice è privato: questa pagina racconta il progetto.

**[Scarica ATS Breaker per Windows](https://micene22.github.io/ats-breaker/)** · versione di prova gratuita, con [licenza d'uso](https://micene22.github.io/ats-breaker/LICENZA.txt).

<img src="../img/ats-ufficio.png" width="800" alt="L'ufficio 3D di ATS Breaker: ogni agente ha la sua postazione">

*L'interfaccia è un ufficio in 3D: ogni agente ha una postazione e un compito.*

## Il problema
Chi cerca lavoro ripete ogni giorno le stesse cose: legge annunci su più siti, capisce quali sono adatti, riscrive il CV e cerca di ricordare a chi ha già scritto. ATS Breaker raccoglie questi passaggi in un'app sola e lascia le decisioni alla persona.

## Cosa fa
- **Cerca le offerte** su più siti, con filtri per città, modalità di lavoro e RAL.
- **Le valuta** con un voto di compatibilità e una spiegazione. Il voto si può cambiare.
- **Prepara un CV su misura** in PDF, partendo da quello della persona, con controlli contro le informazioni inventate.
- **Tiene l'archivio** delle candidature.
- **Mostra i ruoli più richiesti** e li confronta con il profilo.

<img src="../img/ats-offerte.png" width="800" alt="Elenco di offerte con voto di compatibilità e pulsanti per approvarle o scartarle">

*Le offerte con il voto e il motivo: la persona approva, scarta o cambia il voto.*

<img src="../img/ats-cv.png" width="800" alt="CV su misura accanto al riassunto dell'annuncio">

*Il CV su misura accanto all'annuncio, da controllare prima di usarlo.*

Le schermate sono dell'app, con persone, aziende e offerte inventate.

## Come è fatta
| Parte | Tecnologie |
|---|---|
| Backend locale | Python, FastAPI, SQLAlchemy, SQLite |
| Interfaccia | React, TypeScript, Vite, Three.js / React Three Fiber |
| Browser e strumenti AI | Playwright, MCP |
| Test | pytest |

## Le scelte principali
1. **La persona decide.** L'app propone offerte e CV, ma l'invio della candidatura resta alla persona.
2. **Niente di inventato.** Il CV su misura parte dai fatti già presenti nel CV originale.
3. **I dati restano vicini alla persona.** L'app gira sul suo computer, dove tiene anche l'archivio delle candidature.
4. **Un ufficio invece di un pannello.** Dare a ogni agente un posto e un nome rende più chiaro chi sta facendo cosa.

## Il mio ruolo
Ho ideato, progettato e sviluppato l'app, usando agenti AI (Claude Code) per scrivere e rivedere il codice. Requisiti, scelte di prodotto, UX e prove sul campo sono miei.

---
[← Torna al profilo](https://github.com/Micene22) · Per una demo: [LinkedIn](https://www.linkedin.com/in/paolo-caldovino) · Modelli 3D: [Kenney](https://kenney.nl) (CC0)
