# ADR-0003 — Metadati da TMDB dietro proxy serverless

**Stato:** Accettato — 2026-07-08

## Contesto

L'app ha bisogno dei **metadati** di serie e film (titoli, poster, stagioni,
episodi, date di uscita, trame, durata). Costruire e mantenere questo database da
zero è impensabile. Serve quindi una fonte esterna, a **costo zero**.

Inoltre: essendo una **PWA client-side**, qualunque segreto messo nel codice del
browser è **visibile** a chiunque apra i DevTools. La API key non va esposta.

## Opzioni considerate

### Fonte dei metadati

| Opzione | Pro | Contro |
|---|---|---|
| **TMDB** | Gratuita per uso non commerciale; API key gratuita; copre film e serie con struttura stagioni/episodi; ottima documentazione. | Richiede attribuzione (banale). |
| **TheTVDB** | Fonte storica di TV Time. | Modello a licenza/subscription più macchinoso anche per uso personale. |

### Dove tenere la API key

| Opzione | Pro | Contro |
|---|---|---|
| **A) Proxy serverless** (Cloudflare Worker / Vercel Edge) | Key nascosta in env del proxy; punto naturale per caching/rate-limit; buona pratica + valore CV; gratis. | Un piccolo componente in più da deployare. |
| **B) Key nel client** | Zero infrastruttura. | Key in chiaro; segnale negativo per un portfolio; la "scorciatoia". |

## Decisione

- **Fonte metadati: TMDB.**
- **API key: opzione A** — un **proxy serverless** (es. Cloudflare Worker) fa da
  intermediario tra la PWA e TMDB, custodendo la key in una variabile d'ambiente.
  Il client non conosce mai la key.
- Rispettare i **termini TMDB**: uso non commerciale, niente rivendita dei dati
  grezzi, e **attribuzione** visibile ("This product uses the TMDB API but is not
  endorsed or certified by TMDB") con il logo.

## Conseguenze

- ✅ Costo zero e copertura completa (film + serie con episodi).
- ✅ Segreto protetto → buona pratica dimostrabile sul CV (RNF-04).
- ✅ Il proxy è già pronto per evolvere: in V2 può migrare in una Edge Function di
  Supabase o restare dov'è.
- ✅ Punto centralizzato dove aggiungere in futuro **caching** e **rate limiting**.
- ⚠️ Un componente infrastrutturale in più da configurare e deployare (mitigato:
  ~30 righe, deploy in minuti, tier gratuito).
- ⚠️ Vincolo legale/UX: l'attribuzione TMDB va prevista nell'interfaccia fin
  dall'inizio.
