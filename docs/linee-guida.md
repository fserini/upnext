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
- **UI/Styling:** Tailwind CSS + **shadcn/ui** (icone lucide-react, animazioni
  Framer Motion). Tema **cinematic dark**, dark-first + toggle. I **token** del
  tema sono la fonte di verità: vedi [`04-design-system.md`](./04-design-system.md).
  Niente colori hard-coded nei componenti, si usano i token.
- **Data layer astratto:** l'accesso ai dati passa **sempre** da un'interfaccia
  `Repository`, mai direttamente da IndexedDB/Dexie nei componenti. (È ciò che
  renderà indolore il passaggio a un backend in V2.)
- **Segreti:** nessuna chiave/segreto nel codice client. Le variabili sensibili
  stanno in `.env` (mai committato) o nelle env del proxy serverless.
- **Commenti:** spiegare il *perché*, non il *cosa* (il cosa lo dice il codice).
- **Test:** almeno la logica di dominio (calcolo progresso, "prossimo episodio")
  va coperta da test con Vitest.

## 4. Convenzioni Git

> Il workflow completo (Git Flow) è documentato in
> [`git-workflow.md`](./git-workflow.md). Qui solo l'essenziale.

- **Modello:** **Git Flow** — `main` (rilasci) · `develop` (integrazione) ·
  `feature/*` · `release/*` · `hotfix/*`.
- **Naming feature:** `feature/fase-<numero>-<nome-feature>`
  (es. `feature/fase-1-proxy-tmdb`).
- **Commit atomici**, formato **Conventional Commits**: `tipo: descrizione`
  (`feat`, `fix`, `docs`, `refactor`, `test`, `chore`).
- **PR obbligatoria** per portare una feature in `develop`, con **self-review**;
  merge **solo se testata e funzionante**; **Squash & merge**.
- **Versioning SemVer:** `0.y.z` durante lo sviluppo di V1, `1.0.0` a scope
  completo.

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
- **2026-07-08** — V1 traccia **serie TV e film** (non solo serie).
- **2026-07-08** — **Rating personale** incluso in V1.
- **2026-07-08** — Interfaccia **multilingua (i18n): italiano + inglese** fin da V1.
  Nessuna stringa hard-coded.
- **2026-07-08** — In V1 **niente notifiche push**: le uscite si vedono solo
  dall'**agenda in-app**. (Motivo: le push richiedono un backend → V2.)
- **2026-07-08** — Repository con **Git Flow** (main/develop/release/hotfix),
  branch feature `feature/fase-N-nome`, PR con squash su develop solo se
  funzionante. (Motivo: didattico + portfolio; scelto pur essendo "abbondante"
  per un progetto solo.) Vedi [[git-workflow]].
- **2026-07-08** — **Release incrementali 0.x**, poi `v1.0.0` a fine V1 (non una
  sola release finale). (Motivo: esercitare più volte il flusso release + storia
  di tag espressiva.)
- **2026-07-08** — **Nome dell'app: UpNext.** Repo GitHub: `fserini/upnext`
  (pubblico).
- **2026-07-08** — Branch protection **attiva** su `main` e `develop` (PR
  obbligatoria anche per admin, no force-push, storia lineare); repo in
  **squash-only** con auto-delete dei branch dopo merge.
- **2026-07-08** — UI con **shadcn/ui** (su Tailwind), non HTML/CSS nudo. Mood
  **cinematic dark**, dark-first + toggle, accento caldo unico. Vedi
  [[04-design-system]] e ADR-0005.
- **2026-07-08** — **Rating a 5 stelle** (non 1–10).

---

*Aggiungere nuove direttive in coda alla sezione 5, con la data.*
