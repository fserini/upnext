# ADR-0001 — Scelta dello stack frontend

**Stato:** Accettato — 2026-07-08

## Contesto

L'app è una **PWA** installabile, con priorità Android, a **costo zero**, pensata
anche come **progetto di portfolio** per un autore con background **Java Spring**
(quindi più esperto di backend che di frontend moderno). Serve uno stack che sia:
marketabile sul CV, ben supportato per le PWA, e didatticamente sostenibile.

## Opzioni considerate

| Opzione | Pro | Contro |
|---|---|---|
| **React + Vite + TS** | Skill più richiesta sul mercato → massimo valore CV; ecosistema enorme; ottimo supporto PWA (`vite-plugin-pwa`); TS si autodocumenta. | Un po' più di "cerimonia" rispetto a Svelte. |
| **Svelte/SvelteKit** | Molto elegante e pulito, ottimo per imparare. | Meno richiesto sul mercato → il progetto "lavora" meno come portfolio. |
| **Vue** | Via di mezzo, buona DX. | Nel mercato di riferimento dell'autore meno spendibile di React. |
| **Vanilla JS/TS** | Zero dipendenze, massima comprensione. | Troppa manutenzione manuale; non rappresentativo del lavoro reale. |

## Decisione

**React + Vite + TypeScript**, con contorno:

- **Vite** come build tool / dev server e per la PWA (`vite-plugin-pwa`, basato su
  Workbox).
- **TypeScript** obbligatorio (dati esterni tipizzati = meno bug, codice più
  chiaro).
- **Tailwind CSS** per lo styling (mobile-first, veloce, spendibile sul CV).
- **React Router** per la navigazione.
- **Zustand** per lo stato globale (leggero; Redux sarebbe over-engineering a
  questa scala).
- **TanStack Query** per data fetching/caching verso il proxy TMDB.
- **Vitest + Testing Library** per i test.

## Conseguenze

- ✅ Massimo ritorno come portfolio (React è la skill più richiesta).
- ✅ Ottimo supporto PWA e ricco ecosistema per ogni esigenza futura.
- ✅ Codice tipizzato e leggibile → obiettivo didattico.
- ⚠️ L'autore, più forte sul backend, dovrà prendere confidenza con l'ecosistema
  React: coerente con l'obiettivo *didattico* del progetto.
- ⚠️ Più dipendenze da gestire rispetto a un approccio minimale: mitigato
  scegliendo librerie piccole e mirate.
