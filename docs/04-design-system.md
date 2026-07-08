# 04 — Design System

> **Scopo di questo documento:** definire il linguaggio visivo di UpNext —
> palette, tipografia, componenti, regole di layout — così che l'interfaccia sia
> **coerente, accattivante e documentata**, e non frutto di scelte estemporanee.
> È il riferimento a cui allinearsi quando si scrive UI.
>
> La motivazione delle scelte di fondo (component layer, mood) sta in
> [ADR-0005](./adr/0005-design-system-shadcn-cinematic-dark.md). Un mockup
> statico di riferimento è in [`design/upnext-mockup-v0.html`](./design/upnext-mockup-v0.html).

---

## 1. Direzione visiva

**Cinematic dark, poster-centrico, mobile-first.**

- **Dark-first** con **toggle** chiaro/scuro. L'app di default è scura: i poster
  risaltano e l'esperienza "respira" (riferimento: Netflix, Letterboxd).
- **Contrasto caldo/freddo** ispirato al *color grading* cinematografico
  (teal ↔ arancio): fondo near-black leggermente freddo, **un solo accento
  caldo** (ambra/oro).
- **Un accento, per le azioni.** L'accento marca solo ciò che è azione/stato
  attivo (check-in, progress, tab attiva, CTA). Tutto il resto è neutro.
- **Feeling da app nativa Android:** navigazione a **tab bar in basso**.

## 2. Stack di implementazione

| Livello | Strumento | Ruolo |
|---|---|---|
| Base utility + token | **Tailwind CSS** | Variabili CSS (tema) + utility. |
| Componenti | **shadcn/ui** (su Radix) | Componenti che "possediamo" nel progetto, accessibili e tematizzabili. |
| Icone | **lucide-react** | Set coerente. |
| Micro-interazioni | **Framer Motion** | Animazioni (check-in, transizioni, skeleton). |

Vedi [ADR-0005](./adr/0005-design-system-shadcn-cinematic-dark.md).

## 3. Design token — Tema scuro (default)

Definiti come variabili CSS (poi mappati nella config Tailwind / tema shadcn).

### Colori

| Token | Valore | Uso |
|---|---|---|
| `--bg` | `#0B0E12` | Sfondo app (near-black freddo). |
| `--bg-2` | `#0E1319` | Sfondo barre (status/tab). |
| `--surface` | `#141A21` | Card. |
| `--surface-2` | `#1B232C` | Superfici elevate / pill. |
| `--surface-3` | `#222C36` | Tracce, hover. |
| `--line` | `rgba(255,255,255,.08)` | Bordi hairline. |
| `--line-strong` | `rgba(255,255,255,.14)` | Bordi enfatizzati. |
| `--text` | `#EEF2F6` | Testo primario. |
| `--text-2` | `#9DAAB6` | Testo secondario. |
| `--text-3` | `#5C6975` | Testo hint / meta. |
| `--accent` | `#F6B24C` | **Accento** (azioni, progress, tab attiva). |
| `--accent-2` | `#E89A2E` | Accento hover/pressed. |
| `--accent-ink` | `#2A1C05` | Testo sopra l'accento. |
| `--watched` | `#3FC29A` | Stato "visto" (semantico, distinto dall'accento). |
| `--watched-bg` | `rgba(63,194,154,.14)` | Sfondo tenue "visto". |

> **Regola chiave:** l'accento e lo stato "visto" sono **due colori diversi**.
> L'accento resta un segnale d'azione; il "visto" è uno stato. Non usare l'accento
> per marcare gli episodi già visti.

### Tema chiaro (toggle)

Il tema chiaro mantiene **lo stesso accento** (`--accent`) su superfici chiare
neutre (fondo ~`#F4F1EC`, testo ~`#20242A`). I valori esatti verranno rifiniti in
fase di implementazione; il vincolo è che l'accento e il contrasto restino
leggibili in entrambi i temi.

## 4. Tipografia

- **Font:** system font stack (nessun webfont in V1 → zero costi/latenza, ottimo
  su Android). `system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`.
- **Pesi:** 400 (testo), 500 (enfasi/label), 600 (titoli). Niente pesi extra.
- **Scala indicativa:** titolo schermata 22–23px · titolo card 14px · testo 13–15px
  · meta/hint 11–12px.
- **Numeri** (episodi, date, percentuali): `font-variant-numeric: tabular-nums`
  per incolonnamento pulito.
- **Sentence case** ovunque (niente Title Case forzato nelle label UI).

## 5. Layout e componenti

### Navigazione
- **Tab bar in basso** con 4 voci: **Home** · **Cerca** · **Agenda** ·
  **Statistiche**. Tab attiva in accento.

### Componenti chiave
- **Card contenuto:** poster (radius 9px) + titolo + "prossimo episodio" +
  progress bar sottile (4px) in accento. Radius card **14px**, bordo hairline.
- **Pulsante check-in:** cerchio in **accento** con icona ✓/play. È l'azione
  primaria, deve essere immediatamente riconoscibile.
- **Dettaglio serie:** hero con backdrop sfumato, titolo, meta (anno, generi,
  stagioni), **rating a 5 stelle**, **anello di progresso** (%). Selettore
  stagioni a segmenti; lista episodi con stato **visto** (teal) / **prossimo**
  (evidenziato in accento) / da vedere (neutro).
- **CTA a piena larghezza** in accento (es. "Segna stagione come vista").
- **Agenda:** chip orizzontali con giorno + serie + episodio.

### Regole trasversali
- **Raggi:** controlli `8px`, card `14px`, pill/segmenti `99px`.
- **Skeleton loader** al posto degli spinner (coerente con gli aggiornamenti
  ottimistici — vedi [02 §7](./02-analisi-tecnica.md#7-strategia-pwa-e-offline)).
- **Micro-interazioni** (Framer Motion): il check-in si anima; transizioni
  morbide tra schermate. Rispettare `prefers-reduced-motion`.
- **Accessibilità:** contrasto leggibile in entrambi i temi; target touch ≥44px;
  focus visibile (garantito in gran parte da Radix/shadcn).

## 6. Rating

Scala **1–5 stelle** (decisa — vedi [linee-guida](./linee-guida.md)). Stelle in
accento; "vuote" in `--text-3`.

## 7. Punti aperti (design)

- 🔲 Valori esatti del **tema chiaro** (da rifinire in implementazione).
- 🔲 **Icona/logo** dell'app e set icone per il manifest PWA.
- 🔲 Eventuale **font display** dedicato per il wordmark (valutare data-URI per
  restare senza CDN; in V1 si parte col system stack).

---

*Documento vivo. I token qui definiti sono la fonte di verità del tema: quando si
implementa, la config Tailwind/shadcn deve rispecchiarli, non divergere.*
