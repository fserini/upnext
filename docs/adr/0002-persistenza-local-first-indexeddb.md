# ADR-0002 — Persistenza local-first con IndexedDB

**Stato:** Accettato — 2026-07-08

## Contesto

In V1 l'app è **mono-utente** e **senza login**: i dati personali (serie seguite,
progressi, watchlist) devono restare disponibili tra un avvio e l'altro e
**funzionare offline**, a costo zero. Non c'è (ancora) un backend.

## Opzioni considerate

| Opzione | Pro | Contro |
|---|---|---|
| **IndexedDB (via Dexie.js)** | Grande capacità; strutturato; asincrono; adatto a dati relazionali locali; offline nativo. API di Dexie pulita e tipizzabile. | Un DB in più da imparare (mitigato da Dexie). |
| **localStorage** | Semplicissimo. | Solo stringhe, sincrono, limite ~5MB, nessuna query: inadatto a liste/episodi. |
| **Backend fin da subito** | Sync e multi-device. | Contraddice scope V1 (no login), aggiunge costi/complessità. |

## Decisione

Usare **IndexedDB** come storage locale, tramite il wrapper **Dexie.js**.
Approccio **offline-first**: la fonte di verità dei dati personali, in V1, è il
dispositivo.

Distinzione netta da mantenere:

- **Dati personali** (cosa seguo, progressi) → IndexedDB, sono "di proprietà"
  dell'utente e persistenti.
- **Dati dei contenuti** (poster, trame, episodi da TMDB) → solo **cache**; la
  fonte di verità resta TMDB.

## Conseguenze

- ✅ Offline-first e costo zero, senza backend.
- ✅ Dexie rende IndexedDB praticabile e didatticamente accessibile.
- ✅ Prepara il terreno a V2: in local-first-con-sync, IndexedDB diventa la cache
  locale e il backend la fonte di verità (nessuna riscrittura se rispettiamo il
  data layer astratto — vedi
  [ADR-0004](./0004-backend-multiutente-rimandato-v2-supabase.md)).
- ⚠️ In V1 **nessuna sincronizzazione tra dispositivi**: cambiando dispositivo i
  dati non seguono l'utente. Accettato consapevolmente (vedi
  [00-vision-e-scope](../00-vision-e-scope.md)).
- ⚠️ I dati vivono nel browser: se l'utente cancella i dati del sito, si perdono.
  → in futuro prevedere export/import o backup su backend (V2).

## Vincolo derivato

L'accesso ai dati deve passare **sempre** da un'interfaccia `Repository`, mai da
Dexie direttamente nei componenti. È la condizione che rende reversibile la
scelta e indolore l'arrivo del backend.
