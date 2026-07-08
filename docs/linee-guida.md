# Linee Guida & Direttive di Progetto

> **Cos'è questo documento:** il "libro delle regole" del progetto. Raccoglie le
> **convenzioni** (come scriviamo codice e documenti) e le **direttive**
> concordate con l'autore. È un **documento vivo**: ogni volta che emerge una
> preferenza o si corregge un errore, va annotata qui, così **non si ripete**.
>
> **Come si usa:** prima di iniziare un pezzo di lavoro, dai un'occhiata qui. Se
> ricevi (o dai) una direttiva nuova, aggiungila nella sezione giusta con la data.

---

## 0. Come aggiornare questo documento

- Ogni voce è **breve e azionabile** ("fai X", non un saggio).
- Quando una direttiva nasce da una correzione, annotare **cosa si sbagliava**
  prima, così il motivo resta chiaro.
- Formato consigliato per le direttive: `AAAA-MM-GG — [regola]. (Motivo: …)`.

---

## 1. Principi generali

- **Codice didattico prima di tutto.** Preferire chiarezza a "furbizia". Il
  codice deve poter essere *studiato* da chi impara il frontend moderno.
- **Prodotto finito > qualità didattica > ambizione tecnica.** In caso di dubbio,
  scegliere ciò che porta a un'app *completata*.
- **Niente over-engineering.** Non introdurre astrazioni/librerie finché non
  servono davvero (es. no Redux dove basta Zustand).
- **Decisioni tracciate.** Ogni scelta tecnica non ovvia → un ADR in
  [`adr/`](./adr).
- **Fare la cosa corretta quando costa poco più della scorciatoia.** (È il
  principio dietro alla scelta del proxy per la API key invece della key in chiaro.)

## 2. Documentazione

- **Lingua:** italiano.
- **Formato:** Markdown, un file per fase/tema.
- **Ogni documento apre con un blocco "Scopo di questo documento".**
- **Documenti vivi:** aggiornarli quando la realtà cambia, non lasciarli
  divergere dal codice.
- **Collegamenti:** usare link relativi tra documenti per navigarli facilmente.
- **Domande aperte:** segnarle con `🔲` in fondo al documento pertinente, così
  non si perdono.

## 3. Convenzioni di codice *(applicabili quando inizierà lo sviluppo)*

> Queste sono le convenzioni **proposte**, coerenti con lo stack scelto. Verranno
> confermate/riviste quando si scriverà il primo codice.

- **Linguaggio:** TypeScript ovunque (niente `any` se evitabile).
- **Organizzazione cartelle:** **per funzionalità** (feature-based), non per tipo.
  Es. `src/features/tracking/`, `src/features/calendar/`, non `src/components/`
  con tutto dentro.
- **Naming:** componenti React in `PascalCase`; hook `useCamelCase`; file dei
  componenti come il componente (`SeriesCard.tsx`).
- **Data layer astratto:** l'accesso ai dati passa **sempre** da un'interfaccia
  `Repository`, mai direttamente da IndexedDB/Dexie nei componenti. (È ciò che
  renderà indolore il passaggio a un backend in V2.)
- **Segreti:** nessuna chiave/segreto nel codice client. Le variabili sensibili
  stanno in `.env` (mai committato) o nelle env del proxy serverless.
- **Commenti:** spiegare il *perché*, non il *cosa* (il cosa lo dice il codice).
- **Test:** almeno la logica di dominio (calcolo progresso, "prossimo episodio")
  va coperta da test con Vitest.

## 4. Convenzioni Git

- **Commit atomici** con messaggi chiari (in italiano o inglese, purché coerenti).
- **Formato messaggio consigliato:** `tipo: descrizione breve` (es.
  `docs: aggiunta analisi funzionale`, `feat: check-in episodio`). Tipi comuni:
  `feat`, `fix`, `docs`, `refactor`, `test`, `chore`.
- **Branch:** lavorare su branch dedicati per feature significative; `main`
  resta sempre in uno stato coerente.

## 5. Registro delle direttive dell'autore

> Qui si annotano le **direttive esplicite** ricevute nel tempo. Sono la memoria
> del progetto: servono a **non ripetere** correzioni già fatte.

- **2026-07-08** — Partire da un **tracker personale**; il social è fuori scope
  V1. (Motivo: contenere la complessità e arrivare a un'app finita.)
- **2026-07-08** — Multi-utente/login **rimandato a V2**; login desiderato con
  email/password **e** Google. Progettare comunque V1 pronta a ospitarlo.
- **2026-07-08** — Priorità **Android**, iOS come porting successivo.
- **2026-07-08** — Preferenza per soluzioni **veloci/managed** lato backend
  (V2 → Supabase) rispetto a scriversi il BE da zero. (Motivo: arrivare prima a
  qualcosa di funzionante; il BE Java Spring resta un'opzione nota ma più lenta.)
- **2026-07-08** — **API key TMDB dietro proxy serverless** (opzione A), niente
  key in chiaro nel client. (Motivo: buona pratica + valore portfolio.)
- **2026-07-08** — Tenere un **documento vivo delle linee guida** (questo file):
  ogni direttiva/correzione va annotata per non ripetere gli errori.

---

*Aggiungere nuove direttive in coda alla sezione 5, con la data.*
