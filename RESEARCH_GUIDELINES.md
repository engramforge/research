# EngramForge Engineering Research Guidelines

**Applicable to:** All pilot studies, engineering proofs, and technical publications  
**Maintained by:** Engineering Leadership  
**Version:** 1.3 — December 2026  
**Canonical location:** [engramforge/research/RESEARCH_GUIDELINES.md](https://github.com/engramforge/research/blob/main/RESEARCH_GUIDELINES.md)  
**Ratification:** EF-R01–EF-R08 ratified 2026-12-11. Effective upon adoption of this revision; no execution or deployment authorized.

---

## Purpose

This document establishes standards for how EngramForge engineers design, execute, document, and present empirical investigations conducted during platform development. These guidelines exist to ensure:

- Consistency across publications from different teams and projects
- Statistical rigor appropriate to our claims
- Honest positioning of our work relative to the broader field
- Protection of proprietary information while sharing useful methodology
- Reduced cognitive load for readers moving between our publications

All published engineering studies must follow these guidelines before release.

---

## 1. Research Lifecycle

Every investigation follows a five-phase cycle rooted in standard scientific method, adapted for systems engineering:

Observe → Hypothesize → **Gate A: ratify and qualify** → Test → Analyze → **Gate B: binding disposition** → Implement only after separate adoption approval.

**Phase 1 — Observe:** An inconsistency, variance, or engineering problem is identified during normal development. The observation is documented as a problem statement.

**Phase 2 — Hypothesize:** The team defines testable engineering questions, identifies the variables to measure, and establishes support, falsification, and invalidation criteria before confirmatory measurement (§3.10).

**Gate A — Ratify and qualify:** Freeze the registered protocol and individually ratified kill clauses; verify instrument qualification, custody, runtime and authorization before confirmatory execution.

**Phase 3 — Test:** Controlled experiments are executed using automated tooling. All results are captured—not just successful ones.

**Phase 4 — Analyze:** Results are aggregated with appropriate statistical methods (mean, standard deviation, confidence intervals). Findings are scoped to what the data supports.

**Gate B — Binding disposition:** Apply the registered decision rules, preserve all evidence and prohibit adoption unless independently approved (§3.10).

**Phase 5 — Implement:** Supported findings may inform platform architecture, code, or configuration decisions. Implementation often surfaces new observations, restarting the cycle.

---

## 2. Tone and Positioning

### 2.1 What We Are

We are a systems engineering organization that uses empirical methods to make data-driven platform decisions. Our publications document this process and share reusable methodology.

### 2.2 What We Are Not

We are not an academic research lab publishing novel findings. We do not claim to be at the cutting edge of any field. We recognize that much of what we investigate has been studied by others, often more rigorously and at larger scale.

### 2.3 Mandatory Language Rules

**Never use:**
- "First to" / "novel" / "groundbreaking" / "revolutionary"
- "No one has" / "little research exists" / "unexplored"
- "We discovered" (when describing known phenomena)
- "State of the art" (referring to our own work)
- "Industry-changing" / "paradigm shift"

**Always use:**
- "During development of [generic subsystem], we encountered..."
- "We applied [standard method] to our specific context..."
- "In our testing environment, we observed..."
- "This informed our platform architecture by..."
- "These results are specific to our configuration and may vary..."

**Example transformations:**

| ❌ Don't write | ✅ Do write |
|---|---|
| We discovered a fundamental flaw in how the industry benchmarks LLMs | During benchmark development, we observed significant run-to-run variance in code generation quality |
| No prior work has examined this combination of variables | We needed to understand how these variables interacted in our specific system |
| Our novel entropy control system | We implemented automatic variance detection to improve measurement reliability |
| This changes everything about LLM evaluation | This informed how we structure our evaluation pipeline |
| GPT-4o-mini is unreliable | In our testing configuration, GPT-4o-mini showed higher variance on Python tasks (3.00 ± 1.50 / 5 gates) |

### 2.4 Intellectual Property Protection

Published studies must describe subsystems generically. Do not disclose:

- Proprietary algorithm details or trade secrets
- Internal system architecture beyond what's needed for context
- Customer data, usage patterns, or business metrics
- Competitive analysis or strategic positioning
- Unreleased product features or roadmap details

Use phrases like "our evaluation pipeline," "the platform's scoring subsystem," or "our code generation benchmark" rather than naming internal tools or describing proprietary implementations.

---

## 3. Statistical Standards

### 3.1 Minimum Requirements

| Requirement | Standard | Rationale |
|-------------|----------|-----------|
| Minimum runs per condition | 2 | Cannot measure variance with n=1 |
| Preferred runs per condition | 3–5 | Enables confidence interval calculation |
| Central tendency | Report mean | Comparable across studies |
| Dispersion | Report standard deviation | Captures run-to-run variance |
| Confidence intervals | Report 95% CI when n ≥ 3 | Quantifies estimate uncertainty |
| Hypothesis tests | Required when comparing groups | Validates whether differences are meaningful |
| Individual run data | Include in appendix | Enables reader verification |
| Sample size | Always disclose | Readers must assess significance themselves |

### 3.2 How to Report Results

**Always:**
```
Model X achieved 4.67 ± 0.58 / 5 gates (n=3, 95% CI: [4.01, 5.00])
```

**Never:**
```
Model X achieved 5/5 gates
```
(Unless all runs produced that result, in which case report: "5.00 ± 0.00 / 5 gates (n=3)")

### 3.3 Handling Variance

When standard deviation exceeds 25% of the mean, the result is considered **high-variance** and must be flagged:

- Report the individual run scores in the results section (not just the appendix)
- Discuss possible explanations for the variance
- Avoid strong conclusions drawn from high-variance data
- If possible, run additional iterations

### 3.4 Avoiding Survivorship Bias

During development, engineers naturally run experiments multiple times while debugging tooling and prompts. This creates a history of results where early failures are "explained away" and later successes are reported.

**Required practice:** When reporting results, include ALL runs from the measurement period, including early failures. If you exclude runs, state how many were excluded and why (e.g., "3 runs were excluded due to API timeout errors unrelated to model quality").

### 3.5 Cost Reporting

All studies involving API calls must report:

- Cost per run (or per condition)
- Total cost of the study
- Token usage where available

This enables readers to assess reproducibility economics and helps our team estimate costs for future studies.

### 3.6 Hypothesis Testing

When a study compares groups (models, configurations, frameworks), descriptive statistics alone are insufficient. Appropriate non-parametric tests must be applied:

| Comparison | Recommended Test | When to Use |
|-----------|-----------------|-------------|
| Do groups differ overall? | **Kruskal-Wallis H-test** | Comparing 3+ independent groups (e.g., multiple models) |
| Do two specific groups differ? | **Mann-Whitney U test** | Pairwise comparison between two models or conditions |
| Does a factor affect repeated measures? | **Friedman test** | Same subjects across conditions (e.g., same models across tasks) |
| Multiple pairwise comparisons | **Bonferroni correction** | When running many Mann-Whitney tests, adjust α |

**Reporting format:**
```
Kruskal-Wallis: H = 56.65, p < 0.001 (k = 11 groups) — significant at α = 0.05
Mann-Whitney U: U = 48.0, p = 0.598 — not significant at α = 0.05
Friedman: χ² = 5.35, p = 0.069 (k = 11) — not significant at α = 0.05
```

Always report the test statistic, p-value, sample sizes, and whether the result is significant at α = 0.05. Report non-significant results honestly — they are findings, not failures.

**When to skip:** Internal engineering studies that compare only 2 conditions with n < 5 each may omit hypothesis tests, but must note "sample size insufficient for hypothesis testing" in Limitations.

### 3.7 Experimental Controls

Studies must document all controllable parameters and disclose any inconsistencies as potential confounds:

| Parameter | Requirement |
|-----------|-------------|
| Temperature / sampling params | Must be uniform across all models, or differences disclosed |
| Max tokens | Must be identical or explicitly justified when different |
| Prompt template | Must be identical across models for a given task |
| API version / model version | Record exact model identifiers (e.g., `gpt-4o-2024-11-20`) |
| Runtime environment | Record tool versions (Python, .NET SDK, JDK, Maven) |

If a parameter cannot be controlled uniformly (e.g., one provider ignores temperature settings), document it in the Limitations section and argue why it does not invalidate the results.

### 3.8 Publication-Grade Sample Sizes

The minimum requirements in §3.1 (n ≥ 2) apply to internal engineering decisions. For studies intended for external publication, higher standards apply:

| Context | Minimum n per cell | Rationale |
|---------|-------------------|----------|
| Internal engineering decision | 2 | Enough to detect zero-variance vs non-zero |
| Published engineering study | 5 | Enables meaningful CI and variance estimation |
| Conference submission | 5–10 | Reviewers expect this for empirical SE venues |
| Claims about a specific model | 5+ across each task | Cannot generalize from 2 runs |

**Zero-variance cells:** When entropy control stops early at n=2 because variance is exactly 0.00, this is acceptable but must be disclosed separately from measured-variance cells. Example: "Cells marked † achieved 0.00 variance at n=2 and were not expanded further."

### 3.9 Confound Identification

Every study must include a systematic confound inventory in the Limitations section. For each variable that could plausibly affect results but was not fully controlled, document:

1. **What the confound is** (e.g., "Anthropic models were called with provider-default temperature")
2. **Why it was not controlled** (e.g., "Anthropic API does not expose temperature for all models")
3. **Why it likely does not invalidate results** (e.g., "Claude Opus also achieved zero variance on 2/3 tasks, suggesting temperature is not the primary driver")

---

## 3.10 Confirmatory Research Integrity (EF-R01–EF-R08)

Ratified by EngramForge research leadership on 2026-12-11 for inclusion in v1.3. Effective for new registrations upon adoption of this revision; existing frozen protocols and evidence remain immutable. Active work adopts these rules through a separately versioned, approved amendment before further affected measurement. Exploratory and engineering qualification work must be explicitly labeled; neither is confirmatory evidence. "Must" denotes a binding requirement. Project-specific requirements may be stricter, not weaker.

### EF-R01 — Pre-registration and binding falsification
Before confirmatory measurement, register the bounded claim, alternative explanation, comparator, unit of analysis, sample and stopping rules, minimum useful effect, statistical decision rule (including multiplicity and clustering where applicable), support criteria, falsification criteria, and indeterminate/invalid conditions. Give each kill clause a stable ID, evidence prerequisites, explicit threshold and binding disposition. The designated human authority must ratify each clause individually against the protocol digest before outcome exposure; permission to execute is not ratification. A valid trigger must be honored without retrospective threshold relaxation. No result is authorized by ratification of these guidelines alone.

### EF-R02 — Experimental immutability
Freeze material variables (source revisions, dataset/split and eligibility, baseline, ranking, prompts, model/version and sampling, configuration, allocation, update policy, scoring, budget and stop rules) in an immutable manifest before confirmatory measurement. Benchmark-driven optimization is development only; use separated development data. Do not tune on confirmatory outcomes or recast an exposed run as confirmatory. Record all deviations; material deviations invalidate affected evidence. A materially revised hypothesis/protocol requires separate ratification and fresh uncontaminated confirmatory evidence. Preserve prior registrations and outcomes; never edit a frozen artifact in place.

### EF-R03 — Runtime evidence supremacy
Tracker entries, recorded metadata, manifests and assistant statements are assertions, not attestation. Corroborate load-bearing claims against the executed implementation and actual runtime behavior: source/commit, executable/configuration, input identities, execution path, outputs, resource/call receipts and deviations as appropriate. Use negative controls to detect silent fallbacks, wrong snapshots and bypasses. Evidence must be bound to the measured run, not merely to intended settings. Mismatch or missing load-bearing proof blocks qualification or invalidates the affected measurement; retain the failed record.

### EF-R04 — Measurement instrument qualification
Qualify instruments independently of the hypothesis and before measuring it. For deterministic stages (including retrieval, token selection, evidence binding and mechanical scoring where applicable), independently execute two passes over the same frozen inputs and compare canonical outputs bit-identically; do not discard substantive differences during normalization. Retain inputs, output digests, negative controls and comparison receipts. Disagreement is a stop condition. Distinguish stochastic behavior of the system under test from measurement reproducibility: preserve model responses, score retained responses deterministically, and register inference variability separately. Two replays are not two independent statistical observations. Do not substitute engineering smoke fixtures for independent evidence.

### EF-R05 — Independent judgment and evidence custody
Freeze gold labels, rubric and evidence mappings before relevant outputs are exposed. Seal answer keys; isolate authorship, execution, review and ratification to the extent required by the claim. Blind answer reviewers to arm/model identities and mappings; randomize presentation under a registered rule, retain independent worksheets and adjudication, and record access/contamination. Unblind only after locked review. Use structural access separation, not merely instructions or agent personas. Where a solo researcher or shared model prevents genuine independence, disclose the limitation and constrain claims; never certify independence that was not established. A leakage or custody breach invalidates the affected confirmatory evidence.

### EF-R06 — AI-assisted research accountability
Declare AI tools/models, roles, access boundaries, contributions and verification; retain human accountability and §4.2 disclosure. Do not give the system under test hidden answer keys. An unqualified model judge cannot be the sole confirmatory correctness authority. Separately qualify any model-assisted instrument, state limitations, and corroborate material assertions with primary evidence. Human authority retains ratification, deviations, research disposition and adoption decisions. Agent role separation is not proof of reviewer independence.

### EF-R07 — Binding research dispositions
Apply registered decision rules to valid evidence. Record per-claim disposition, triggered clause IDs, supporting artifact digests, limitations, and ratifier. Integrity gates precede outcome classification; multiple valid clauses retain their individual dispositions. Do not silently narrow, rename or reopen falsified claims.

| Disposition | Meaning and required action |
| --- | --- |
| SUPPORTED | Registered support criteria met; eligible for separate adoption review, not automatic implementation. |
| FALSIFIED | Valid evidence triggers a registered kill clause; close the affected claim in its tested scope. |
| NULL | No meaningful effect demonstrated under the registered decision rule; preserve baseline; no superiority or equivalence claim absent the corresponding evidence. |
| INDETERMINATE | Insufficient/ambiguous evidence; withhold conclusions. |
| INVALID | Protocol/instrument integrity compromised; quarantine affected measurements and retain failure record. |
| BLOCKED | Prerequisites unsatisfied; prohibit progression. |
| SUPERSEDED | A separately registered successor replaces an earlier claim; preserve original disposition and evidence. |

### EF-R08 — Research economics and adoption
Measure utility against the frozen baseline, including reliability, accuracy, security, latency, complexity, licensing and lifecycle costs. Record all attempts and expenditure including failures, invalidated runs and cancellations; distinguish actual charges from estimates and missing billing evidence. Pre-register cost and resource ceilings and economic decision rules; stop at limits. Research qualification, architectural adoption and production activation are separate authorization events. No paid inference, provisioning, deployment or runtime activation is implied by a documentation or tooling milestone.

### 3.10.1 Minimum registration and disposition record

For each claim and each individually ratified clause, record: protocol/version/digest; hypothesis and clause IDs; baseline and scope; input/implementation manifest; evidence prerequisites; metric and independent unit; minimum useful effect; numeric/categorical falsification, support, null, indeterminate and invalid conditions; binding disposition; required runtime receipts; authority, ratification timestamp and approved digest. Record outcome separately with actual measured values, trigger status, evidence hashes, costs and final disposition. Missing thresholds or approvals remain PENDING/BLOCKED; never invent or infer them. Freeze the registration before any confirmatory measurement.


For an operational record, use a machine-readable equivalent of the following. Placeholder values do not authorize execution. Hash the canonical registration payload excluding the ratification receipt itself to avoid circularity.

```yaml
kill_clause:
  id: K01
  hypothesis_id: H01
  protocol_version: null
  claim: null
  baseline: null
  evidence_prerequisites: []
  metric: null
  unit_of_analysis: null
  minimum_useful_effect: null
  falsification_condition: null
  support_condition: null
  null_condition: null
  indeterminate_condition: null
  invalidation_condition: null
  disposition_on_trigger: null
  required_runtime_receipts: []
  ratification:
    status: PENDING
    authority: null
    protocol_digest: null
    ratified_at: null
```

### 3.10.2 Origin and precedence

These controls operationalize the August 2026 working paper [Relevance Is Not Consequence](https://engramforge.com/research/CONSEQUENCE_RETRIEVAL_FALSIFICATION), which reports honoring five pre-registered falsification clauses. They supplement the February v1.2 statistical, experimental-control, related-work and AI disclosure standards. Where older examples imply success-only criteria or implementation without separate approval, this section governs. Prior studies retain their original version and scope; no retroactive certification.

---

## 4. Document Structure

All published engineering studies must use the following structure. Sections may be combined for shorter studies, but the information must be present.

### Table of Contents

Every study must include a **Table of Contents** immediately after the metadata header and context block. The TOC must:

- Use Markdown anchor links (e.g., `[3.1 Task Design](#31-task-design)`)
- List all `##` sections as top-level entries
- List all `###` subsections as nested entries (indented with two spaces)
- Match heading text exactly (anchors are auto-generated: lowercase, spaces → hyphens, punctuation stripped)

This allows readers to navigate long studies and gives reviewers a structural overview at a glance.

### Required Sections

| # | Section | Contents |
|---|---------|----------|
| 1 | **Executive Summary** | Key findings (3–5 bullets), summary table of results. No more than half a page. |
| 2 | **Introduction** | Context within platform development, engineering objectives (not "research questions"), evaluation dimensions. |
| 3 | **Related Work** | Position our work within the existing landscape. What tools/benchmarks/studies exist? How does ours differ? No claims of novelty — explain what gap we needed to fill for our own engineering purposes. See §4.1. |
| 4 | **Methodology** | How tests were designed and executed. Include code samples for measurement tools. Enough detail to reproduce. |
| 5 | **Results** | All experimental data. Tables with mean ± std, sample sizes, costs. No interpretation in this section. |
| 6 | **Statistical Analysis** | Hypothesis tests (§3.6), effect sizes, Pareto frontier. Interpretation of results — what patterns emerged, what failed, what was surprising. Every claim tied to specific data from §5. |
| 7 | **Templates** | Reusable prompts, configurations, or patterns from the study. Readers should be able to adapt these. |
| 8 | **Implementation Guide** | Step-by-step instructions to reproduce the study. Commands, dependencies, expected output. |
| 9 | **Limitations** | Honest assessment: sample sizes, scope, generalizability, known confounds (§3.9), uncontrolled variables (§3.7). |
| 10 | **Conclusions** | Actionable recommendations tied to findings. No claims beyond what the data supports. |
| 11 | **Appendices** | Raw data, individual run details, tool versions, complete prompt text. |

### Required Metadata

Every study must include this header:

```markdown
# [Title]
## [Subtitle describing the scope or approach]

**Project:** [project name]
**Date:** [Month Year]
**Version:** [X.Y]
**Code & Data:** https://github.com/engramforge/research/[study-slug]
```

The subtitle should describe the study's scope naturally. Avoid repeating the same phrasing across studies. The Code & Data link must point to the study's directory in the research repository (see Section 5).

### 4.1 Related Work Section

Every published study must include a Related Work section that positions our work within the existing landscape. This is not optional — external reviewers and readers need to understand what already exists and why we still needed to do this work.

**Required content:**

1. **Cite existing tools, benchmarks, and studies** that address the same problem space. For LLM code generation, this includes HumanEval, MBPP, SWE-bench, LiveCodeBench, BigCodeBench, and any relevant survey papers.
2. **Explain how our work differs** — not in terms of novelty, but in terms of our specific engineering needs. Example: "Existing benchmarks focus on greenfield Python tasks; we needed to evaluate brownfield modifications across multiple enterprise frameworks."
3. **Acknowledge what others do better** — if an existing benchmark is more comprehensive, say so. Our value is in the specific context, not in being more complete.

**Tone rules for Related Work:**
- ✅ "Existing benchmarks such as HumanEval [1] and SWE-bench [2] evaluate code generation on isolated tasks. Our engineering context required brownfield modification across multiple frameworks."
- ❌ "No existing benchmark addresses the combination of variables we study."
- ❌ "Unlike prior work, our approach is the first to..."

**Minimum citations:** 5 for a short paper, 10+ for a full study. Prefer peer-reviewed sources; preprints are acceptable when no peer-reviewed alternative exists.

### Terminology

Use "engineering objectives" not "research questions." Use "engineering study" or "pilot study" not "paper" or "publication." Use "findings" not "discoveries." Use "observations" not "results" when the sample size is small.

### 4.2 AI Assistance Disclosure

When AI tools (LLMs, coding assistants, etc.) contributed to analysis, writing, or code generation during the study, disclose this in the **Acknowledgments** section — never in the author list.

**Required format:**
```
## Acknowledgments

Analytical assistance was provided by [tool/model name] for [specific tasks:
statistical analysis, prose editing, code generation, etc.]. All findings
were verified by the authors.
```

**Venue-specific rules:**
- **ACM venues:** Require disclosure; prohibit AI as author. Use Acknowledgments.
- **IEEE venues:** Require disclosure of AI-generated content. Use Acknowledgments.
- **arXiv:** No strict policy, but disclosure is expected. Use Acknowledgments.

Do not list AI tools as co-authors. Do not attribute findings to AI tools. The human authors are responsible for all claims and conclusions.

### Timestamps

All timestamps in published documents, generated reports, and data files must either:

1. **Use ISO-8601 with timezone offset:** `2026-02-07T11:11:20-07:00`
2. **Include a timezone annotation:** `2026-02-07 11:11:20 MST`

Bare timestamps without timezone (e.g., `2026-02-07 11:11:20`) are not acceptable — readers cannot determine when an experiment actually ran.

- **Document metadata dates** may use `YYYY-MM-DD` (timezone is implicit from the author)
- **Machine-generated timestamps** must include offset or timezone abbreviation
- **Run identifiers** (e.g., `20260207-085932`) are opaque IDs, not display timestamps — they do not require timezone annotation but should not be presented to readers as times

---

## 5. Code & Data Repository

All supporting code, data, and reproducibility artifacts for published studies are hosted in a public GitHub repository:

> **https://github.com/engramforge/research**

### 5.1 Repository Structure

Each study gets a directory named with a short, URL-friendly slug:

```
engramforge/research/
├── LICENSE                          # MIT (repository-wide)
├── README.md                        # Index of all studies
├── llm-codegen-benchmark/           # ← one directory per study
│   ├── README.md                    # Study overview + link to published doc
│   ├── data/                        # Raw results, CSVs, JSON
│   │   ├── entropy_results.json
│   │   └── run_scores.csv
│   ├── scripts/                     # Reproduction scripts
│   │   ├── run_benchmark.sh
│   │   └── analyze_results.py
│   ├── prompts/                     # Prompt templates used
│   │   ├── fastapi.txt
│   │   └── aspnetcore.txt
│   └── diagrams/                    # SVG diagrams from the study
│       └── pipeline.svg
├── persona-prompt-optimization/     # ← another study
│   ├── README.md
│   ├── data/
│   ├── scripts/
│   └── prompts/
└── ...
```

### 5.2 Naming Conventions

| Element | Convention | Example |
|---------|------------|--------|
| Study directory | lowercase, hyphens, ≤ 40 chars | `llm-codegen-benchmark` |
| Data files | descriptive, lowercase, underscores | `entropy_results.json` |
| Scripts | action verb prefix | `run_benchmark.sh`, `analyze_results.py` |
| Prompts | framework or role name | `fastapi.txt`, `frontend-developer.yaml` |

### 5.3 What to Include

**Must include:**
- Raw result data (JSON, CSV, or YAML) for every run reported in the study
- Scripts or commands sufficient to reproduce the experiments
- Prompt templates exactly as used (not paraphrased)
- A `README.md` linking back to the published study

**Must NOT include:**
- API keys, tokens, or credentials (even expired ones)
- Proprietary source code from internal repositories
- Customer data or internal business metrics
- Model output containing generated proprietary code
- Large binary files (use Git LFS or link externally if > 10 MB)

### 5.4 Pre-Publication Scrub for Repository Artifacts

Before pushing to the public research repo, verify:

1. `grep -r 'sk-' .` — no API keys in any file
2. `grep -r 'password\|secret\|token' .` — no credentials
3. `grep -ri 'internal\|confidential\|proprietary' .` — no IP markers
4. All scripts use environment variables for API keys, not hardcoded values
5. No `.env` files or credential files are included
6. `.gitignore` excludes `*.env`, `*.key`, `*.pem`, `__pycache__/`, `.venv/`

### 5.5 License

The research repository uses the **MIT License**, consistent with standard practice for published research artifacts from universities and companies. All contributions to the repository are released under this license.

```
MIT License

Copyright (c) 2026 EngramForge

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

### 5.6 Linking Studies to Repository

Every published study must:

1. Include a `Code & Data` link in its metadata header pointing to its repo directory
2. Reference the repo in the Implementation Guide section for reproduction steps
3. Ensure the repo directory's `README.md` links back to the published study

---

## 6. Diagrams and Visual Standards

### 5.1 Format

All diagrams must be SVG. Raster images (PNG, JPG) are not acceptable for architectural or process diagrams.

### 5.2 Style Rules

| Property | Value |
|----------|-------|
| Background | `#FFFFFF` (white) |
| Primary text | `#1A1A2E` |
| Secondary text | `#555555` |
| Muted text | `#8B8FA3` |
| Primary accent | `#4A6FA5` (blue) |
| Secondary accent | `#2A8F82` (teal) |
| Alert / negative | `#C0392B` (red) |
| Success / positive | `#E8F5E9` fill, `#2A8F82` stroke |
| Light fill | `#F0F4FF` (blue tint), `#FAFAFA` (neutral) |
| Font family | `-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif` |
| Border radius | `rx="6"` for major boxes, `rx="4"` for annotations |
| Stroke width | `1.5` for major elements, `1` for annotations |
| Fills | Solid colors only — no gradients, shadows, or ombré effects |

### 5.3 Arrowhead Specification

```xml
<defs>
  <marker id="arrow" viewBox="0 0 10 8" refX="9" refY="4"
          markerWidth="8" markerHeight="6" orient="auto">
    <path d="M0,0 L10,4 L0,8 Z" fill="#4A6FA5"/>
  </marker>
</defs>
```

- Always use `orient="auto"` (not `auto-start-auto`)
- Always place `<defs>` block before any element that references markers
- Match marker fill color to the stroke color of the connecting line

### 5.4 Minimum Diagram Count

Each published study must include at least one SVG diagram. Recommended placements:

- System architecture or process flow in the Methodology section
- Results comparison chart in the Results section (optional)

---

## 7. Pre-Publication Checklist

Before publication, all applicable checklist items must pass. Confirmatory claims require all eight integrity controls; any non-applicable item must be justified, not counted as an observed pass.

### Tone & Claims
- [ ] No "first to" / "novel" / "groundbreaking" claims
- [ ] No "little research exists" claims
- [ ] Framed as systems engineering, not academic research
- [ ] Positioned as problem-solving, not discovery
- [ ] Humble about our positioning relative to the field
- [ ] No proprietary IP disclosed
- [ ] Subsystems described generically
- [ ] Every claim supported by data presented in the document
- [ ] Conclusions scoped to what data supports
- [ ] Limitations clearly stated

### Statistical Rigor
- [ ] Multi-run results (n ≥ 2 per condition, n ≥ 5 for publication)
- [ ] Mean ± standard deviation reported for all metrics
- [ ] Confidence intervals reported where n ≥ 3
- [ ] Hypothesis tests applied when comparing groups (§3.6)
- [ ] All runs shown (no cherry-picking)
- [ ] Sample sizes disclosed for every result
- [ ] Zero-variance early-stop cells disclosed separately
- [ ] High-variance results flagged and discussed
- [ ] Experimental controls documented (temperature, max_tokens, etc.) (§3.7)
- [ ] Confound inventory included in Limitations (§3.9)
- [ ] Cost per run reported
- [ ] Failure modes analyzed
- [ ] Raw data included in appendix
- [ ] Reproducible scripts or commands included

### Document Structure
- [ ] Table of Contents with nested subsection links
- [ ] Executive Summary present (≤ half page)
- [ ] Introduction with engineering objectives
- [ ] Related Work section with ≥ 5 citations (§4.1)
- [ ] Methodology with code samples
- [ ] Results with data tables (mean ± std)
- [ ] Statistical Analysis with hypothesis tests (§3.6)
- [ ] Reusable templates included
- [ ] Implementation guide with commands
- [ ] Limitations section with confound inventory (§3.9)
- [ ] Conclusions tied to specific data
- [ ] Appendices with raw data
- [ ] At least one SVG diagram
- [ ] AI assistance disclosed in Acknowledgments (§4.2)

### Confirmatory integrity (§3.10)
- [ ] EF-R01: individually ratified, frozen kill clauses and explicit dispositions
- [ ] EF-R02: immutable protocol and development/confirmatory separation
- [ ] EF-R03: actual executed runtime evidence and negative controls
- [ ] EF-R04: independent deterministic double-pass receipts; stochastic system distinguished
- [ ] EF-R05: sealed labels, blind review, custody and independence limitations
- [ ] EF-R06: AI roles, access and verification; human accountability
- [ ] EF-R07: all registered dispositions applied and failed/invalid/null records retained
- [ ] EF-R08: all-attempt cost ledger, licensing and separate adoption authorization

### Code & Data Repository
- [ ] Study directory created in `engramforge/research`
- [ ] Raw data files included (JSON/CSV for all runs)
- [ ] Reproduction scripts included and tested
- [ ] Prompt templates included verbatim
- [ ] `README.md` in study directory links to published doc
- [ ] Metadata header includes `Code & Data` link
- [ ] No API keys, credentials, or secrets in any file
- [ ] No proprietary source code or internal IP
- [ ] `.gitignore` excludes `.env`, credentials, caches
- [ ] Licensed under MIT (inherited from repo root)

---

## 8. Prompt Template for New Studies

When starting a new engineering study, use this prompt template to generate the initial document skeleton. Adapt the placeholders to your specific investigation.

```markdown
# [Title]
## [Subtitle — scope, method, or platform area]

**Project:** [repository name]
**Date:** [Month Year]
**Version:** 1.0
**Code & Data:** https://github.com/engramforge/research/[study-slug]

---

## Executive Summary

During the development of [generic platform component], we encountered
[specific engineering problem]. We applied [standard methodology] to
empirically determine [what we needed to learn].

This document describes our engineering approach, test methodology, and
findings. We share these methods to demonstrate our data-driven approach
to platform development decisions.

**Key Findings:**
- [Finding 1 with metric: X.XX ± Y.YY (n=Z)]
- [Finding 2 with metric]
- [Finding 3 with metric]

---

## 1. Introduction

### 1.1 Context

As part of [generic platform description], we implemented [subsystem]
that [what it does, described generically]. During integration testing,
we observed [the problem]. This led us to design a systematic test to
understand [what we needed to measure].

### 1.2 Engineering Objectives

Our platform development required answers to specific technical questions:

1. [Question about measurable variable]
2. [Question about configuration choice]
3. [Question about comparative performance]

This work represents a practical application of scientific method to
systems engineering — measuring variables, testing under controlled
conditions, and making data-driven architectural decisions.

### 1.3 System Overview

[Generic description of the subsystem. No proprietary details.
Enough context for a reader to understand what was tested and why.]

---

## 2. Methodology

### 2.1 Test Design

[Declare development vs confirmatory scope; cite guidelines v1.3. Include frozen registration/digest, individually ratified clauses, baselines, statistical unit and thresholds, support/null/indeterminate/invalid rules, stop/cost limits and independent approval. Do not measure with pending clauses. Document runtime evidence, independent double-pass instruments, sealed labels, blind review and AI access boundaries.]

<!-- Describe: what was held constant, what was varied, how
     outcomes were measured. -->

### 2.2 Measurement Tools

```python
# Replace with actual code used for measurement
def measure(...):
    ...
```

### 2.3 Test Infrastructure

<!-- Describe: automated testing setup, how variations were
     generated, executed, and scored. -->

---

## 3. Results

[Retain every attempt and deviation, runtime and double-pass receipts, all-attempt costs and per-claim binding dispositions; no unregistered threshold changes.]

### 3.1 Summary Table

| Condition | Metric | n | Mean ± Std | 95% CI | Cost |
|-----------|--------|---|------------|--------|------|
| _example_ | _gates passed_ | _3_ | _4.67 ± 0.58_ | _[4.01, 5.00]_ | _$0.02_ |

### 3.2 Detailed Results

<!-- Per-condition breakdown. Include individual run data
     for any high-variance results. -->

---

## 4. Analysis

<!-- Interpretation tied to specific data from Section 3.
     Every claim must reference a table or figure above. -->

---

## 5. Templates

<!-- Include reusable prompts, configurations, or patterns
     that readers can adapt for their own systems. -->

---

## 6. Implementation Guide

```bash
# Replace with step-by-step reproduction instructions
git clone ...
pip install ...
python run_experiment.py --flag value
```

---

## 7. Limitations

1. <!-- Sample size limitation -->
2. <!-- Scope / generalizability limitation -->
3. <!-- Configuration specificity -->

---

## 8. Conclusions

[State registered dispositions and limits. Supported does not authorize adoption; falsified/null results remain visible.]

<!-- Actionable recommendations. Each must tie back to a
     specific finding in the Results or Analysis sections. -->

---

## Appendices

### Appendix A: Raw Data

<!-- Complete run-by-run data for all conditions. -->

### Appendix B: Tool Versions

| Tool | Version |
|------|---------|
```

---

## 9. Conformance Validation Prompts

Use these prompts to validate a draft study against these guidelines before publication. The main prompt performs a full conformance review; the sub-prompt focuses specifically on the pre-publication checklist.

### 9.1 Main Conformance Review Prompt

Copy the full text of your draft study and paste it after this prompt. The reviewer will assess the document against all sections of RESEARCH_GUIDELINES.md and return a structured report.

```
You are a technical editor reviewing an engineering study for publication
on the EngramForge site. Your job is to check the document against our
internal research guidelines and flag any issues.

Review the document below against ALL of the following criteria.

## Confirmatory integrity (§3.10)
Check EF-R01–EF-R08 individually against actual registration, ratification, runtime receipts, deterministic replay evidence, sealed/isolated review, AI disclosure, binding dispositions and all-attempt cost/adoption records. Treat missing evidence as BLOCKED or INVALID as applicable; no inferred approval. Flag any post-result tuning or frozen artifact rewrite. Distinguish exploratory/engineering qualification from confirmatory evidence.

## Tone & Positioning (Section 2)

Check for prohibited language. Flag ANY instance of:
- "first to", "novel", "groundbreaking", "revolutionary", "paradigm shift"
- "no one has", "little research exists", "unexplored", "unique"
- "we discovered" (when describing known phenomena)
- "state of the art" (referring to our own work)
- "industry-changing"

Check that the document:
- Frames work as systems engineering, not academic research
- Positions findings as problem-solving, not discovery
- Uses "engineering objectives" not "research questions"
- Uses "findings" not "discoveries"
- Uses "observations" not "results" when sample size is small
- Describes subsystems generically (no proprietary names/details)
- Scopes every claim to the data that supports it

## Statistical Rigor (Section 3)

Check that:
- All reported metrics use multi-run data (n ≥ 2; n ≥ 5 for publication)
- Format is "mean ± std" for every numeric result
- Confidence intervals are included where n ≥ 3
- Hypothesis tests applied when comparing groups (§3.6):
  - Kruskal-Wallis for 3+ groups
  - Mann-Whitney U for pairwise
  - Friedman for repeated measures across conditions
  - Test statistic, p-value, and significance reported
- ALL runs are reported (no cherry-picking)
- Sample sizes (n) are disclosed for every result
- Zero-variance early-stop cells (n=2) disclosed separately
- High-variance results (std > 25% of mean) are flagged and discussed
- Experimental controls documented (temperature, max_tokens, API versions) (§3.7)
- Confound inventory in Limitations (§3.9)
- Cost per run is reported for any API-based experiment
- Failure modes are analyzed, not just success rates
- Raw data appears in an appendix
- Reproduction steps are included (scripts or commands)

## Document Structure (Section 4)

Check that a Table of Contents exists with nested anchor links for all ## and ### headings.

Check that these sections exist and contain appropriate content:
1. Executive Summary (≤ half page, key findings with metrics)
2. Introduction (context, engineering objectives, system overview)
3. Related Work (≥ 5 citations, positions work within existing landscape, no novelty claims) (§4.1)
4. Methodology (test design, code samples, infrastructure)
5. Results (data tables with mean ± std, no interpretation)
6. Statistical Analysis (hypothesis tests, effect sizes, interpretation tied to data from Results)
7. Templates (reusable prompts, configs, or patterns)
8. Implementation Guide (step-by-step commands)
9. Limitations (scope, sample size, generalizability, confound inventory, uncontrolled variables)
10. Conclusions (recommendations tied to findings)
11. Appendices (raw data, tool versions)

## Visual Standards (Section 5)

Check that:
- At least one SVG diagram is included
- Diagrams are referenced from the Methodology or Results section

## IP Protection (Section 2.4)

Flag any disclosure of:
- Proprietary algorithm details or trade secrets
- Internal architecture beyond what's needed for context
- Customer data, usage patterns, or business metrics
- Competitive analysis or strategic positioning
- Unreleased product features or roadmap

## Code & Data Repository (Section 5)

Check that:
- Metadata header includes a Code & Data link to engramforge/research
- Implementation Guide references the research repo for reproduction
- No API keys, secrets, or credentials appear anywhere in the document
- Prompt templates shown in the study match what will be published to the repo

## AI Assistance Disclosure (§4.2)

Check that:
- AI tools used for analysis/writing/code are disclosed in Acknowledgments
- AI is NOT listed as an author
- Disclosure specifies what tasks AI assisted with
- Authors take responsibility for all claims and conclusions

## Output Format

Return your review as:

### PASS / FAIL

### Issues Found
For each issue:
- **Section:** [which guideline section is violated]
- **Location:** [where in the document]
- **Issue:** [what's wrong]
- **Suggested fix:** [specific replacement language or action]

### Summary
- Total issues: [count]
- Blocking issues (must fix): [count]
- Advisory issues (should fix): [count]

If no issues are found, return PASS with a brief confirmation.

---

DOCUMENT TO REVIEW:

[paste your draft study here]
```

### 9.2 Pre-Publication Checklist Sub-Prompt

For this sub-prompt also require all eight §3.10 integrity checklist items, marking missing or inapplicable evidence explicitly and never inferring compliance.

This is a focused check of all 56 checklist items from Section 7 (48 original plus eight integrity controls). Use it as a final gate after the main review has already been passed and edits have been applied.

```
You are running a final pre-publication checklist on an engineering study.
Evaluate the document and linked evidence against each item. Mark PASS, FAIL, BLOCKED or justified N/A with a brief note. Never infer evidence or approval. Do not suggest rewrites.

## Tone & Claims
1.  No "first to" / "novel" / "groundbreaking" claims
2.  No "little research exists" claims
3.  Framed as systems engineering, not academic research
4.  Positioned as problem-solving, not discovery
5.  Humble about positioning relative to the field
6.  No proprietary IP disclosed
7.  Subsystems described generically
8.  Every claim supported by data in the document
9.  Conclusions scoped to what data supports
10. Limitations clearly stated

## Statistical Rigor
11. Multi-run results (n ≥ 2 per condition, n ≥ 5 for publication)
12. Mean ± standard deviation reported for all metrics
13. Confidence intervals reported where n ≥ 3
14. Hypothesis tests when comparing groups (Kruskal-Wallis, Mann-Whitney U, Friedman)
15. All runs shown (no cherry-picking)
16. Sample sizes disclosed for every result
17. Zero-variance early-stop cells disclosed separately
18. High-variance results flagged and discussed
19. Experimental controls documented (temperature, max_tokens, API versions)
20. Confound inventory in Limitations section
21. Cost per run reported
22. Failure modes analyzed
23. Raw data included in appendix
24. Reproducible scripts or commands included

## Document Structure
25. Table of Contents with nested subsection links
26. Executive Summary present (≤ half page)
27. Introduction with engineering objectives
28. Related Work section with ≥ 5 citations
29. Methodology with code samples
30. Results with data tables (mean ± std)
31. Statistical Analysis with hypothesis tests
32. Reusable templates included
33. Implementation guide with commands
34. Limitations section with confound inventory
35. Conclusions tied to specific data
36. Appendices with raw data
37. At least one SVG diagram
38. AI assistance disclosed in Acknowledgments

## Code & Data Repository
39. Study directory exists in engramforge/research
40. Raw data files included (JSON/CSV for all runs)
41. Reproduction scripts included and tested
42. Prompt templates included verbatim
43. README.md in repo directory links to published study
44. Metadata header includes Code & Data link
45. No API keys, credentials, or secrets in any file
46. No proprietary source code or internal IP
47. .gitignore excludes .env, credentials, caches
48. Licensed under MIT

## Confirmatory integrity (§3.10)
49. EF-R01: individually ratified frozen kill clauses with binding dispositions
50. EF-R02: frozen material variables and development/confirmatory separation
51. EF-R03: observed runtime evidence, run binding and negative controls
52. EF-R04: independent deterministic double-pass receipts, stochastic system distinguished
53. EF-R05: sealed labels, blind review, custody and independence limitations
54. EF-R06: AI roles, access, verification and human accountability
55. EF-R07: dispositions applied and null/failed/invalid evidence retained
56. EF-R08: all-attempt cost ledger, licensing and separate adoption authorization

## Output Format

| #  | Item | Status | Note |
|----|------|--------|------|
| 1  | No novelty claims | ✅ or ❌ | [brief note] |
| 2  | ... | ... | ... |
...

**Result: PASS only if all applicable items pass; otherwise FAIL or BLOCKED. Report counts of PASS, FAIL, BLOCKED and justified N/A out of 56. List unresolved items.**

---

DOCUMENT TO REVIEW:

[paste your draft study here]
```

### 9.3 Usage

**Full review (first draft):** Use the main conformance prompt (9.1). It checks everything and provides rewrite suggestions.

**Final gate (after edits):** Use the checklist sub-prompt (9.2). It's a quick pass/fail with no rewrite suggestions — just confirms readiness.

**Recommended workflow:**
1. Write draft using the skeleton template (Section 8)
2. Prepare study directory in `engramforge/research` repo
3. Run main conformance review (9.1)
4. Apply fixes to both the study document and repo artifacts
5. Run checklist sub-prompt (9.2) as final gate
6. Publish only after all applicable items pass and publication is separately authorized

---

## 10. Existing Studies

The following historical published studies were evaluated under earlier guideline versions; this table is not a retroactive v1.3 conformance claim:

| Study | Project | Code & Data | Status |
|-------|---------|-------------|--------|
| [LLM Code Generation Quality Across Enterprise Frameworks](https://github.com/engramforge/research/blob/main/llm-codegen-benchmark/LLM_CODEGEN_PILOT_STUDY.md) | llm-codebench | [engramforge/research/llm-codegen-benchmark](https://github.com/engramforge/research/tree/main/llm-codegen-benchmark) | Historical conformance (pre-v1.3) |
| [Persona Prompt Optimization for LLM Evaluation Systems](https://github.com/engramforge/research/tree/main/persona-prompt-optimization) | llm-evaluator | [engramforge/research/persona-prompt-optimization](https://github.com/engramforge/research/tree/main/persona-prompt-optimization) | Historical conformance (pre-v1.3) |

New studies should reference this governance document, use the template in Section 8 as a starting point, and create their study directory in the research repository before publication.

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | February 2026 | Initial publication. Extracted from llm-codebench and llm-evaluator pilot studies. |
| 1.1 | February 2026 | Added Section 5 (Code & Data Repository). Research artifacts published to engramforge/research under MIT license. Updated checklist to 41 items. Added TOC requirement. |
| 1.2 | February 2026 | Added §3.6 Hypothesis Testing (Kruskal-Wallis, Mann-Whitney U, Friedman). Added §3.7 Experimental Controls. Added §3.8 Publication-Grade Sample Sizes. Added §3.9 Confound Identification. Added §4.1 Related Work requirements. Added §4.2 AI Assistance Disclosure. Renumbered Required Sections to include Related Work and Statistical Analysis. Updated checklists to 48 items. |
| 1.3 | December 2026 | Consolidates v1.2 with individually ratified EF-R01–EF-R08, research lifecycle gates, binding dispositions, registration template, and conformance updates. |

---

**Note:** These guidelines are living standards that evolve as our engineering practice matures. Proposed changes should be reviewed by engineering leadership before adoption.
