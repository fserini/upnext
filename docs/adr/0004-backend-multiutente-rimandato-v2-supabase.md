# ADR-0004 — Backend multi-utente rimandato a V2 (orientamento: Supabase)

**Stato:** Accettato — 2026-07-08 *(la scelta specifica del backend sarà
riconfermata all'inizio di V2)*

## Contesto

Il multi-utente con **login** (email/password e Google) è un desiderio
dell'autore, ma **non un requisito vincolante di V1**. Introdurre login +
database centralizzato + sync è un **asse architetturale diverso**, molto più
oneroso di un tracker locale, e rischierebbe di allontanare il traguardo di
un'app *completata*.

L'autore ha background **Java Spring** (quindi saprebbe scriversi un backend), ma
ha espresso preferenza per una soluzione **veloce/managed** rispetto al costruire
il BE da zero.

## Opzioni considerate (per il futuro backend)

| Opzione | Pro | Contro |
|---|---|---|
| **Supabase** (BaaS) | Postgres **relazionale** (familiare a chi viene da JPA/SQL); Auth pronta (email/password + Google); Row Level Security; Edge Functions (può ospitare il proxy TMDB); free tier adeguato. Poca manutenzione. | Nuovo strumento da imparare; non sfrutta Spring. |
| **Spring Boot + Postgres** (BE proprio) | Sfrutta al massimo la skill dell'autore; storia full-stack forte sul CV; controllo totale. | Più lavoro/manutenzione → V1 più lontana; costo-zero più difficile (JVM = più risorse, cold start sui free tier). |
| **Firebase** (BaaS NoSQL) | Auth pronta, real-time, free tier. | NoSQL mal si adatta a un dominio **relazionale** (utenti→serie→stagioni→episodi); lock-in Google; pricing "a letture" imprevedibile; meno spendibile sul CV per questo dominio. |

## Decisione

1. **Rimandare** login e multi-utente alla **V2**: fuori scope V1.
2. **Progettare V1 pronta al multi-utente**, tramite un **data layer astratto**
   (interfaccia `Repository`): passare da storage locale a storage su backend
   dovrà essere un cambio di *implementazione*, non una riscrittura.
3. **Orientamento per V2: Supabase**, coerente con la preferenza per soluzioni
   managed e con il dominio relazionale. **Firebase scartato.** Spring Boot resta
   un'alternativa nota (valorizza la skill dell'autore) ma penalizza velocità e
   costo-zero: da riconsiderare solo se in V2 la priorità diventasse "mostrare
   competenza backend" più che "arrivare presto a un'app funzionante".

## Conseguenze

- ✅ V1 semplice e raggiungibile; multi-utente non pregiudicato.
- ✅ Con Supabase, in V2: IndexedDB diventa cache locale e il backend la fonte di
  verità (local-first con sync); Auth e sicurezza per-utente (RLS) pronte;
  il proxy TMDB può confluire in una Edge Function.
- ✅ Postgres mantiene un modello **relazionale** familiare all'autore.
- ⚠️ La decisione su Supabase è un **orientamento**, non definitiva: va
  riconfermata all'avvio di V2 (potrebbe emergere la volontà di usare Spring).
- ⚠️ Richiede disciplina in V1: rispettare davvero l'astrazione `Repository`,
  altrimenti la "reversibilità" è solo teorica.
