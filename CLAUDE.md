# CLAUDE.md — Persona Forge (Healthcare Customer Discovery Tool)

## Project Overview

Persona Forge is a customer discovery tool for healthcare, health tech, medical devices, and therapy products. It generates **role-based persona sets** (not single personas) grounded in free, public, non-PHI data from US and Canadian sources, with explicit evidence vs. assumption tagging and a built-in devil's advocate disconfirmation pass.

**Primary user:** Product managers, founders, and researchers doing early-stage customer discovery in regulated healthcare contexts where the buyer ≠ user ≠ payer ≠ decider.

**Non-goals (v1):**
- Not a clinical decision support tool
- Not a HIPAA-regulated system (does not accept PHI as input)
- Not a replacement for real customer interviews — it accelerates and structures discovery, not replaces it
- Not a marketing automation or CRM tool

## Core Principles

1. **Statistical grounding, narrative synthesis.** Every persona is conditioned on real public data. The LLM does not invent prevalence, demographics, or cost figures — it retrieves them, then synthesizes around them.
2. **Roles, not individuals.** Healthcare buying involves 7 distinct roles (end user, caregiver, prescriber, economic buyer, influencer, gatekeeper, adherence enforcer). Every project generates a full stakeholder set, not a single avatar.
3. **Evidence vs. assumption transparency.** Every claim in every persona is tagged. Users see exactly what's grounded and what's synthesized. No hidden hallucination.
4. **Disconfirmation is mandatory.** Every persona set is run through a devil's advocate pass before being shown to the user. Why might this persona not exist? Why might they not buy? What are we missing?
5. **PHI stays out.** Input gating prevents users from pasting patient-identifiable data. The tool is designed to operate outside HIPAA scope.
6. **Augmentation, not replacement.** Output is a starting hypothesis for real customer interviews, with discovery questions built in.

## Architecture

### Stack

- **Frontend:** React 18 + Vite + TypeScript + Tailwind CSS
- **Backend:** Node.js + Express (or Next.js API routes — single-repo simplicity preferred)
- **Database:** SQLite via better-sqlite3 (v1); Postgres migration path documented
- **LLM:** Anthropic Claude API via official SDK (`@anthropic-ai/sdk`)
- **Data ingestion:** Standalone Node scripts on cron, populating local `evidence` tables
- **Deployment target (v1):** Local dev + optional Vercel/Railway for hosted demo

### Repo Structure

```
persona-forge/
├── CLAUDE.md                       # This file
├── README.md
├── package.json
├── .env.example                    # ANTHROPIC_API_KEY, DB_PATH
├── src/
│   ├── client/                     # React app
│   │   ├── components/
│   │   │   ├── IntakeForm.tsx
│   │   │   ├── EvidencePanel.tsx
│   │   │   ├── PersonaCard.tsx
│   │   │   ├── DisconfirmationPanel.tsx
│   │   │   ├── DiscoveryQuestions.tsx
│   │   │   └── ExportButton.tsx
│   │   ├── pages/
│   │   └── App.tsx
│   ├── server/                     # Express / Next API
│   │   ├── routes/
│   │   │   ├── intake.ts
│   │   │   ├── personas.ts
│   │   │   └── export.ts
│   │   ├── services/
│   │   │   ├── evidenceRetrieval.ts   # queries local evidence DB
│   │   │   ├── personaSynthesis.ts    # Claude call for generation
│   │   │   ├── disconfirmation.ts     # Claude call for devil's advocate
│   │   │   ├── discoveryQuestions.ts  # Claude call for interview prompts
│   │   │   └── phiGate.ts             # input scanning
│   │   ├── prompts/
│   │   │   ├── synthesis.prompt.ts
│   │   │   ├── disconfirmation.prompt.ts
│   │   │   └── discovery.prompt.ts
│   │   └── db/
│   │       ├── schema.sql
│   │       └── client.ts
│   ├── ingestion/                  # standalone data pullers
│   │   ├── brfss.ts
│   │   ├── meps.ts
│   │   ├── cms-open-data.ts
│   │   ├── cdc-places.ts
│   │   ├── statcan.ts
│   │   ├── cihi.ts
│   │   ├── healthCanada.ts
│   │   └── run-all.ts
│   └── shared/
│       ├── types.ts
│       └── roles.ts
├── data/
│   └── personaforge.db
└── tests/
```

### Data Flow

```
[User Intake]
     ↓
[PHI Gate] ── reject if PHI detected
     ↓
[Evidence Retrieval] ── query local cache → structured EvidencePacket
     ↓
[Synthesis Call] ── Claude generates 7-role PersonaSet, conditioned on EvidencePacket
     ↓
[Disconfirmation Call] ── separate Claude call attacks the PersonaSet
     ↓
[Discovery Questions Call] ── Claude generates interview script per role
     ↓
[Render + Export] ── user sees tagged personas, disconfirmation notes, interview scripts
```

## Data Sources (free, public, no PHI)

### United States

| Source | What it provides | Access | Update cadence |
|---|---|---|---|
| **CDC BRFSS** | Behavioral risk factors, chronic conditions, access-to-care; stratifiable by state and demographics | Annual public-use microdata files (CSV/SAS); CDC API for prevalence tools | Annual |
| **CDC PLACES** | Census-tract-level chronic disease and SDOH estimates | Open Data API (Socrata) | Annual |
| **AHRQ MEPS** | Healthcare utilization, expenditures, insurance, longitudinal | Public-use files (SAS/Stata/ASCII) | Annual |
| **CMS Open Data (data.cms.gov)** | Medicare provider utilization, Part D prescribing, hospital quality | Socrata API | Varies by dataset |
| **CMS Public Use Files** | Plan benefits, geographic coverage, exchange data | Direct download | Annual+ |
| **CDC NHIS** | Household health interview data | Public-use files | Annual |
| **CDC WONDER** | Mortality, natality, population estimates | Query API | Annual |
| **Healthy People 2030** | SDOH objectives and benchmarks | Open Data API | Quarterly |
| **HRSA Data Warehouse** | Provider workforce, shortage areas | Open API | Quarterly |

### Canada

| Source | What it provides | Access | Update cadence |
|---|---|---|---|
| **Statistics Canada (StatCan)** | Canadian Community Health Survey (CCHS), demographics, SDOH | Web Data Service API (free, no key) | Annual+ |
| **CIHI (Canadian Institute for Health Information)** | Hospital utilization, wait times, prescribing patterns (aggregate) | Public reports + some open datasets via CIHI Open Data | Annual |
| **Health Canada Open Data** | Drug product database, medical device licenses, adverse events | Open Government Portal (open.canada.ca) APIs | Varies |
| **Public Health Agency of Canada** | Chronic disease surveillance, infectious disease | Open Data Portal | Annual |
| **Provincial open data portals** | Ontario (data.ontario.ca), Quebec, BC, Alberta — wait times, prescribing, demographics | Per-province APIs (CKAN-based, mostly free) | Varies |
| **Canadian Chronic Disease Surveillance System (CCDSS)** | Province-stratified chronic disease prevalence | Public Health Infobase | Annual |

### Ingestion Strategy

- Each source has a dedicated ingestion script in `src/ingestion/`
- Scripts normalize into a common `evidence` schema (see below)
- Run on cron weekly (most sources update annually; weekly is overkill but keeps the pipeline warm)
- Failures are logged but non-blocking — the tool degrades gracefully if a source is stale
- Cache raw responses to disk in `data/raw/` for reproducibility

### Evidence Schema

```sql
CREATE TABLE evidence (
  id INTEGER PRIMARY KEY,
  source TEXT NOT NULL,              -- 'BRFSS', 'MEPS', 'CCHS', etc.
  source_year INTEGER NOT NULL,
  geography TEXT,                    -- ISO country + region code
  condition_code TEXT,               -- ICD-10 or condition slug
  metric_name TEXT NOT NULL,         -- 'prevalence', 'median_oop_cost', 'utilization_rate'
  metric_value REAL,
  metric_unit TEXT,                  -- '%', 'USD', 'visits/year'
  population_stratum TEXT,           -- JSON: { age_range, sex, income, insurance_type }
  sample_size INTEGER,
  confidence_interval TEXT,          -- JSON: [low, high]
  retrieved_at TEXT NOT NULL,
  source_url TEXT NOT NULL,
  source_citation TEXT NOT NULL      -- formatted citation for grounding tags
);

CREATE INDEX idx_evidence_lookup ON evidence(condition_code, geography, metric_name);
```

## The Seven Roles

Every persona set generates these seven roles. Some may collapse into one person depending on the product context — the LLM should make collapsing explicit when it happens.

1. **End user** — receives the care, takes the drug, uses the device
2. **Caregiver** — spouse, adult child, parent of pediatric patient; often de facto decision-maker
3. **Prescriber / clinician** — writes the order, owns clinical accountability
4. **Economic buyer** — pays the bill (patient, employer, payer, hospital procurement)
5. **Influencer** — referring specialist, pharmacist, nurse, patient advocacy group
6. **Gatekeeper** — prior auth, formulary committee, hospital VAC, Health Canada equivalent
7. **Adherence enforcer** — whoever ensures the therapy actually gets used over time

For each role, the persona contains:
- Name (synthetic), age, geography, brief background
- Functional, emotional, and social jobs-to-be-done
- Current alternatives and workarounds
- Decision criteria and success metrics
- Objections and friction points
- Information channels and trusted sources
- Health literacy level
- SDOH context
- Relationship to other roles in the set

## Prompt Architecture

### 1. Synthesis Prompt (high level)

```
You are a healthcare customer discovery analyst generating a role-based persona set.

CONTEXT:
- Condition / therapy area: {condition}
- Care setting: {setting}
- Payment model: {payer_model}
- Geography: {geography}
- Product hypothesis: {product_hypothesis}

EVIDENCE PACKET (use only these facts as grounded; flag everything else as assumption):
{evidence_packet_json}

TASK:
Generate a persona set covering the seven roles. For each role:
- If a role is not applicable to this product, state why and skip
- If two roles collapse into one person, state that explicitly
- For every factual claim, tag it as [grounded: <source citation>] or [assumption: <reasoning>]
- Use COM-B (Capability, Opportunity, Motivation–Behaviour) to structure motivation analysis
- Surface stigma, cultural, and SDOH factors where relevant
- Explicitly model the relationships between roles

OUTPUT FORMAT: JSON matching the PersonaSet schema (see types.ts)

CONSTRAINTS:
- Do not invent prevalence numbers, costs, or demographics — use only what's in the evidence packet
- If the evidence packet is insufficient for a claim, mark it [assumption] with reasoning
- Health literacy must be explicitly modeled (low / medium / high reading level)
- Do not generate stereotypes — generate population-grounded composites
```

### 2. Disconfirmation Prompt

```
You are a devil's advocate reviewing a persona set generated for healthcare customer discovery.

PERSONA SET:
{persona_set_json}

EVIDENCE PACKET USED:
{evidence_packet_json}

PRODUCT HYPOTHESIS:
{product_hypothesis}

TASK:
Attack this persona set. Specifically:
1. Which personas may not actually exist as described? Where does the evidence not support the synthesis?
2. Which claims tagged [grounded] are mis-cited or over-generalized from the evidence?
3. Which assumptions are most likely wrong, and what would invalidate them?
4. Who is missing from this stakeholder set? What role has been under-modeled?
5. What stigma, cultural, regulatory, or reimbursement factors have been overlooked?
6. What's the strongest argument that this product hypothesis will fail with these personas?
7. What's the single highest-leverage real-world interview to run to disconfirm the riskiest assumption?

OUTPUT: JSON with structured critiques per persona + overall blind spots + recommended disconfirming interview.

Be specific. Generic skepticism is not useful. Cite the persona attributes you're attacking.
```

### 3. Discovery Questions Prompt

```
You are a senior product researcher writing an interview guide for healthcare customer discovery.

PERSONA: {single_persona_json}
PRODUCT HYPOTHESIS: {product_hypothesis}
RISKIEST ASSUMPTIONS (from disconfirmation): {top_assumptions}

TASK:
Generate a 45-minute semi-structured interview guide with:
- 3 warm-up questions (context, current situation)
- 5 jobs-to-be-done questions (functional, emotional, social)
- 4 current-alternative questions (what they do today, why it fails)
- 3 willingness-to-pay / decision criteria questions
- 3 disconfirmation questions — explicitly designed to invalidate the riskiest assumptions
- 2 referral / network questions (who else should we talk to?)

For each question:
- Use open-ended phrasing (no leading questions)
- Note what assumption it tests
- Note what answer would surprise you

Avoid healthcare jargon unless the persona is a clinician.
```

## Evidence Tagging Conventions

Every factual claim in a persona must be tagged:

- `[grounded: BRFSS 2024, T2D adults 45-64, Ontario equivalent CCHS 2023]` — direct citation
- `[derived: extrapolated from MEPS 2023 OOP costs for similar conditions]` — reasoned extension
- `[assumption: no public data found; based on common patterns in chronic disease adherence research]` — pure synthesis, flagged

The UI renders grounded claims in one color, derived in another, assumptions in a third. Users can hover for full citation.

## PHI Input Gate

Implemented in `src/server/services/phiGate.ts`. Three layers:

1. **Regex pass** — catches SSN, MRN-like patterns, phone numbers, dates with names nearby
2. **Claude classifier** — short Haiku call: "Does this text contain any of the 18 HIPAA Safe Harbor identifiers? Return JSON: {phi_detected: bool, identifiers: [list], confidence: 0-1}"
3. **User attestation** — checkbox: "I confirm this input contains no patient-identifiable information"

If any layer flags PHI: reject the input, show a clear explanation, do not pass to synthesis.

Tool's Terms of Use must state: "This tool does not accept Protected Health Information. Users are prohibited from inputting patient-identifiable data."

## Build Order (suggested sprints)

**Sprint 1 — Foundation**
- Repo scaffold, schemas, types
- One ingestion script end-to-end (BRFSS is the easiest start — clean CSV, well-documented)
- Evidence retrieval service with a single test query

**Sprint 2 — Synthesis path**
- Intake form (structured)
- PHI gate
- Synthesis prompt + Claude integration
- Render persona set with evidence tags

**Sprint 3 — Disconfirmation + Discovery**
- Devil's advocate pass
- Discovery questions per persona
- Export to markdown/JSON

**Sprint 4 — Coverage**
- Add MEPS, CMS, StatCan, CCHS, CIHI ingestion
- SDOH layering from PLACES + StatCan
- Geography stratification

**Sprint 5 — Polish**
- Persona regeneration with locked evidence
- Saved projects, versioning
- Citation linking out to source

## Engineering Conventions

- TypeScript strict mode everywhere
- All Claude API calls go through a single wrapper that handles retries, logging, and version tagging of prompts
- Prompts are versioned constants in `src/server/prompts/` — every persona record stores the prompt version that generated it for reproducibility
- All evidence retrievals are logged with timestamp + sources used, attached to the persona record
- No `localStorage` reliance — server-side persistence only
- Tests for ingestion scripts (data shape) and prompt parsing (JSON validity) before UI tests

## Out of Scope for v1

- Real-time interview transcription and analysis (future)
- Multi-user collaboration (future)
- Integration with CRM / discovery interview tools (future)
- Real patient data ingestion under BAA (future, with Expert Determination compliance)
- French-language UI (future — given the Canadian context and your bilingual capacity, worth planning for in i18n layer)
- Mobile UI (future)

## Open Questions for the Builder

These are deliberate gaps to revisit during build:

1. Should the evidence retrieval use semantic search over evidence text, or strict structured queries? (Recommendation: structured for v1, semantic later)
2. How should we handle conflicting evidence between sources (e.g., BRFSS prevalence vs. claims-based estimates)? (Recommendation: show both, flag the conflict)
3. Should disconfirmation be a separate API call or extended thinking within the synthesis call? (Recommendation: separate — different temperature, different prompt, auditable)
4. When does this graduate from SQLite to Postgres? (Recommendation: when you have a second user or hit 1GB of evidence)

## References

- HIPAA §164.514(a)-(b) — De-identification standards
- COM-B model (Michie et al., 2011) — Behavior change framework
- Christensen, Hall, Dillon, Duncan — Jobs to Be Done in healthcare
- Cooper, Reimann, Cronin — About Face (persona methodology)
- CDC BRFSS Questionnaires and Documentation
- Statistics Canada CCHS User Guides
