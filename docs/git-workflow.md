# Git Workflow — Git Flow

> **Scopo di questo documento:** definire in modo non ambiguo come gestiamo il
> repository: modello di branching (**Git Flow**), naming, flusso delle Pull
> Request, strategia di merge, versioning e regole di protezione.
>
> Riepilogo rapido: `main` = solo rilasci (con tag SemVer) · `develop` =
> integrazione · `feature/*` → develop · `release/*` e `hotfix/*` → main + develop.

---

## 1. Perché Git Flow

Per un progetto a singolo sviluppatore Git Flow è tecnicamente "abbondante", ma
lo adottiamo **di proposito** per due motivi:

- **Didattico:** esercitare per intero un modello di branching professionale.
- **Portfolio:** una storia di branch, PR e release ordinata racconta *come si
  lavora*.

## 2. Branch permanenti

| Branch | Ruolo | Regole |
|---|---|---|
| **`main`** | Solo codice **rilasciato**. Ogni merge = una versione, con **tag** SemVer (es. `v1.0.0`). | Nessuno sviluppo diretto. Ci arriva solo da `release/*` o `hotfix/*`. |
| **`develop`** | Ramo di **integrazione**: il "prossimo rilascio in costruzione". | Ci arrivano le `feature/*` completate (via PR). |

## 3. Branch temporanei

| Prefisso | Nasce da | Rientra in | Poi |
|---|---|---|---|
| **`feature/*`** | `develop` | `develop` (PR, squash) | si elimina |
| **`release/*`** | `develop` | `main` **e** `develop` | si elimina, con tag su `main` |
| **`hotfix/*`** | `main` | `main` **e** `develop` | si elimina, con tag su `main` |

### Naming dei branch

- **Feature:** `feature/fase-<numero>-<nome-feature>`
  - Esempi: `feature/fase-0-setup`, `feature/fase-1-proxy-tmdb`,
    `feature/fase-3-tracking-progressi`.
- **Release:** `release/<versione>` — es. `release/1.0.0`.
- **Hotfix:** `hotfix/<versione>` — es. `hotfix/1.0.1`.

## 4. Flusso di una feature (quotidiano)

```
develop
   └─▶ feature/fase-N-nome        (git checkout -b feature/... develop)
          · sviluppo + test
          · push su origin
          · PR verso develop
          · merge SOLO se testata e funzionante  →  Squash & merge
   ◀─────┘
   └─ elimina il branch feature (locale e remoto)
   └─ prossima fase
```

Comandi tipici:

```bash
git checkout develop && git pull
git checkout -b feature/fase-1-proxy-tmdb
# ...lavoro, commit atomici...
git push -u origin feature/fase-1-proxy-tmdb
# apri la PR verso develop (gh pr create --base develop)
# dopo il merge:
git checkout develop && git pull
git branch -d feature/fase-1-proxy-tmdb
git push origin --delete feature/fase-1-proxy-tmdb
```

**Regola d'oro:** una feature entra in `develop` **solo se testata e
funzionante**. Niente merge di lavoro incompleto.

## 5. Flusso di release

Quando `develop` raggiunge uno stato rilasciabile:

```bash
git checkout -b release/1.0.0 develop
# solo rifiniture/bugfix di release, bump versione, changelog
git checkout main && git merge --no-ff release/1.0.0
git tag -a v1.0.0 -m "Release 1.0.0"
git checkout develop && git merge --no-ff release/1.0.0
git branch -d release/1.0.0
git push origin main develop --tags
```

## 6. Flusso di hotfix

Per un bug urgente su ciò che è già in `main`:

```bash
git checkout -b hotfix/1.0.1 main
# fix
git checkout main && git merge --no-ff hotfix/1.0.1
git tag -a v1.0.1 -m "Hotfix 1.0.1"
git checkout develop && git merge --no-ff hotfix/1.0.1
git branch -d hotfix/1.0.1
```

## 7. Pull Request

- Ogni `feature/*` rientra in `develop` **tramite PR** (mai push diretto).
- **Self-review:** rileggere il diff nella PR prima di mergiare.
- Descrizione della PR: cosa fa, perché, come è stata testata.
- **Strategia di merge: Squash & merge** → ogni PR diventa **un commit pulito**
  su `develop`. Storia lineare e leggibile.

## 8. Commit — Conventional Commits

Formato: `tipo: descrizione breve` (in italiano).
Tipi: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`.
Esempi: `feat: check-in episodio`, `docs: analisi tecnica`, `fix: calcolo % completamento`.

## 9. Versioning — SemVer

Formato `MAJOR.MINOR.PATCH`. Durante la costruzione di V1 usiamo versioni
**`0.y.z`** (fase di sviluppo iniziale: l'app funziona ma è incompleta), poi
`1.0.0` a scope V1 completo.

**Punti di release previsti** (adattabili — vedi
[03-piano-di-esecuzione](./03-piano-di-esecuzione.md)):

| Versione | Quando | Contenuto |
|---|---|---|
| `v0.1.0` | fine Fase 3 | Cuore funzionante: cerca → aggiungi → check-in → progresso. |
| `v0.2.0` | fine Fase 5 | Agenda uscite, rating, statistiche. |
| `v1.0.0` | fine Fase 7 | V1 completa: PWA/offline + rifinitura. |

> Motivazione della scelta "release incrementali 0.x" invece di una sola release
> finale: fa **usare davvero** il flusso `release/*` più volte (didattico),
> produce una storia di tag espressiva (portfolio) e rende la PWA installabile
> già a metà percorso.

## 10. Protezione dei branch (ATTIVA)

Regole attualmente **attive** su GitHub (impostate via `gh api`):

- `main` e `develop`: **no push diretto**, modifiche **solo via PR** — vale
  **anche per gli admin** (`enforce_admins`).
- **No force-push** e **no cancellazione** dei due branch.
- **Storia lineare** obbligatoria (coerente con lo squash merge).
- Repo in **squash-only** (disabilitati merge-commit e rebase-merge) con
  **eliminazione automatica** dei branch dopo il merge.
- 🔲 **Da aggiungere** quando ci sarà la **CI** (lint + test + build): richiedere
  che i check siano **verdi** prima del merge (previsto dalla Fase 0/1 in poi).

---

*Documento vivo. Se il workflow cambia, aggiornare qui e riflettere in
[linee-guida.md](./linee-guida.md).*
