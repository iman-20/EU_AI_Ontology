# An Ontology of the EU Artificial Intelligence Act (Articles 9–15)

A formal TBox representation of the certification-related concepts and
obligations of **Regulation (EU) 2024/1689** (the EU AI Act), in OWL/Turtle.
Each concept carries an `rdfs:comment` with its definition from the regulation,
an `rdfs:isDefinedBy` link to the official legal source document on EUR-Lex, and
an `aiact:sourceProvision` annotation recording the specific provision it derives
from (e.g. `"Article 10"`). Traceability is therefore document-level via
`rdfs:isDefinedBy` and provision-level per concept via `aiact:sourceProvision`.

This is the **EU AI Act module** of a larger modular ontology architecture for
cross-domain certification support in safety-critical manufacturing
(see the accompanying paper).

## Contents

| File | Description |
|------|-------------|
| `aiact_ontology.ttl` | The ontology: 50 classes, 24 object properties, 6 thematic groups |
| `queries/cq1_requirements.rq` | CQ1 — requirements a high-risk AI system must fulfill |
| `queries/cq2_conformity_actors.rq` | CQ2 — actors responsible for conformity assessment |
| `queries/cq3_data_governance_types.rq` | CQ3 — data types governed under Article 10 |
| `queries/cq4_instructions_for_use.rq` | CQ4 — document for deployment under Article 13 |
| `queries/cq5_logging.rq` | CQ5 — artefact recording events under Article 12 |
| `queries/cq6_substantial_modification.rq` | CQ6 — when a modification triggers a new conformity assessment |
| `run_evaluation.py` | Parses the TTL, prints counts, runs CQ1–CQ6 in order |
| `evaluation_report.md` | Evaluation results and schema integrity check |

## Ontology overview

Namespace: `https://w3id.org/hsu-aut/aiact#` (prefix `aiact:`).

Thematic groups: Core (16), Data (8), Document (7), Requirement Art. 9–15 (12),
Risk sub-concepts (4), General-purpose AI (3). The class hierarchy is rooted at
`aiact:AISystem`; actors at `aiact:Operator`; obligations at `aiact:Requirement`.
Five abstract superclasses (`Data`, `DataSet`, `Document`, `RiskComponent`,
`PerformanceMetric`) act as anchor points for the alignment ontology.

## Evaluation

The evaluation is **schema-level**: each competency question is expressed as a
SPARQL query over the class and property structure (no individuals). The six
queries (CQ1–CQ6) and their results are documented in `evaluation_report.md`.

```bash
pip install rdflib          # optional: pip install owlrl
python run_evaluation.py
```

This validates the Turtle syntax, confirms the 50/24 counts, and runs CQ1–CQ6.

### Formal consistency check (manual)

A formal OWL-DL consistency check is **not** included in the script. To perform
it, open `aiact_ontology.ttl` in **Protégé** and run `Reasoner → Pellet` (or
HermiT) → `Start reasoner`.

## License

Ontology released under **CC BY 4.0**. The text of Regulation (EU) 2024/1689 is
© European Union; concept definitions are derived from the official text on
[EUR-Lex](http://data.europa.eu/eli/reg/2024/1689/oj).
