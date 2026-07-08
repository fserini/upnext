# 01 — Analisi Funzionale

> **Scopo di questo documento:** descrivere *cosa* fa il sistema dal punto di
> vista dell'utente, indipendentemente da *come* è realizzato (il "come" sta
> nella [02-analisi-tecnica](./02-analisi-tecnica.md)). Qui vivono requisiti,
> user stories e casi d'uso.

---

## 1. Glossario (linguaggio comune)

Definiamo i termini una volta sola, per usarli in modo coerente ovunque.

| Termine | Significato |
|---|---|
| **Titolo** | Un contenuto tracciabile: una **serie TV** o un **film**. |
| **Serie** | Contenuto strutturato in *stagioni* → *episodi*. |
| **Film** | Contenuto singolo, senza stagioni/episodi. |
| **Stagione** | Raggruppamento di episodi di una serie (Season 1, 2, …). |
| **Episodio** | Singola puntata di una serie, con numero, titolo, data di uscita. |
| **Check-in** | Azione di segnare un episodio (o un film) come **visto**. |
| **Watchlist** | Lista dei titoli che l'utente vuole guardare ("da vedere"). |
| **In corso** | Serie iniziate ma non ancora completate. |
| **Progresso** | Quanti episodi visti su totale; qual è il "prossimo episodio". |
| **Agenda / Calendario** | Vista delle prossime uscite delle serie seguite. |
| **TMDB** | Fonte esterna dei metadati (poster, trame, elenco episodi, date). |

## 2. Attori

- **Utente** — l'unica persona che usa l'app (in V1 è mono-utente, senza login).
- **TMDB** *(sistema esterno)* — fornisce i metadati dei titoli.

## 3. Requisiti funzionali (RF)

Numerati per poterli richiamare (es. nel piano di esecuzione e nei test).

### Ricerca e scoperta
- **RF-01** — L'utente può cercare un titolo (serie o film) per nome.
- **RF-02** — L'utente può vedere la scheda di un titolo (poster, trama, anno,
  per le serie: elenco stagioni ed episodi).

### Gestione liste
- **RF-03** — L'utente può aggiungere un titolo alla **Watchlist**.
- **RF-04** — L'utente può aggiungere una serie tra quelle che **sta seguendo**.
- **RF-05** — L'utente può rimuovere un titolo dalle proprie liste.

### Tracking progressi
- **RF-06** — L'utente può fare **check-in** di un episodio (segnarlo visto).
- **RF-07** — L'utente può segnare come visti tutti gli episodi di una stagione
  in un colpo solo *(comodità)*.
- **RF-08** — L'utente può annullare un check-in (segnare "non visto").
- **RF-09** — Il sistema mostra il **prossimo episodio da vedere** per ogni serie
  in corso.
- **RF-10** — Il sistema mostra la **percentuale di completamento** di ogni serie.
- **RF-11** — L'utente può fare check-in di un **film** (visto / non visto).

### Rating personale
- **RF-17** — L'utente può assegnare un **voto personale** a un titolo visto
  (serie o film). *(Scala da definire in fase tecnica: es. 1–5 stelle o 1–10.)*
- **RF-18** — L'utente può modificare o rimuovere un voto dato.

### Agenda uscite
- **RF-12** — Il sistema mostra un **calendario** delle prossime uscite degli
  episodi delle serie seguite.

### Statistiche
- **RF-13** — Il sistema mostra statistiche personali di base: numero di episodi
  visti, numero di serie/film, tempo totale guardato (stimato dalla durata).

### Persistenza e offline
- **RF-14** — Tutti i dati personali dell'utente sono **salvati localmente** e
  restano disponibili tra un avvio e l'altro.
- **RF-15** — Le funzioni che non richiedono nuovi dati da TMDB (consultare le
  proprie liste, fare check-in) funzionano **offline**.

### Installazione
- **RF-16** — L'app è **installabile** come PWA sul dispositivo (priorità Android).

## 4. Requisiti non funzionali (RNF)

- **RNF-01 — Costo:** esercizio a costo zero (solo tier gratuiti).
- **RNF-02 — Offline-first:** l'app si apre e mostra i dati locali senza rete.
- **RNF-03 — Performance:** apertura rapida; interazioni (check-in) percepite
  come istantanee (aggiornamento ottimistico dell'interfaccia).
- **RNF-04 — Sicurezza segreti:** la API key di TMDB non è mai esposta nel client
  (vedi [ADR-0003](./adr/0003-metadati-tmdb-e-proxy-serverless.md)).
- **RNF-05 — Manutenibilità:** codice tipizzato (TypeScript) e organizzato per
  funzionalità; decisioni tracciate negli ADR.
- **RNF-06 — Evolvibilità:** architettura pronta al multi-utente (V2) senza
  riscrittura (data layer astratto).
- **RNF-07 — Internazionalizzazione (i18n):** interfaccia disponibile in
  **italiano e inglese**; le stringhe non sono hard-coded ma passano da un sistema
  di traduzione. I contenuti TMDB sono richiesti nella lingua attiva dove
  disponibili.

## 5. User stories principali

Formato: *Come [ruolo], voglio [azione], così che [beneficio]*.

- **US-1** — Come utente, voglio **cercare una serie** e aggiungerla a quelle che
  seguo, così che l'app sappia cosa sto guardando.
- **US-2** — Come utente, voglio **segnare un episodio come visto** con un tocco,
  così che il mio progresso resti aggiornato senza fatica.
- **US-3** — Come utente, voglio vedere **qual è il prossimo episodio** da
  guardare, così da riprendere senza dover ricordare dove ero rimasto.
- **US-4** — Come utente, voglio una **watchlist**, così da parcheggiare i titoli
  che voglio guardare più avanti.
- **US-5** — Come utente, voglio vedere **quando escono i prossimi episodi**
  delle serie che seguo, così da non perdermi le novità.
- **US-6** — Come utente, voglio che l'app **funzioni offline** e sia
  **installata** sul telefono, così da usarla come un'app nativa.
- **US-7** — Come utente, voglio vedere qualche **statistica** sul mio "storico",
  così da avere un colpo d'occhio sulle mie abitudini.

## 6. Casi d'uso (flussi principali)

### UC-1 — Iniziare a seguire una serie
1. L'utente apre la ricerca e digita il nome della serie.
2. Il sistema interroga TMDB e mostra i risultati.
3. L'utente seleziona la serie → vede la scheda con stagioni ed episodi.
4. L'utente sceglie "Segui questa serie".
5. Il sistema salva la serie tra quelle in corso (in locale) e la include
   nell'agenda uscite.

### UC-2 — Check-in di un episodio
1. Dalla schermata della serie (o dalla home "da vedere"), l'utente tocca
   "visto" sull'episodio corrente.
2. Il sistema aggiorna **immediatamente** l'interfaccia (aggiornamento ottimistico).
3. Il sistema persiste il check-in in locale.
4. Il progresso e il "prossimo episodio" si aggiornano di conseguenza.

### UC-3 — Consultare l'agenda uscite
1. L'utente apre la vista Calendario/Agenda.
2. Il sistema mostra, ordinate per data, le prossime uscite degli episodi delle
   serie seguite (dati presi/cachati da TMDB).

### UC-4 — Uso offline
1. L'utente apre l'app senza connessione.
2. Il sistema mostra le liste e i progressi dai dati locali.
3. L'utente può fare check-in; le modifiche restano salvate in locale.
   *(In V1, senza backend, non c'è nulla da "sincronizzare": il locale è la
   fonte di verità. La sincronizzazione arriverà in V2.)*

## 7. Regole di dominio (comportamenti attesi)

- Una serie è **"in corso"** finché ha almeno un episodio non visto tra quelli
  già usciti; diventa **"completata"** quando tutti gli episodi usciti sono visti.
- Il **"prossimo episodio"** è il primo episodio non visto in ordine
  cronologico (stagione, poi numero episodio).
- Gli episodi **non ancora usciti** non contano nel calcolo del completamento
  (una serie in onda può essere "in pari" pur non essendo "finita").

## 8. Domande aperte (funzionali)

- ✅ **Serie + film in V1** — deciso (RF-11 confermato in scope).
- ✅ **Rating personale in V1** — deciso (RF-17/RF-18).
- ✅ **i18n IT+EN in V1** — deciso (RNF-07).
- ✅ **Notifiche uscite:** nessuna in V1, solo agenda in-app (RF-12). Push → V2.
- 🔲 **Scala del voto:** 1–5 stelle o 1–10? (Da chiudere in fase tecnica.)
- 🔲 **Import da TV Time** (se offrono un export dei dati): interessante per gli
  utenti orfani, ma verosimilmente V2 (richiede login/multi-utente per avere
  senso su larga scala). Da segnare come idea.

---

*Documento vivo. Ogni nuova funzionalità concordata va aggiunta come RF/US e, se
comporta una scelta tecnica non ovvia, accompagnata da un ADR.*
