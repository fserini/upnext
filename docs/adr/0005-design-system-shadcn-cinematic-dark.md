# ADR-0005 — Component layer (shadcn/ui) e direzione visiva "cinematic dark"

**Stato:** Accettato — 2026-07-08

## Contesto

L'app deve avere un'interfaccia **accattivante ma semplice e documentata**,
esplicitamente **non** basata su HTML/CSS "nudo". Abbiamo già Tailwind come base
(ADR-0001). Servono due decisioni: **con cosa** costruiamo i componenti e **che
aspetto** ha l'app. Vincoli: mobile-first (priorità Android), costo zero, valore
didattico e di portfolio.

## Opzioni considerate

### Layer di componenti

| Opzione | Pro | Contro |
|---|---|---|
| **shadcn/ui** (su Radix + Tailwind) | I componenti si **copiano nel progetto** → codice tuo, leggibile e documentabile; accessibile (Radix); personalizzabile a fondo; standard de facto (valore CV). | Va configurato/curato componente per componente. |
| **Mantine** | Libreria completa e pronta, tanti componenti/hook. | "Scatola chiusa": meno codice tuo da studiare, meno controllo fine sul look; meno coerente col taglio didattico. |
| **MUI** | Maturo, enorme. | Pesante, look "Material" molto riconoscibile, override verboso. |
| **Solo Tailwind a mano** | Massimo controllo. | Reinventi accessibilità e componenti → lento e rischioso; è ciò che l'autore vuole evitare. |

### Direzione visiva

Scelta **cinematic dark** (dark-first + toggle), con contrasto caldo/freddo e un
singolo accento ambra. Alternative scartate: *minimal clean* (elegante ma meno
caratterizzante per un'app di contenuti) e *warm & playful* (troppo informale per
il tono voluto).

## Decisione

- **Component layer: shadcn/ui** (su Radix UI + Tailwind), con **lucide-react**
  per le icone e **Framer Motion** per le micro-interazioni.
- **Direzione visiva: cinematic dark**, dark-first con toggle chiaro/scuro,
  accento caldo unico, poster al centro, tab bar in basso.
- I dettagli operativi (token, tipografia, componenti) vivono in
  [04-design-system](../04-design-system.md); un mockup di riferimento è in
  [`design/upnext-mockup-v0.html`](../design/upnext-mockup-v0.html).

## Conseguenze

- ✅ Interfaccia moderna e curata senza partire da zero; accessibilità di base
  garantita da Radix.
- ✅ Componenti "posseduti" → documentabili e studiabili (obiettivo didattico) e
  segnale forte sul CV (shadcn/ui è molto richiesto).
- ✅ Tema centralizzato su token: un cambio di palette non tocca i componenti.
- ⚠️ Curare i componenti uno a uno richiede disciplina (mitigato: si aggiungono
  man mano che servono, non tutti subito).
- ⚠️ La direzione dark-first impone attenzione al **tema chiaro** perché non
  resti un ripiego: va progettato con la stessa cura (punto aperto nel design
  system).
