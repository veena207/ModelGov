# ModelGov, OSFI E-23 AI Model Governance

A working prototype that helps banks identify governance gaps in their AI agents ahead of OSFI Guideline E-23.

**[Live demo →](https://YOUR-VERCEL-URL.vercel.app)** *(update this link after deploying)*

---

## The problem

OSFI Guideline E-23 (effective May 2027) requires all federally regulated banks to manage model risk across the full lifecycle of every model, and for the first time brings AI and agentic systems into scope. That makes a structured way to assess each agent, before it reaches formal review, genuinely useful.

## What ModelGov does

ModelGov is a structured assessment tool, a thinking aid, not a compliance certificate, built around three ideas that existing platforms don't combine:

1. **Two axis risk scoring.** Every agent is scored on *inherent risk* (what the model fundamentally is, autonomy, customer reach, decision consequence, opacity) and *governance maturity* (how well it's controlled, review, approval, monitoring, lineage, bias assessment, etc.). Residual risk is where the two meet on a 3×3 matrix. This separates how much risk an agent carries by its nature from how well it is controlled, which a single additive score cannot do.

2. **Agent scope overlap detection.** Domain aware matching flags when two agents cover the same workflow with different governance postures, a common source of duplicated spend and conflicting outputs. Coincidental tag matches across different domains are down ranked to avoid false positives.

3. **Hardcoded E-23 citations.** All regulatory references are deterministic, not AI generated, to prevent hallucination of regulatory text. The rule engine (risk scoring, gap detection, escalation triggers) is fully deterministic; only narrative content uses an AI layer.

## How it's positioned

ModelGov is not a competitor to enterprise data governance platforms, it's the risk scoring and overlap layer they don't provide.

| | ModelGov | Enterprise catalog (e.g. Collibra) | Identity platform (e.g. SailPoint) |
|---|---|---|---|
| Model risk *rating engine* | ✅ Core | ❌ (vendor states none) | ❌ |
| Agent scope overlap detection | ✅ | ❌ | ❌ |
| E-23 native (hardcoded citations) | ✅ | Partial (lifecycle mapping) | ❌ |
| Production infrastructure / lineage | ❌ | ✅ | ✅ |
| Runtime access enforcement | ❌ | Partial | ✅ |

ModelGov targets the **Model Owner / practitioner** who must govern an agent they built, a different user than the data governance office these platforms serve.

## Structure

The prototype is a single, dependency free HTML file. Eight screens:

- **Home**, value proposition and three layer user model
- **Executive dashboard**, residual risk matrix + portfolio metrics
- **Agent registry**, filterable inventory
- **Agent detail**, inherent/governance/residual breakdown with sticky side nav
- **Issue investigation (L2)**, overlap evidence and recommended action
- **Remediation workflow (L3)**, six step process with evidence and resolution criteria
- **Register agent**, assessment wizard
- **How it works**, the rule engine architecture

## Test dataset

`test-dataset.csv` contains 11 agents built to stress every scoring boundary, realistic bank agents plus deliberate edge cases (the "documentation theatre" agent that's thoroughly documented yet still high risk; the "trivial but messy" agent that a naive additive model would over rate; overlap true and false positive pairs).

## Disclaimer

This is a portfolio prototype and a structured thinking aid. It is not legal or compliance advice and does not constitute an OSFI E-23 compliance certificate. Risk band thresholds are calibrated by judgment, not derived from a labelled dataset.

---

Built by Veena. Grounded in OSFI Guideline E-23.
