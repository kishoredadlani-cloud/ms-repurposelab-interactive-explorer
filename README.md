# MS RepurposeLab — Off-Label & Repurposed Medicine Explorer

An educational, single-file web application for exploring **drug repurposing in multiple sclerosis**: medicines already approved for *other* conditions that show scientific evidence, biological plausibility, or clinical-trial activity for MS symptoms, neuroprotection, or myelin repair.

The focus is deliberately **not** on standard MS disease-modifying therapies. Every candidate in the catalog is a drug licensed for something else — an antihistamine, a diabetes drug, a statin, an antibiotic, an antiviral, a cough suppressant — being repositioned toward MS.

> **This is not medical advice.** It aggregates public research for informational and neurologist-discussion purposes only. Repurposed and off-label medicines must only be taken under medical supervision or inside a registered clinical trial.

## Running it

```bash
open index.html
```

No build step, no dependencies to install, no server required. `index.html` is fully self-contained and loads React, Babel, Tailwind and Lucide from CDNs at runtime.

## The five views

| View | What it does |
| --- | --- |
| **Repurposed Explorer** | Filterable grid of all candidates by MS target, original approved class and evidence tier, with search across generic name, brand, Canadian DIN and original condition. |
| **Drug Deep-Dive** | Side-by-side "original approved purpose" vs. "potential MS mechanism", live API lookups, an inline SVG mechanism diagram, and a safety and interaction risk matrix. |
| **Comparison Matrix** | Sortable table comparing up to four medicines across indication, route, evidence level, BBB penetration, safety score and Canadian availability. |
| **Candidate Evaluator** | Four-domain repurposing framework scored on 0–2 sliders, producing a composite priority tier and a 2×2 efficacy-vs-safety scatter plot. Supports custom candidates. |
| **Discussion Brief** | A printable clinic-visit brief listing shortlisted medicines, targeted symptoms, NCT trial identifiers and structured questions for a neurologist. |

## The catalog

Sixteen pre-seeded candidates, grouped by MS target domain:

- **Remyelination & myelin repair** — clemastine fumarate, metformin, bexarotene
- **Neuroprotection & progression** — alpha-lipoic acid, amiloride, simvastatin, minocycline, ibudilast
- **Fatigue & cognitive processing** — amantadine, modafinil, memantine
- **Conduction, spasticity, nerve pain & pseudobulbar affect** — dalfampridine / 4-aminopyridine, gabapentin, dextromethorphan + quinidine, baclofen, tizanidine

Negative and discontinued results are carried deliberately, not filtered out. Bexarotene is flagged as halted on toxicity, MS-SMART (amiloride) and TRIUMPHANT-MS (amantadine, modafinil) are recorded as the negative trials they were, and memantine's failed cognition result is stated as such. A tool that only showed promising findings would misrepresent the field.

### On the data

Entries are educational summaries of published research. NCT identifiers are seeded references that the live ClinicalTrials.gov lookup re-verifies.

**No Canadian DIN is hard-coded.** Each record carries a prose availability status flagged for confirmation; real DINs arrive only from the live Health Canada lookup and are then cached for search. Inventing plausible-looking drug identifiers in a medical tool is exactly the sort of thing someone might act on.

The **evidence score** (0–100) is a comparative heuristic defined by this tool — derived from trial phase, cohort size, safety profile and BBB penetration. It is not a validated clinical instrument.

## Live API integrations

Three unauthenticated public endpoints, queried client-side. No API keys are needed or stored.

| Source | Used for |
| --- | --- |
| [Health Canada Drug Product Database](https://health-products.canada.ca/api/documentation/dpd-documentation-en.html) | Canadian DINs, brand names, marketing status |
| [openFDA Drug Label API](https://open.fda.gov/apis/drug/label/) | FDA indications, boxed warnings, adverse reactions |
| [ClinicalTrials.gov API v2](https://clinicaltrials.gov/data-api/api) | Active and completed studies pairing each drug with multiple sclerosis |

The Health Canada lookup tries a brand-name match first, then falls back to the active-ingredient index to resolve drug codes — the `drugproduct` endpoint alone will not match a generic name.

Each panel degrades independently: if an endpoint rate-limits or refuses the request, that panel labels itself and shows the pre-seeded local reference instead.

## Known constraints in the embedded Claude artifact viewer

The same file is also published as a Claude artifact, where the sandbox is stricter than a local browser:

- **Cross-origin `fetch` is blocked by the artifact CSP**, so the three live lookups cannot run there and the panels fall back to seeded data. Open the page in its own browser tab for live results.
- **`window.print()` is refused**, so the brief offers a *Copy the brief as text* button alongside the print control, with a notice if the print dialog is blocked.

Neither limitation applies when `index.html` is opened directly.

## Storage

Shortlists, notes, evaluator scores, custom candidates, visit details and theme are kept in `localStorage` in the viewer's own browser. Nothing is transmitted anywhere, and no data reaches a server.
