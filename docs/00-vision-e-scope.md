# 00 — Vision & Scope

> **Scopo di questo documento:** fissare *perché* costruiamo l'app, *per chi*, e
> soprattutto tracciare il **confine** tra ciò che entra nella prima versione
> (V1) e ciò che rimandiamo. È il documento che, in caso di dubbio su "lo faccio
> o no?", dà la risposta.

---

## 1. Visione

Creare un **tracker personale di serie TV e film** — un "fac-simile" delle
funzionalità di base di [TV Time](https://www.tvtime.com/) — che permetta di
sapere sempre *cosa sto guardando, a che punto sono e cosa esce prossimamente*,
funzionando bene anche offline e senza costi di esercizio.

L'app nasce da un bisogno concreto: TV Time sta per chiudere, lasciando i suoi
utenti (incluso l'autore) senza uno strumento equivalente.

## 2. Obiettivi del progetto

Questo progetto ha **tre obiettivi paralleli**, ed è importante tenerli tutti a
mente perché a volte guidano scelte diverse:

1. **Prodotto** — avere un tracker realmente usabile per uso personale.
2. **Portfolio / CV** — l'autore è uno sviluppatore (background **Java Spring**);
   il progetto deve mostrare capacità di progettazione full-stack, decisioni
   architetturali motivate e codice pulito.
3. **Didattico** — il codice e la documentazione devono essere chiari e
   *studiabili*, così da consolidare l'apprendimento (in particolare sul
   frontend moderno, meno familiare all'autore rispetto al backend).

> 💡 **Regola di arbitraggio:** quando due obiettivi confliggono, l'ordine di
> priorità è **Prodotto finito > Qualità didattica > Ambizione tecnica**. Meglio
> un'app piccola e *completata* che una ambiziosa e mai finita.

## 3. Utente target

- **V1:** un singolo utente — l'autore. L'app "appartiene a chi possiede il
  dispositivo", non c'è concetto di account.
- **Futuro:** eventuali altri utenti (numero indicativo, non un requisito
  vincolante) che vogliano un'alternativa a TV Time.

## 4. Vincoli di progetto

| Vincolo | Descrizione |
|---|---|
| **Costo zero** | Nessun costo di esercizio: solo tier gratuiti (hosting, API, DB). |
| **Piattaforma** | PWA installabile. **Priorità Android**; iOS come porting successivo. |
| **Offline** | L'uso base deve funzionare senza connessione (offline-first). |
| **Dati contenuti** | Non costruiamo un DB di serie/film da zero: usiamo **TMDB**. |

## 5. Scope — V1 (in scope)

Ciò che la **prima versione** deve fare:

- 🔍 **Ricerca** di serie TV **e film** (tramite TMDB).
- ➕ **Aggiungere** un titolo alle proprie liste.
- 📺 **Tracking progressi serie:** segnare episodi come visti, vedere a che punto
  si è (episodio corrente / prossimo da vedere / percentuale completamento).
- 🎬 **Tracking film:** segnare un film come visto / non visto.
- ⭐ **Rating personale:** dare un voto ai titoli visti.
- 📝 **Watchlist** ("da guardare").
- 📅 **Calendario/Agenda uscite:** quando escono i prossimi episodi delle serie
  seguite (vista *in-app*, senza notifiche push).
- 📊 **Statistiche personali di base** (es. numero episodi visti, tempo totale,
  voti dati).
- 🌐 **Interfaccia multilingua (i18n):** italiano e inglese.
- 💾 **Persistenza locale** offline-first (i dati restano sul dispositivo).
- 📲 **Installabilità PWA** su Android.

## 6. Fuori scope — V1 (esplicitamente NON in scope)

Tenuto fuori dalla V1 *di proposito*, per garantire di arrivare a un'app
completata:

- ❌ **Funzionalità social / community** (commenti, reazioni, amici, feed). È la
  parte più complessa di TV Time. → candidata a una V-futura.
- ❌ **Login e multi-utente.** → vedi V2.
- ❌ **Sincronizzazione tra dispositivi.** Conseguenza diretta dell'assenza di
  account: i dati vivono su un solo dispositivo. → vedi V2.
- ❌ **Notifiche push** per le nuove uscite (dipendono da un backend). In V1 le
  uscite si consultano solo tramite l'**agenda in-app**. → V2.

## 7. Evoluzioni future (V2 e oltre)

Registrate qui per non perderle, **senza** che influenzino lo sviluppo di V1.

### V2 — Multi-utente

- 👤 **Login**, con due modalità desiderate:
  - email + password;
  - **accesso con credenziali Google** (OAuth).
- ☁️ **Backend managed** per dati centralizzati: scelta orientativa
  **Supabase** (Postgres + Auth). Vedi
  [ADR-0004](./adr/0004-backend-multiutente-rimandato-v2-supabase.md).
- 🔄 **Sync tra dispositivi:** IndexedDB diventa cache locale, il backend è la
  fonte di verità (local-first con sincronizzazione).

### V-futura — Social

- Commenti/reazioni per episodio, amici, feed di attività.

> ⚠️ **Nota architetturale fondamentale:** anche se il multi-utente è in V2, la
> V1 va progettata con un **data layer astratto** (interfaccia `Repository`), in
> modo che passare da "storage locale" a "storage su backend" sia un cambio di
> implementazione e **non** una riscrittura. Vedi
> [02-analisi-tecnica](./02-analisi-tecnica.md).

## 8. Domande aperte

Decisioni prese il 2026-07-08 (chiuse ✅), residue da decidere (🔲):

- ✅ **Scope contenuti V1:** serie TV **e** film.
- ✅ **Rating personale:** incluso in V1.
- ✅ **Lingua interfaccia:** **entrambe** (i18n: italiano + inglese).
- ✅ **Notifiche uscite:** nessuna push in V1, solo agenda in-app (push → V2).
- ✅ **Nome dell'app: UpNext.**

---

*Documento vivo — aggiornare quando lo scope cambia. Le decisioni tecniche
motivate vanno negli [ADR](./adr).*
