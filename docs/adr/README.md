# Architecture Decision Records (ADR)

Un **ADR** è una scheda breve che registra **una decisione architetturale**: il
contesto in cui è stata presa, le opzioni valutate, la scelta e le sue
conseguenze.

## Perché li usiamo

- **Memoria del "perché".** Fra sei mesi ricorderai *cosa* hai scelto, ma non
  *perché*. L'ADR conserva il ragionamento.
- **Valore portfolio.** Mostrano *come ragioni*, non solo cosa hai scritto: per un
  CV valgono più del codice stesso.
- **Onestà sui trade-off.** Costringono a scrivere anche i contro della scelta.

## Formato

Ogni ADR segue questo schema:

- **Stato** — Proposto / Accettato / Superato da ADR-XXXX.
- **Contesto** — la situazione e le forze in gioco.
- **Opzioni considerate** — le alternative, con pro/contro.
- **Decisione** — cosa abbiamo scelto.
- **Conseguenze** — cosa comporta (positive e negative).

## Indice

| # | Titolo | Stato |
|---|---|---|
| [0001](./0001-scelta-stack-frontend.md) | Scelta dello stack frontend (React + Vite + TS) | Accettato |
| [0002](./0002-persistenza-local-first-indexeddb.md) | Persistenza local-first con IndexedDB | Accettato |
| [0003](./0003-metadati-tmdb-e-proxy-serverless.md) | Metadati da TMDB dietro proxy serverless | Accettato |
| [0004](./0004-backend-multiutente-rimandato-v2-supabase.md) | Backend multi-utente rimandato a V2 (Supabase) | Accettato |
| [0005](./0005-design-system-shadcn-cinematic-dark.md) | Component layer (shadcn/ui) e direzione "cinematic dark" | Accettato |

> Nuova decisione? Copia il formato, dai il numero progressivo successivo, e
> aggiungi la riga qui.
