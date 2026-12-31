# Ciao, sono Paolo Caldovino 👋

**AI & Software Developer** · Python, LLM, RAG, agenti AI · ex **Product Manager**
Studente di Ingegneria Informatica e Intelligenza Artificiale

Costruisco applicazioni con l'AI generativa partendo dal problema reale: prima i requisiti con chi le userà, poi il codice. Ho lavorato circa 4 anni come Product Manager in una startup software B2B (team da 1 a 12 persone, MVP in 1,5 anni invece di 3). Oggi sviluppo in Python applicazioni basate su LLM, RAG e agenti.

## 🧠 Progetti
| Progetto | Cosa fa | Tecnologie |
|---|---|---|
| **AirNose** (2026) | MVP di una piattaforma AI per le patologie naso-sinusali, realizzato per il Policlinico di Palermo: screening a distanza dei pazienti, raccomandazioni AI approvate dal medico (human-in-the-loop). [Visionabile su richiesta](https://airnose.lovable.app/) | Gemini, Infermedica, Lovable |
| [**Studio tecnico AI**](https://github.com/Micene22/studio-tecnico-ai) (2026) | Gli studi di ingegneria perdono ore a leggere disciplinari di 60-100 pagine per capire se possono partecipare a una gara. Questo gestionale cerca le gare su TED, legge i disciplinari citando le pagine, calcola in codice se lo studio ha i requisiti e prepara 5 bozze Word da completare e il fascicolo ZIP. L'AI propone, il codice calcola, la persona decide. MVP in locale con demo e vista 3D; 846 test automatici, 30 dati corretti su 30 in 3 disciplinari reali | Python, Gemini (output strutturato), Qwen3 4B e embedding locali su LM Studio, Supabase/Postgres, SQLite, Streamlit, Three.js |
| [**Agente AI per la finanza agevolata**](https://github.com/Micene22/agente-finanza-agevolata) (2026) | Agente che trova i bandi adatti a un'impresa e calcola il contributo; analizza il PDF di un bando reale e genera una relazione di pre-fattibilità in Word. Ogni risposta passa dall'approvazione del consulente (human-in-the-loop) | Python, LangGraph, LangChain, Gemini, tool calling, Pydantic, Streamlit, pytest |
| [**PLVS VLTRA**](progetti/plvs-vltra.md) (2026) | App web e Android (beta, circa 40 utenti) di allenamento e alimentazione con AI: schede e diete sul profilo, import da foto/PDF, analisi video della tecnica, gestionale per personal trainer e nutrizionisti. Output dell'AI vincolato a schemi JSON e verificato dal codice, fallback tra modelli. Codice privato: [**spiegazione e schermate**](progetti/plvs-vltra.md) | Gemini, Next.js, React, Capacitor, Supabase · prima versione: Python, FastAPI, Pydantic |
| [**ATS Breaker**](progetti/ats-breaker.md) (2026) | App desktop per chi cerca lavoro: trova offerte, ne valuta la compatibilità, adatta il CV e segue le candidature. L'interfaccia è un ufficio 3D in cui ogni agente ha un compito; l'invio resta alla persona. In sviluppo attivo, codice privato: [**spiegazione e schermate**](progetti/ats-breaker.md) · [**scarica gratis per Windows**](https://micene22.github.io/ats-breaker/) | Python, FastAPI, SQLite, Playwright, MCP, React, TypeScript, Three.js |
| [**Plancia**](progetti/plancia.md) (2026) | Web app personale per partite simulate di Warhammer 40.000: motore di gioco a regole, avversario automatico, tavolo 3D e strategia proposta dall'AI da una foto del tavolo. Progetto non ufficiale, non affiliato a Games Workshop. Codice privato: [**spiegazione e schermate**](progetti/plancia.md) | React, TypeScript, Three.js, Vitest, Gemini |
| **EcoRecycle AI** | Riconosce un oggetto dalla webcam e indica come smaltirne ogni parte nella raccolta differenziata | Python, OpenCV, Gemini Vision, Pydantic |
| [**GestionaleMagazzino**](https://github.com/Micene22/GestionaleMagazzino) | Gestionale di magazzino con report delle vendite | Python, Tkinter, Pandas, Matplotlib |

*Studio tecnico AI, PLVS VLTRA, ATS Breaker e Plancia: ideati, progettati e sviluppati da me, usando agenti AI (Claude Code) per scrivere e rivedere il codice. Requisiti, scelte e verifiche sono miei.*

### Studio tecnico AI: i reparti in 3D
[<img src="img/studio-campus.jpg" width="800" alt="Vista 3D di Studio tecnico AI in modalità demo: ogni edificio è un reparto">](https://github.com/Micene22/studio-tecnico-ai)

*Modalità demo, con uno studio inventato.*

## 🛠️ Stack
- **AI:** LLM via API (Gemini) e modelli locali (LM Studio), agenti AI e human-in-the-loop, prompt engineering, RAG (embedding, chunking, Qdrant), LangGraph/LangChain, output strutturato con Pydantic
- **Backend:** Python, FastAPI, Django REST Framework, REST API, Postgres/Supabase, MySQL/SQL
- **Altro:** Streamlit, pytest e GitHub Actions, Git/GitHub, Java/Spring Boot (base), HTML/CSS/JavaScript, React/Next.js e Three.js (sviluppo assistito da AI), Jira, Figma
- **Metodo:** Agile/Scrum, analisi dei requisiti, user story

## 📫 Contatti
[LinkedIn](https://www.linkedin.com/in/paolo-caldovino) · [Portfolio](https://paolocaldovino.pages.dev/)
