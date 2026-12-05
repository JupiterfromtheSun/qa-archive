# QA Archive 2027 — Test Design Skills v0.10
Two independent agent skill drafts. Run [feature-list-design](feature-list-design/SKILL.md) before [test-case-design](test-case-design/SKILL.md) for new requirements; reuse either for reviews. SKILL.md files use YAML front matter and Markdown instructions. Installation depends on target runtime; runtime validation pending.

## Version history
- v0.2: exactly three levels; UI and journey ordering.
- v0.3: Feature Condition includes boundaries and state transitions.
- v0.4: Screen/Page > UI Section > UI Element/Feature.
- v0.5: one Feature row per L3; separate TC rows; primary before secondary; common UI/policy inventory and distributed equivalent coverage.
- v0.6: cover every distinct condition; exclude standalone batch and internal backend QA.
- v0.7: atomic TC rows in execution flow.
- v0.8: detailed standalone steps for delegated testing.
- v0.9: one final Expected Result per TC.
- v0.10: specification + UI mental walkthrough, QA-derived candidate checks, source-backed expectations and coverage review.

Validate with sanitized specifications and human-reviewed baseline artifacts before adoption. Evaluate traceability, missing rules, unsupported expectations, duplicates, testability and sequencing. Exact modal hierarchy remains context-dependent. Do not upload confidential company documents to public repositories.
