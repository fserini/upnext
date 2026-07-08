# 02 — Analisi Tecnica

> **Scopo di questo documento:** descrivere *come* è costruito il sistema:
> architettura, stack, struttura del progetto, modello dati e flussi principali.
> Il *cosa* (requisiti) sta nella [01-analisi-funzionale](./01-analisi-funzionale.md);
> il *perché* delle scelte sta negli [ADR](./adr).

---

## 1. Quadro architetturale

L'app è una **PWA** con architettura **local-first**. In V1 non esiste un backend
per i dati utente: la fonte di verità dei dati personali è il **dispositivo**
(IndexedDB). L'unico componente server è un **proxy** che nasconde la API key di
TMDB.

```
┌──────────────────────────── DISPOSITIVO ────────────────────────────┐
│  PWA (React + TypeScript)                                            │
│                                                                     │
│   UI (componenti)                                                   │
│      │                                                              │
│   Stato applicativo (Zustand)  ◄──► Data fetching (TanStack Query)  │
│      │                                        │                     │
│   ┌──┴───────────────────────┐                │                     │
│   │  Data Layer (Repository) │  ← astrazione  │                     │
│   └──┬───────────────────────┘                │                     │
│      │                                        │                     │
│   IndexedDB (Dexie)                           │                     │
│   • dati personali (fonte di verità V1)       │                     │
│   • cache metadati TMDB                        │                     │
└───────────────────────────────────────────────┼─────────────────────┘
                                                 │ HTTPS
                                    ┌────────────▼───────────┐
                                    │  Proxy serverless      │
                                    │  (Cloudflare Worker)   │
                                    │  • custodisce API key  │
                                    └────────────┬───────────┘
                                                 │ HTTPS
                                    ┌────────────▼───────────┐
                                    │      TMDB API          │
                                    └────────────────────────┘
```

> In **V2** il "Data Layer (Repository)" acquisisce una seconda implementazione
> che parla con **Supabase**; IndexedDB scende a semplice cache. Nessun'altra
> parte dell'app cambia. Questa è la ragione d'essere dell'astrazione.

## 2. Stack tecnologico

| Ambito | Scelta | ADR |
|---|---|---|
| Linguaggio | **TypeScript** | [0001](./adr/0001-scelta-stack-frontend.md) |
| UI framework | **React** | 0001 |
| Build / dev server | **Vite** | 0001 |
| PWA | **vite-plugin-pwa** (Workbox) | 0001 |
| Styling | **Tailwind CSS** | 0001 |
| Routing | **React Router** | 0001 |
| Stato globale | **Zustand** | 0001 |
| Data fetching remoto | **TanStack Query** | 0001 |
| Persistenza locale | **IndexedDB via Dexie.js** | [0002](./adr/0002-persistenza-local-first-indexeddb.md) |
| Metadati | **TMDB** dietro **proxy serverless** | [0003](./adr/0003-metadati-tmdb-e-proxy-serverless.md) |
| i18n | **react-i18next** (o `i18next`) | — |
| Test | **Vitest + Testing Library** | 0001 |
| Backend (V2) | **Supabase** (orientamento) | [0004](./adr/0004-backend-multiutente-rimandato-v2-supabase.md) |

## 3. Struttura del progetto (feature-based)

Organizzazione **per funzionalità**, non per tipo di file: ogni feature è
autoconsistente e si studia in isolamento.

```
src/
├─ app/                 # bootstrap: router, provider, layout, i18n init
├─ features/
│  ├─ search/           # ricerca titoli su TMDB
│  ├─ library/          # le mie serie/film (in corso, completati)
│  ├─ tracking/         # check-in episodi, progresso, prossimo episodio
│  ├─ watchlist/        # "da guardare"
│  ├─ calendar/         # agenda uscite
│  ├─ ratings/          # voti personali
│  └─ stats/            # statistiche
├─ data/
│  ├─ repository/       # interfacce Repository (astrazione)
│  ├─ local/            # implementazione IndexedDB/Dexie (db, schema, mapper)
│  └─ tmdb/             # client verso il proxy TMDB + tipi TMDB
├─ domain/              # modelli ed entità di dominio + logica pura (no UI, no IO)
├─ components/          # componenti UI generici e riusabili (Button, Poster…)
├─ hooks/               # hook riusabili trasversali
├─ i18n/                # configurazione + file di traduzione (it, en)
└─ lib/                 # utility varie
```

Regola: i **componenti non toccano mai** Dexie o il client TMDB direttamente.
Passano dagli hook di feature, che a loro volta usano il **Repository** e
TanStack Query.

## 4. Il Data Layer astratto (cuore dell'evolvibilità)

L'accesso ai dati personali avviene tramite un'**interfaccia** `Repository`. In
V1 c'è una sola implementazione (locale); in V2 se ne aggiunge una remota
(Supabase) senza toccare il resto dell'app.

```ts
// domain/models.ts — modello indipendente dallo storage
export type TitleId = string;      // id nostro
export type TmdbId = number;       // id TMDB

export type MediaType = 'tv' | 'movie';

export interface TrackedTitle {
  id: TitleId;
  tmdbId: TmdbId;
  mediaType: MediaType;
  title: string;
  posterPath?: string;
  status: 'watching' | 'completed' | 'watchlist' | 'dropped';
  rating?: number;          // voto personale (scala da definire)
  addedAt: string;          // ISO date
  updatedAt: string;
}

export interface EpisodeProgress {
  titleId: TitleId;
  seasonNumber: number;
  episodeNumber: number;
  watchedAt: string;        // ISO date del check-in
}
```

```ts
// data/repository/TrackingRepository.ts — l'astrazione
export interface TrackingRepository {
  getAllTitles(): Promise<TrackedTitle[]>;
  getTitle(id: TitleId): Promise<TrackedTitle | undefined>;
  upsertTitle(title: TrackedTitle): Promise<void>;
  removeTitle(id: TitleId): Promise<void>;

  getProgress(titleId: TitleId): Promise<EpisodeProgress[]>;
  checkInEpisode(p: EpisodeProgress): Promise<void>;
  uncheckEpisode(titleId: TitleId, season: number, episode: number): Promise<void>;

  setRating(id: TitleId, rating: number | null): Promise<void>;
}
```

- **V1:** `LocalTrackingRepository` implementa l'interfaccia usando Dexie.
- **V2:** si aggiunge `SupabaseTrackingRepository`; l'app sceglie l'implementazione
  in base allo stato di login. Il resto del codice non se ne accorge.

## 5. Modello dati locale (IndexedDB / Dexie)

Due categorie nettamente separate (vedi [ADR-0002](./adr/0002-persistenza-local-first-indexeddb.md)):

### 5.1 Dati personali (fonte di verità in V1)

| Store | Chiave | Contenuto |
|---|---|---|
| `titles` | `id` | I titoli tracciati (`TrackedTitle`): stato, rating, tipo. |
| `episodeProgress` | `[titleId+season+episode]` | Check-in episodi (`EpisodeProgress`). |

### 5.2 Cache metadati TMDB (rigenerabile)

| Store | Chiave | Contenuto |
|---|---|---|
| `tmdbCache` | `tmdbId+mediaType` | Dettagli titolo, stagioni/episodi, date uscita. Con timestamp per invalidazione. |

> La cache TMDB può essere svuotata in qualsiasi momento senza perdere dati
> dell'utente: si ripopola dalla rete.

### 5.3 Note di modellazione

- **Film vs serie:** stesso store `titles` con `mediaType` discriminante. Il
  `episodeProgress` riguarda solo le serie; per i film lo stato "visto" è
  `status = 'completed'`.
- **Progresso serie:** il "prossimo episodio" e la "% completamento" **non** sono
  memorizzati: si **calcolano** (funzione pura in `domain/`) a partire da
  `episodeProgress` + elenco episodi TMDB. Evita dati derivati incoerenti.

## 6. Integrazione TMDB via proxy

- Il client frontend (`data/tmdb/`) non chiama TMDB direttamente: chiama il
  **proxy** (es. `https://<worker>.workers.dev/tmdb/...`).
- Il proxy inoltra a TMDB aggiungendo la **API key** (variabile d'ambiente lato
  server) e restituisce la risposta.
- **TanStack Query** gestisce loading/errore/cache in memoria delle chiamate.
- **Localizzazione:** le richieste passano il parametro lingua (`it-IT` / `en-US`)
  in base alla lingua attiva (RNF-07).
- **Attribuzione TMDB** obbligatoria mostrata nell'UI (footer/impostazioni).

Endpoint TMDB principali previsti:

- Ricerca multi (`/search/multi`) → serie + film.
- Dettaglio serie (`/tv/{id}`) e stagione (`/tv/{id}/season/{n}`) → episodi/date.
- Dettaglio film (`/movie/{id}`) → durata, data uscita.

## 7. Strategia PWA e offline

- **Service worker** generato da `vite-plugin-pwa` (Workbox).
- **App shell** (HTML/CSS/JS) in cache → l'app si apre offline (RNF-02).
- **Dati personali** sempre disponibili offline (sono in IndexedDB).
- **Chiamate TMDB:** strategia *network-first con fallback a cache*; se offline si
  mostra ciò che è già in `tmdbCache`.
- **Aggiornamenti ottimistici:** i check-in aggiornano subito l'UI e IndexedDB;
  non dipendono dalla rete (RNF-03).
- **Manifest PWA** con icone e impostazioni per l'installazione su Android (RF-16).

## 8. Internazionalizzazione (i18n)

- Libreria: **react-i18next**.
- File di traduzione in `src/i18n/locales/{it,en}.json`.
- Nessuna stringa hard-coded nei componenti: tutte via `t('chiave')`.
- La lingua attiva guida **sia l'UI sia il parametro lingua verso TMDB**.
- Rilevamento iniziale dalla lingua del dispositivo, con possibilità di override
  manuale (salvato in locale).

## 9. Testing

- **Priorità ai test della logica di dominio pura** in `domain/`: calcolo del
  "prossimo episodio", della % completamento, delle statistiche. È la parte a
  maggior rischio di bug e la più facile da testare (nessuna UI/IO).
- Qualche test di integrazione sui componenti chiave (check-in) con Testing
  Library.
- Non si punta al 100% di copertura: si punta a **dimostrare metodo** e a
  proteggere la logica critica.

## 10. Deployment (costo zero)

| Componente | Hosting | Note |
|---|---|---|
| PWA (statica) | Cloudflare Pages / Vercel / Netlify (free) | Build statica di Vite. |
| Proxy TMDB | Cloudflare Workers (free) | API key in env del Worker. |
| Dati utente | — | Nessun server: stanno sul dispositivo (V1). |

## 11. Punti aperti (tecnici)

- 🔲 **Scala del rating** (1–5 vs 1–10): scelta di prodotto con impatto su UI e
  campo `rating`.
- 🔲 **Politica di invalidazione della cache TMDB** (ogni quanto rinfrescare
  episodi/date di serie in onda).
- 🔲 **Gestione serie con molti episodi** (performance del calcolo progresso):
  probabilmente irrilevante alla scala V1, da monitorare.

---

*Documento vivo. Ogni scelta tecnica non ovvia introdotta in seguito va motivata
in un nuovo ADR e richiamata qui.*
