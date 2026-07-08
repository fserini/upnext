# UpNext

Applicazione **PWA** per il tracking personale di serie TV e film — un tracker
ispirato a [TV Time](https://www.tvtime.com/), pensato inizialmente per **uso
personale** e come **progetto di portfolio**.

> ⚠️ **Stato del progetto:** fase di **progettazione e documentazione**. Non c'è
> ancora codice applicativo. Tutta la documentazione vive nella cartella
> [`docs/`](./docs).

## In due righe

- **Cosa fa:** tieni traccia di cosa stai guardando, cosa vuoi guardare e a che
  punto sei con ogni serie; vedi il calendario delle prossime uscite.
- **Dove gira:** PWA installabile, con priorità sul supporto **Android** (iOS
  come porting successivo).
- **Come:** dati personali salvati **in locale** sul dispositivo (offline-first),
  metadati di serie/film presi da **[TMDB](https://www.themoviedb.org/)**.
- **Costo di esercizio:** **0 €** (tier gratuiti).

## Documentazione

| Documento | Contenuto |
|---|---|
| [`docs/00-vision-e-scope.md`](./docs/00-vision-e-scope.md) | Visione, obiettivi, cosa c'è e cosa NON c'è in V1. |
| [`docs/01-analisi-funzionale.md`](./docs/01-analisi-funzionale.md) | Requisiti, user stories, casi d'uso. |
| [`docs/02-analisi-tecnica.md`](./docs/02-analisi-tecnica.md) | Architettura, stack, modello dati, flussi. |
| [`docs/03-piano-di-esecuzione.md`](./docs/03-piano-di-esecuzione.md) | Fasi, milestone, ordine di sviluppo. |
| [`docs/04-design-system.md`](./docs/04-design-system.md) | Design system: palette, tipografia, componenti, regole UI. |
| [`docs/linee-guida.md`](./docs/linee-guida.md) | Convenzioni e direttive di progetto (documento vivo). |
| [`docs/git-workflow.md`](./docs/git-workflow.md) | Workflow Git (Git Flow): branch, PR, release, versioning. |
| [`docs/adr/`](./docs/adr) | Architecture Decision Records: le decisioni prese e il perché. |

## Attribuzione

Questo prodotto userà l'API di TMDB ma non è approvato o certificato da TMDB.
*(Attribuzione obbligatoria richiesta dai termini d'uso di TMDB — vedi
[ADR-0003](./docs/adr/0003-metadati-tmdb-e-proxy-serverless.md).)*
