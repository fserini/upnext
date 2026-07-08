# 03 — Piano di Esecuzione

> **Scopo di questo documento:** definire *in che ordine* costruiamo l'app, in
> fasi (milestone) piccole e verificabili. Ogni fase produce qualcosa di
> **funzionante** e osservabile: si evita il "big bang" finale.

---

## Principi di pianificazione

- **Verticale prima che orizzontale:** appena possibile avere un flusso completo
  end-to-end (cerca → aggiungi → check-in) anche se minimale, poi arricchirlo.
- **Rischio prima:** affrontare presto le parti incerte (proxy TMDB, PWA/offline)
  per scoprire i problemi quando costa poco.
- **Ogni fase è rilasciabile:** al termine di ogni milestone l'app deve
  compilare, girare e fare *qualcosa* di dimostrabile.
- **Riferimenti ai requisiti:** ogni fase indica gli RF che soddisfa (vedi
  [01-analisi-funzionale](./01-analisi-funzionale.md)).

---

## Fase 0 — Setup del progetto

**Obiettivo:** scheletro tecnico funzionante, nessuna feature.

- Inizializzare progetto **Vite + React + TypeScript**.
- Configurare **Tailwind**, **ESLint/Prettier**, **Vitest**.
- Impostare struttura cartelle *feature-based* (vedi
  [02-analisi-tecnica §3](./02-analisi-tecnica.md#3-struttura-del-progetto-feature-based)).
- Configurare **React Router** con un paio di pagine vuote e un layout base.
- Configurare **react-i18next** con `it`/`en` e qualche stringa di prova.
- Primo commit "hello app".

**Fatto quando:** `npm run dev` mostra l'app con navigazione tra pagine vuote e
cambio lingua funzionante.

---

## Fase 1 — Proxy TMDB + ricerca

**Obiettivo:** parlare con TMDB in sicurezza e cercare titoli. *(Affrontiamo
presto il pezzo infrastrutturale a rischio.)*
**RF coperti:** RF-01, RF-02 (parziale), RNF-04.

- Creare account TMDB e ottenere la **API key**.
- Scrivere e deployare il **proxy** su Cloudflare Workers (key in env).
- Client `data/tmdb/` che chiama il proxy; tipi TypeScript delle risposte.
- Integrare **TanStack Query**.
- Feature **search**: barra di ricerca → risultati (serie + film) con poster.
- Mostrare l'**attribuzione TMDB**.

**Fatto quando:** cerco un titolo e vedo risultati reali da TMDB, senza che la
API key compaia nel client (verificabile dai DevTools).

---

## Fase 2 — Persistenza locale + Data Layer

**Obiettivo:** salvare dati sul dispositivo attraverso l'astrazione Repository.
**RF coperti:** RF-03, RF-04, RF-05, RF-14, RF-15 (base).

- Configurare **Dexie**: store `titles`, `episodeProgress`, `tmdbCache`
  (vedi [02 §5](./02-analisi-tecnica.md#5-modello-dati-locale-indexeddb--dexie)).
- Definire i **modelli di dominio** e l'interfaccia **`TrackingRepository`**.
- Implementare **`LocalTrackingRepository`** (Dexie).
- Feature **library** + **watchlist**: aggiungere/rimuovere un titolo, vederlo
  nelle proprie liste, persistente tra i riavvii.

**Fatto quando:** aggiungo una serie, ricarico l'app e la ritrovo; tutto passa
dal `Repository`, i componenti non toccano Dexie.

---

## Fase 3 — Tracking progressi (il cuore)

**Obiettivo:** check-in episodi e calcolo del progresso.
**RF coperti:** RF-06, RF-07, RF-08, RF-09, RF-10, RF-11.

- Scheda serie con stagioni/episodi (da TMDB, cachati in `tmdbCache`).
- **Check-in** episodio con **aggiornamento ottimistico** (RNF-03).
- Logica di **dominio pura**: "prossimo episodio", "% completamento", stato
  in corso/completata (vedi
  [01 §7](./01-analisi-funzionale.md#7-regole-di-dominio-comportamenti-attesi)).
- Check-in **film** (visto/non visto).
- **Test unitari** sulla logica di dominio.

**Fatto quando:** segno episodi come visti, l'app mostra correttamente il
prossimo episodio e la percentuale; i test di dominio passano.

---

## Fase 4 — Agenda uscite + Rating

**Obiettivo:** completare le feature funzionali di V1.
**RF coperti:** RF-12, RF-17, RF-18.

- Feature **calendar**: elenco/calendario delle prossime uscite degli episodi
  delle serie seguite (da TMDB), ordinate per data. *(Solo vista in-app, nessuna
  push — vedi [linee guida](./linee-guida.md).)*
- Feature **ratings**: assegnare/modificare/rimuovere un voto (scala da
  confermare).

**Fatto quando:** vedo quando escono i prossimi episodi e posso votare i titoli
visti.

---

## Fase 5 — Statistiche

**Obiettivo:** dashboard personale di base.
**RF coperti:** RF-13.

- Feature **stats**: numero episodi visti, numero serie/film, tempo totale
  (stimato dalla durata), distribuzione voti.

**Fatto quando:** apro le statistiche e vedo numeri coerenti con la mia attività.

---

## Fase 6 — Rifinitura PWA + offline

**Obiettivo:** renderla una PWA installabile e usabile offline.
**RF coperti:** RF-16, RNF-02 (completo).

- Configurare **vite-plugin-pwa**: service worker, manifest, icone.
- Strategia cache: app shell + *network-first con fallback* per TMDB
  (vedi [02 §7](./02-analisi-tecnica.md#7-strategia-pwa-e-offline)).
- Verifica **installazione su Android** e uso **offline** delle funzioni locali.

**Fatto quando:** installo l'app sul telefono Android, la apro offline e consulto
liste/progressi; i check-in funzionano senza rete.

---

## Fase 7 — Rifinitura finale V1

**Obiettivo:** portare a "prodotto finito".

- Cura UX/UI mobile-first, stati vuoti, gestione errori.
- Revisione i18n (nessuna stringa hard-coded).
- README/documentazione allineati; eventuali ADR mancanti.
- Piccolo giro di test e pulizia.

**Fatto quando:** V1 è dimostrabile end-to-end e presentabile nel portfolio.

---

## Riepilogo milestone

| Fase | Tema | Esito osservabile |
|---|---|---|
| 0 | Setup | App vuota che gira, i18n e routing ok |
| 1 | Proxy + ricerca | Ricerca reale su TMDB, key protetta |
| 2 | Persistenza + Repository | Liste salvate localmente |
| 3 | Tracking | Check-in e progresso funzionanti + test |
| 4 | Agenda + rating | Uscite e voti |
| 5 | Statistiche | Dashboard personale |
| 6 | PWA/offline | Installabile e offline su Android |
| 7 | Rifinitura | V1 completa e presentabile |

## Dopo la V1 (backlog V2)

Non pianificato in dettaglio, tracciato per non perderlo (vedi
[00 §7](./00-vision-e-scope.md#7-evoluzioni-future-v2-e-oltre)):

- Login (email/password + Google) e multi-utente → **Supabase**.
- Sync multi-dispositivo (local-first con sincronizzazione).
- Notifiche push delle uscite.
- Import dati da TV Time.
- Funzionalità social (V-futura).

---

## Note sulla stima dei tempi

Volutamente **niente stime in giorni**: è un progetto personale senza scadenze, e
stime fittizie sarebbero fuorvianti. Il valore sta nell'**ordine** delle fasi e
nel completare ognuna prima di passare oltre.

---

*Documento vivo. Aggiornare lo stato delle fasi man mano che procedono.*
