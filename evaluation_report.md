# Evaluation Report — EU AI Act Ontology

All results below were obtained by executing the SPARQL queries in `queries/`
against `aiact_ontology.ttl` (schema-level). Reproduce with `run_evaluation.py`.

## Ontology metrics (confirmed by parsing the TTL)

- Classes: **50**
- Object properties: **24**

Class counts by thematic group: Core 16, Data 8, Document 7,
Requirement (Art. 9–15) 12, Risk sub-concepts 4, General-purpose AI 3.

## Schema integrity

- Referential integrity (every `rdfs:subClassOf`, `rdfs:domain`, `rdfs:range`
  target is a declared class): **0 errors**.
- Subclass graph is **acyclic**; every class has a single top-level root, so
  the six disjoint top categories (`AISystem`, `Operator`, `Document`, `Data`,
  `Requirement`, `RiskComponent`) are not violated at schema level.

> **Formal consistency check (Pellet/HermiT): NOT yet performed.**
> This is a manual step in Protégé (`Reasoner → Pellet → Start reasoner`).
> Do not state in the paper that consistency was verified until this has been
> run and confirmed.

## Competency-question results (schema-level)

All six queries returned a non-empty, plausible result against the current TTL.

**CQ1 — Which requirements must a high-risk AI system fulfill before it can be placed on the market?**
→ Risk Management System (Art. 9), Data and Data Governance (Art. 10),
Technical Documentation Requirement (Art. 11), Record-Keeping (Art. 12),
Transparency and Provision of Information (Art. 13), Human Oversight (Art. 14),
Accuracy, Robustness and Cybersecurity (Art. 15). *(7 results)*

**CQ2 — Which actors are responsible for conducting a conformity assessment?**
→ Provider, Conformity Assessment Body. *(2 results)*

**CQ3 — Which data types are subject to data governance obligations under Article 10?**
→ Data Set, Training Data, Validation Data, Test Data, Input Data,
Personal Data, Biometric Data. *(7 results)*

**CQ4 — Which document provides the information required for deploying a high-risk AI system under Article 13?**
→ Instructions for Use (Article 13). *(1 result)*

**CQ5 — Which artefact records events of a high-risk AI system under Article 12?**
→ Log, recorded by the Record-Keeping requirement via `recordsEvent`
(source provision: Article 12). *(1 result)*

**CQ6 — Under what conditions does a modification to an AI system trigger a new conformity assessment?**
→ Substantial Modification `triggersNewConformityAssessment` Conformity Assessment. *(1 result)*

## Notes on scope

CQ4 and CQ5 are answered at the artefact/class level — i.e. *which* document
(Instructions for Use) and *which* artefact (Log) plus its record-keeping
structure and legal source. Enumerating the individual information elements
that such a document or log must contain is out of scope for the current
schema-level ontology and is left to future work (OWL restrictions / SHACL).
