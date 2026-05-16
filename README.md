# SF Compensation Implementation – ESA

> Repository di governance e delivery per l'implementazione del modulo **SAP SuccessFactors Compensation** presso **ESA**.
> Owner: **Anna Stefan** — Senior Technical Manager · SuccessFactors

> ⚠️ **Stato del documento:** *early-stage discovery*. Molti campi sono marcati `TBD` o flaggati come *open question*. Questo è voluto: il README serve anche come **discovery checklist** per la fase **Explore**. Ogni `TBD` deve diventare una decisione presa (e tracciata in `02-explore/decisions/`) prima del freeze del blueprint.

---

## 1. Project Overview

| | |
|---|---|
| **Cliente** | ESA |
| **Modulo principale** | SF Compensation — **template Compensation multi-componente** (merit/lump sum + promozione + bonus in un unico worksheet) |
| **Moduli collaterali / dipendenze** | Employee Central (source di anagrafica e salary), Performance & Goals (rating import), Reporting/Stories + **Insights** *(scope da confermare — OQ-02)* |
| **Sistema downstream** | **SAP HCM on-prem** come payroll target (SF Comp è master della decisione retributiva, SAP riceve i risultati finali) |
| **Metodologia** | SAP Activate (Prepare → Explore → Realize → Deploy → Run) |
| **Go-live target** | TBD |
| **Compensation cycle target** | TBD (placeholder: FY26) |
| **Country scope** | IT confermato · EMEA / Global da confermare |
| **Lingue UI / Statements** | TBD |

---

## 2. Scope

### ✅ Confirmed in scope

- **Template Compensation multi-componente** — un unico worksheet che gestisce in modo coordinato:
  - merit increase / lump sum / aumento promozionale
  - promotion (con cambio paygrade / job)
  - bonus (target + payout)
  - (LTI/equity fuori dal template — vedi Out of scope)

- **Planner assignment con regola matrix/regular manager** (regola di business confermata):
  > Se il dipendente ha un **matrix manager** valorizzato in EC → appare nel **worksheet del matrix manager**. Se non lo ha → ricade nel worksheet del **regular line manager** secondo gerarchia standard.
  >
  > ⚠️ Questo è **worksheet assignment**, non route map: riguarda *chi pianifica* il dipendente, non chi *approva*. La route map (approval flow) è una decisione successiva e separata.
  >
  > → diventerà `ADR-001 — Planner assignment matrix/regular manager`.

- **Custom Compensation Statement (PDF)** — layout custom richiesto dal cliente

- **Integrazione Performance → Compensation** — import del rating annuale come input per merit/bonus guidelines

- **Integrazione Compensation → SAP HCM on-prem (payroll)** — export dei risultati finali

- **Reporting** — Stories in People Analytics + standard reports + **Insights** *(livello di adattamento da definire — OQ-02)*

### 🟡 In scope ma da dettagliare in Explore

- **Bonus calculation** — formula tipo `target × business modifier × individual modifier` da confermare con Reward (OQ-03)
- **Eligibility rules & guidelines** — popolazione eligibile, segmentazioni, matrici merit/bonus (OQ-04)
- **Budget management** — vedi paragrafo seguente, è il punto più aperto
- **Integrazione EC ↔ Compensation** — campi minimi confermati (anagrafica, salary, FTE, currency, **matrix manager**, **line manager**); resto da specificare in IDD (OQ-05)
- **Route map (approval flow)** — la regola di approvazione *dopo* la pianificazione non è ancora definita (segue il matrix manager → suo line manager? oppure sempre la line gerarchia standard a prescindere da chi ha pianificato?) (OQ-13)

### 🔴 Punto di design aperto — Budget in "numeri", non in valuta

Il cliente **non gestisce il budget in euro**, ma in **unità numeriche** (punti / quote / share — esatta semantica TBD).
Questo impatta:
- modello dati nel template SF (campo `BUDGET` con `unit ≠ currency`?)
- visualizzazione per il manager (no simbolo €, no totali in valuta)
- traduzione numero → importo monetario: *dove* avviene (SF prima dell'export? SAP payroll a valle?) e con *quale regola* (coefficiente fisso? per range? per livello?)

Diventerà **`ADR-002` — Budget unit model** ed è probabilmente il design block #1 da chiudere in Explore.

### ❌ Out of scope

- Localizzazioni payroll-specifiche (gestite lato SAP HCM on-prem)
- Variable Pay module separato (il bonus resta dentro il template Compensation)
- Long Term Incentives / Equity (fuori dal template multi-componente — TBD se servirà un canale separato)
- Total Compensation Statement separato (non c'è un secondo PDF aggregatore oltre al custom Comp Statement già in scope)

---

## 3. <a name="open-questions"></a>Open Questions / Discovery Backlog

| # | Domanda | Owner risposta | Target risoluzione | Status |
|---|---|---|---|---|
| ~~OQ-01~~ | ~~"Total Compensation": statement (PDF) o template?~~ | — | — | ✅ **Closed** — confermato: template Compensation multi-componente (merit + promozione + bonus) |
| OQ-02 | Insights: scope = configurazione base out-of-the-box o adattamento custom? Licensing già attivato? | Tech Lead + SAP | Pre-Explore | Open |
| OQ-03 | Formula bonus: conferma `target × business mod × individual mod` o variante (es. moltiplicativa vs additiva, weight rating, cap/floor)? | Reward | Workshop Explore #2 | Open |
| OQ-04 | Eligibility rules: criteri (hire date, contract type, FTE threshold, performance rating, status) | HR Business + Reward | Workshop Explore #2 | Open |
| OQ-05 | Mapping EC → Comp: lista campi (incl. matrix manager attribute, line manager, country, paygrade, salary range) e refresh frequency | Functional + EC team cliente | Workshop Explore #3 | Open |
| OQ-06 | Budget unit: nome ufficiale dell'unità, regola di conversione a valuta, dove avviene la conversione | Reward + Payroll IT | ADR-002 in Explore | Open |
| OQ-07 | **Planner assignment — edge case e freeze policy**: (a) cosa accade se il matrix manager cambia mid-cycle? (b) cosa se il matrix manager non è eligibile come planner (esterno alla popolazione, inattivo)? (c) cosa se matrix manager = line manager? (d) qual è la **freeze policy** del planner dopo l'apertura del ciclo? | Functional Lead | ADR-001 in Explore | Open |
| OQ-08 | Comp Statement custom: contenuti minimi richiesti, lingue, canale di distribuzione (PDF in EC, mail, portal cliente) | Sponsor + CM | Workshop Explore #4 | Open |
| OQ-09 | Country scope finale: IT only, EMEA, Global — impatta currency, locale, compliance | Sponsor | Pre-Explore (impatta charter) | Open |
| OQ-10 | Go-live target e compensation cycle target (allineamento al ciclo retributivo reale del cliente) | Sponsor + Anna | Pre-Explore | Open |
| OQ-11 | **Implementazione tecnica del planner assignment**: opzione A (campo EC standard letto dal template) · opzione B (UDF / Employee Export caricato nel template) · opzione C (business rule in EC che popola un campo "effective planner" derivato). Trade-off: A = semplice ma vincolato a un campo EC, B = flessibile ma offline, C = pulito ma richiede maturità EC. | Tech Lead + Functional | ADR-001 in Explore | Open |
| OQ-12 | **Disaccoppiamento futuro merit / bonus cycle**: il cliente prevede in futuro di gestire merit e bonus in cicli separati (con date e route map diverse)? Se sì, un template multi-componente unico potrebbe diventare un vincolo da rivedere. | Sponsor + Reward | Pre-Explore | Open |
| OQ-13 | **Route map (approval flow)**: dopo che il planner (matrix o regular) ha pianificato, l'approvazione segue (a) la line gerarchia del planner stesso, (b) sempre la line gerarchia standard del dipendente a prescindere da chi ha pianificato, (c) regola ibrida? | Functional Lead | Workshop Explore #1 | Open |

> Queste sono il **minimum viable set**: rispondere a queste prima di firmare il blueprint riduce drasticamente il rischio CR in Realize.

---

## 4. RACI di alto livello

| Workstream | Responsible | Accountable | Consulted | Informed |
|---|---|---|---|---|
| Project Management | Anna Stefan | Sponsor ESA | PMO cliente | Steering |
| Compensation Design | Functional Lead | Anna | HR Business, Reward | Steering |
| Technical / Integration | Tech Lead | Anna | EC team, SAP HCM payroll team | — |
| Testing & UAT | Test Lead | Functional Lead | Key users | Steering |
| Change & Training | CM Lead | Sponsor ESA | HRBP | All employees |
| Cutover & Hypercare | Anna | Anna | Tutti i lead | Steering |

> Da popolare con nomi reali in `01-prepare/team-onboarding.md` dopo il kick-off.

---

## 5. Repository Structure

```
.
├── 01-prepare/              # Project charter, kick-off, team onboarding
├── 02-explore/
│   ├── workshops/           # Verbali workshop di design
│   ├── blueprint/           # Design document funzionale
│   ├── decisions/           # ADR (Architecture/Design Decision Records)
│   └── requirements/        # User stories, requisiti firmati
├── 03-realize/
│   ├── configuration/       # CWB, XML templates esportati da Provisioning
│   ├── integration/         # IDD, mapping EC→Comp, mapping Comp→SAP, iFlow specs
│   ├── data-migration/      # Template, mapping, log di load
│   └── testing/
│       ├── unit/
│       ├── sit/             # System Integration Test
│       ├── uat/             # User Acceptance Test
│       └── parallel-run/    # Parallel cycle vs sistema as-is
├── 04-deploy/
│   ├── cutover/             # Cutover plan, runbook, rollback
│   ├── training/            # Materiali EM, key user, end-user
│   └── go-live-checklist.md
├── 05-run/
│   ├── hypercare/           # Ticket log, daily standup notes
│   └── knowledge-transfer/  # Handover a BAU / AMS
├── governance/
│   ├── raid/                # Risks, Assumptions, Issues, Dependencies log
│   ├── status-reports/      # Weekly status (PPTX/MD)
│   ├── steering/            # Pre-read e minute steering committee
│   ├── change-requests/     # CR formali con impact assessment
│   └── claude-project-setup.md  # Config del Claude Project di supporto al PMO
├── references/              # Estratti rilevanti da SAP Help / SF Community (pubblici)
├── templates/               # Template riusabili (RAID, ADR, status, CR…)
└── README.md
```

---

## 6. Key Artifacts (deliverable contrattuali)

| # | Artifact | Phase | Owner | Status |
|---|---|---|---|---|
| 1 | Project Charter | Prepare | Anna | TBD |
| 2 | Configuration Workbook (CWB) | Explore→Realize | Functional Lead | — |
| 3 | Functional Design Document | Explore | Functional Lead | — |
| 4 | Integration Design Document (IDD) — EC↔Comp e Comp→SAP | Explore | Tech Lead | — |
| 5 | **ADR-001 Planner assignment matrix/regular manager** | Explore | Functional Lead | — |
| 6 | ADR-002 Budget unit model (numero → valuta) | Explore | Tech Lead + Reward | — |
| 7 | Custom Comp Statement design (PDF) | Explore→Realize | Functional Lead | — |
| 8 | Test Strategy & Test Plan | Realize | Test Lead | — |
| 9 | UAT Sign-off | Deploy | Sponsor ESA | — |
| 10 | Cutover Plan | Deploy | Anna | — |
| 11 | Training Plan & Materials | Deploy | CM Lead | — |
| 12 | Go-live Approval | Deploy | Steering | — |
| 13 | Hypercare Exit Report | Run | Anna | — |

---

## 7. Conventions

### Branching
- `main` — protetto, solo PR approvate
- `feature/<workstream>-<short-desc>` — es. `feature/config-merit-guidelines`
- `release/<phase>-<date>` — es. `release/explore-2026-06`

### Document versioning
- File versionati nel nome: `IDD_v0.3_draft.docx` durante review
- Versione finale: `IDD_v1.0.docx` solo dopo sign-off
- Modifiche post sign-off → Change Request formale in `governance/change-requests/`

### Naming
- Workshop: `WS_YYYYMMDD_<topic>.md`
- ADR: `ADR-NNN_<short-title>.md` (numerazione progressiva, formato MADR)
- Status report: `STATUS_YYYY-WW.md` (settimana ISO)
- RAID entries: `RAID-NNN` con prefisso `R/A/I/D`
- Open Questions (discovery): `OQ-NN` come tracciate in questo README, migrate poi a `02-explore/decisions/` quando risolte

### Commits
- Conventional Commits: `feat:`, `fix:`, `docs:`, `chore:`
- Reference a ID di RAID, OQ o CR quando applicabile

---

## 8. Working with Claude on this project

Questo progetto è supportato da un **Claude Project** dedicato che funge da co-pilot strategico per il PMO.

Vedi `governance/claude-project-setup.md` per:
- Custom instructions del Project
- Documenti caricati come Project Knowledge
- Workflow tipo: status report drafting, RAID review, blueprint critique, ADR drafting, preparazione steering

### Vincoli di compliance / fonti documentali
- **Nessun documento interno ESA** può essere caricato in Claude o committato pubblicamente.
- Le **uniche fonti documentali** accessibili a Claude sono:
  - Documentazione pubblica **SAP Help Portal** ([help.sap.com](https://help.sap.com))
  - **SAP SuccessFactors Community**
  - Note rese pubbliche da SAP (KBA, guide)
- Eventuali esempi di dati nei prompt sono **anonimizzati o sintetici**.

---

## 9. Contact

| Ruolo | Nome | Email |
|---|---|---|
| Senior Technical Manager | Anna Stefan | `ana.stefan9795@gmail.com` *(verificare se mantenere personal email o passare a email aziendale per repo)* |
| Sponsor cliente ESA | TBD | TBD |
| Functional Lead | TBD | TBD |
| Tech Lead | TBD | TBD |

---

## Changelog

| Data | Versione | Modifiche principali |
|---|---|---|
| 2026-05-16 | v0.2 | Correzione semantica: `route map` → `planner assignment` (worksheet); ADR-001 rinominato; OQ-01 chiuso (Total Comp template multi-componente confermato); OQ-07 riformulato con edge case e freeze policy; aggiunte OQ-11 (implementazione tecnica planner), OQ-12 (disaccoppiamento futuro merit/bonus), OQ-13 (route map approval flow). |
| 2026-05-16 | v0.1 | Versione iniziale basata su discovery iniziale cliente ESA. |

---

_Last updated: 2026-05-16 · Maintainer: Anna Stefan_
