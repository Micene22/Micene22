<img src="../img/plvs-logo.png" width="80" alt="Logo di PLVS VLTRA: una colonna che si legge anche come manubrio">

# PLVS VLTRA

**App web e Android di allenamento e alimentazione con AI, con un gestionale per personal trainer e nutrizionisti.**

Stato: beta su invito, circa 40 utenti, non ancora sugli store · Anno: 2026 · Il codice è privato: questa pagina racconta il progetto.

## L'app per chi si allena
| Oggi | Obiettivo di oggi |
|:---:|:---:|
| <img src="../img/plvs-oggi.png" width="300" alt="Schermata Oggi: prossima seduta, settimana e prossimo pasto"> | <img src="../img/plvs-obiettivo.png" width="300" alt="Esercizio con l'obiettivo del giorno in grande e il massimale stimato in piccolo"> |
| La prossima seduta, la settimana e il prossimo pasto | Quanto sollevare, senza confonderlo con il massimale stimato |

| Fine seduta | Dieta del giorno |
|:---:|:---:|
| <img src="../img/plvs-fine-seduta.png" width="300" alt="Fine seduta: kg sollevati, confronto e nuovo record"> | <img src="../img/plvs-dieta.png" width="300" alt="Dieta del giorno: calorie, macronutrienti e pasti"> |
| Kg sollevati, confronto con le volte precedenti e record | Calorie, macro e pasti da spuntare |

## Il gestionale per i professionisti
<img src="../img/plvs-studio-oggi.png" width="800" alt="Studio: elenco dei clienti che hanno bisogno di attenzione oggi">

*Chi ha bisogno di attenzione oggi.*

<img src="../img/plvs-cartella-nutrizione.png" width="800" alt="Cartella di un cliente, vista Nutrizione, con misure e progressi">

*La cartella del cliente, vista Nutrizione.*

Le schermate sono vere, con persone e dati inventati.

## Il problema
Chi si allena spesso tiene la scheda in un PDF, la dieta in un altro file e i carichi nelle note. Chi lo segue lavora con strumenti separati. PLVS VLTRA mette tutto in un posto solo e usa l'AI per creare e importare i piani.

## Cosa fa
**Per chi si allena**
- scheda di allenamento e dieta di 7 giorni, generate dall'AI sul profilo della persona
- import di una scheda o di una dieta esistente da foto, PDF o testo
- diario dei carichi, record, timer di recupero e progressi
- analisi della tecnica da video e coach in chat

**Per personal trainer e nutrizionisti**
- clienti, schede e diete inviate, messaggi e visite
- una sola cartella per cliente, con le sezioni che dipendono dal ruolo

## Come è fatta
| Parte | Tecnologie |
|---|---|
| App web | Next.js, React, JavaScript |
| Android | Capacitor, con un modulo nativo in Java per il timer |
| Dati e account | Supabase: Postgres con Row Level Security, Auth, Edge Function in TypeScript |
| AI | Gemini, con risposte vincolate a JSON Schema |
| Hosting | Cloudflare Pages |

La prima versione aveva un backend in Python (FastAPI, Pydantic), poi sostituito da Supabase.

## Tre scelte tecniche
1. **L'AI propone, il codice verifica.** Le risposte seguono uno schema JSON e passano da controlli nel codice. Se non vanno bene vengono scartate e si prova un altro modello. Un caso vero: una dieta rispettava le calorie, ma proponeva lasagne a colazione. L'ho risolto con una regola nelle istruzioni e un controllo nel codice.
2. **I dati stanno prima sul dispositivo, poi si sincronizzano.** Se al primo accesso ci sono dati sia sul telefono sia nell'account, sceglie la persona quali tenere.
3. **Condivisione per ruolo.** Il professionista vede copie filtrate dei dati del cliente, con regole applicate dal database.

## Due scelte di prodotto
- **Obiettivo del giorno e massimale.** La stima del massimale poteva essere scambiata per il peso da sollevare. Ora l'obiettivo è il blocco più grande e il massimale è un dato secondario.
- **La fine della seduta conta.** Prima era un avviso di pochi secondi, ora è una schermata dedicata. Se i kg calano, il messaggio parla di costanza.

## Il mio ruolo
Ho ideato, progettato e sviluppato l'app, usando agenti AI (Claude Code) per scrivere e rivedere il codice. Ho curato i requisiti con un personal trainer, la UX, le priorità, le verifiche e la gestione della beta.

---
[← Torna al profilo](https://github.com/Micene22) · Per una demo dal vivo: [LinkedIn](https://www.linkedin.com/in/paolo-caldovino)
