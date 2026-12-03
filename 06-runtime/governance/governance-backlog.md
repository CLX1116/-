# Governance Backlog

> Derived status signal; it is not a semantic decision or proof of publication readiness.
> Snapshot: 2026-12-02 15:10
> Structural health: 115/130
> Knowledge units: 1118
> Maturity metrics: unscored_semantic_maturity

## System defects - P0

| ID | Issue | Scope | Status |
|---|---|---|---|
| P0-RULE-DRIFT | active rules differ from repository facts | 32 findings | open |

## System defects - P1

| ID | Issue | Scope | Status |
|---|---|---|---|
| P1-TRANSLATION-INDEX-DRIFT | translation index differs from eligible knowledge units | expected=1054, indexed=340 | open |
| P1-DATAFLOW | source-to-processing dataflow is incomplete | 2 findings | open |
| P1-CONTENT-SECTIONS | required content sections missing | 18 files | open |

## System defects - P2

| ID | Issue | Scope | Status |
|---|---|---|---|
| P2-CONTENT-TITLE | title format issue | 54 findings | open |

## Research debt (not a system defect)

| ID | Issue | Scope | Status |
|---|---|---|---|
| RD-SINGLE_SOURCE_UNITS | knowledge units supported by one source | 1087 | research_debt |
| RD-TENTATIVE_UNITS | knowledge units with tentative consensus | 1118 | research_debt |
| RD-UNITS_MISSING_HIERARCHY_ASSIGNMENT | knowledge units missing complete hierarchy assignment | 1118 | research_debt |

## Candidate opportunities (not accepted knowledge)

| ID | Issue | Scope | Status |
|---|---|---|---|
| OPP-ISOLATED | isolated units may warrant relation review | 1118 | candidate_opportunity |
| OPP-CANDIDATES | active discovery candidates | 680 | candidate_opportunity |

## Completed mechanical signals

| ID | Issue | Scope | Status |
|---|---|---|---|
| C-FM | required frontmatter coverage complete | 2026-12-02 | completed |
| C-VERIFY | verification state conflicts absent | 2026-12-02 | completed |
| C-SCHEMA | deprecated type drift absent | 2026-12-02 | completed |
