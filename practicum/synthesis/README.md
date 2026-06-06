# Phase 2 Synthesis

Synthesis cross-references the Phase 1 corpus into structured artefacts. **No prose review here**; that lives in `direction-paper/`. Synthesis outputs are tables, hierarchies, and gap analyses that the prose review draws on.

Abbreviations: Electroencephalography (EEG), functional magnetic resonance imaging (fMRI), intersubject correlation (ISC), Healthy Brain Network (HBN). Each individual document redefines abbreviations on first use within that document.

## Documents

- [`gap-analysis-stub.md`](./gap-analysis-stub.md) -- starter gap analysis, one row per strand. Identifies the most visible coverage gap each strand has against the demo's target thesis. The boomerang from Stage 5 (paper-review) writes new rows here when reviewer findings surface gaps not yet listed.

## Phase 2 documents (completed 2026-06-05)

- [`psychophysics-ontology.md`](./psychophysics-ontology.md) -- hierarchical category tree for Strand A; 2 categories, 4 entries.
- [`action-ontology.md`](./action-ontology.md) -- hierarchical category tree for Strand B; 3 categories, 4 entries.
- [`language-ontology.md`](./language-ontology.md) -- hierarchical category tree for Strand C; 4 categories, 4 entries.
- [`emotion-ontology.md`](./emotion-ontology.md) -- hierarchical category tree for Strand D; 2 categories, 3 entries.
- [`perspective-by-method.md`](./perspective-by-method.md) -- 4-perspective × 4-method matrix; rates how well-established each combination is and cites supporting cards.
- [`signal-to-noise-ladder.md`](./signal-to-noise-ladder.md) -- ranking of four perspectives by EEG SNR under naturalistic viewing: psychophysics (T1) > language (T2) > action (T3) > emotion (T4).
- [`gap-analysis.md`](./gap-analysis.md) -- three-column gap analysis (covers / does not cover / Phase 3 input) per strand plus four cross-strand patterns. Supersedes gap-analysis-stub.md.
- [`scope-diagram.md`](./scope-diagram.md) -- prose boundary statement plus ASCII corpus map with SNR tiers and card abbreviations.

## Citation conventions

Every claim in these documents that depends on a specific paper cites the corresponding `card.md` by relative path, e.g. [`../collection/psychophysics/hasson-2004-isc/card.md`](../collection/psychophysics/hasson-2004-isc/card.md). The card is the primary source; BibTeX keys come from the strand `.bib` files.
