# Gap Analysis

Three-column comparison: what the corpus covers, what the corpus does not cover but the synthesis reveals, and the input each gap provides to Phase 3 (direction paper). Every claim cites the relevant card(s). This document supersedes `gap-analysis-stub.md`. Abbreviations: EEG (electroencephalography), fMRI (functional magnetic resonance imaging), HBN (Healthy Brain Network), iEEG (intracranial EEG / ECoG), ISC (intersubject correlation), mTRF (multivariate temporal response function), SNR (signal-to-noise ratio), TRW (temporal receptive window).

---

## Per-strand gaps

| Strand | What the corpus covers | What the corpus does NOT cover | Phase 3 input |
|---|---|---|---|
| **Psychophysics** | EEG ISC under naturalistic viewing, demonstrated with correlated components analysis ([dmochowski-2012](../collection/psychophysics/dmochowski-2012-eeg-correlated-components/card.md), [dmochowski-2014](../collection/psychophysics/dmochowski-2014-audience-engagement/card.md)); iEEG slow-dynamics and TRW hierarchy ([honey-2012](../collection/psychophysics/honey-2012-timescales/card.md)); fMRI ISC foundational framing ([hasson-2004-isc](../collection/psychophysics/hasson-2004-isc/card.md)) | **Developmental trajectory of EEG ISC.** All four entries are adult-only; no study in the corpus examines how EEG ISC magnitude, spatial distribution, or band-specific signatures change across childhood and adolescence. HBN movie-watching EEG is precisely the dataset that would fill this gap. | EEG ISC is the most tractable naturalistic-viewing measure available (Tier 1 on the SNR ladder). The direction paper should argue that its developmental characterisation is the most actionable next step, and that the HBN dataset uniquely enables it. |
| **Action** | fMRI ISC as a function of editorial control and action-category content ([hasson-2008-neurocinematics](../collection/action/hasson-2008-neurocinematics/card.md), [bartels-2004-natural-viewing](../collection/action/bartels-2004-natural-viewing/card.md)); mu suppression as EEG mirror-system index in lab paradigms ([pineda-2005-mu-suppression](../collection/action/pineda-2005-mu-suppression/card.md)); EST and event-boundary transients in fMRI ([zacks-2007-event-segmentation](../collection/action/zacks-2007-event-segmentation/card.md)) | **EEG mu suppression under naturalistic movie watching.** No corpus entry tests mu suppression during continuous film viewing. Laboratory paradigms (Pineda 2005) use isolated action clips; the naturalistic-viewing translation is an extrapolation. EST event-boundary EEG transients (Zacks 2007) also untested in naturalistic continuous EEG. | The direction paper should flag the naturalistic-viewing translation as the strand's defining gap. Mu suppression methodology under naturalistic conditions (confound with occipital alpha, motion-energy co-variation) requires explicit treatment. The HBN movie stimulus contains both action-dense and dialogue-dense sequences — a contrast that could isolate action-evoked mu suppression. |
| **Language** | Speech-tracking infrastructure via mTRF ([crosse-2016-mtrf](../collection/language/crosse-2016-mtrf/card.md)); fMRI TRW hierarchy for language cortex ([lerner-2011-timescales](../collection/language/lerner-2011-timescales/card.md)); fMRI hierarchical syntax ([brennan-2016-narrative-eeg](../collection/language/brennan-2016-narrative-eeg/card.md)); fMRI voxelwise semantic encoding ([huth-2016-semantic-maps](../collection/language/huth-2016-semantic-maps/card.md)) | **EEG TRF demonstrating sentence-level or syntactic tracking during naturalistic movie dialogue.** The mTRF toolbox (Crosse 2016) enables this analysis but no corpus entry applies it to movie-watching EEG. Whether the Huth 2016 semantic-map structure has an EEG analogue is the strand's core open question; the dimensionality argument (985 features → EEG SNR wall) suggests only low-dimensional projections are recoverable. | The direction paper should distinguish what is methodologically feasible (envelope-based mTRF applied to movie dialogue) from what is aspirational (syntactic or semantic encoding in EEG). The HBN movie stimulus has continuous dialogue — the mTRF approach is immediately applicable. Whether developmental changes in speech-tracking TRFs are detectable in HBN is an actionable hypothesis. |
| **Emotion** | fMRI emotion ISC in limbic/DMN ([nummenmaa-2012-emotion-sync](../collection/emotion/nummenmaa-2012-emotion-sync/card.md)); fMRI discrete-emotion classification from naturalistic stimuli ([saarimaki-2016-discrete-emotions](../collection/emotion/saarimaki-2016-discrete-emotions/card.md)); fMRI cross-stimulus emotion classifiers in visual cortex ([kragel-2019-emotion-classifiers](../collection/emotion/kragel-2019-emotion-classifiers/card.md)) | **EEG emotion signal of any kind under naturalistic continuous viewing.** No corpus entry demonstrates frontal alpha asymmetry, theta-band, or multivariate EEG decoding of emotional content during continuous movie watching. The affective time-course tracking category (INDEX strand D, category 1) is entirely unpopulated. | The direction paper should be explicit that emotion is the strand where the EEG signal-to-noise argument is weakest. Frontal alpha asymmetry is the most tractable EEG emotion measure; whether it varies with the emotionally valenced content of the HBN movie stimulus is testable but not yet tested. Discrete-emotion EEG decoding from naturalistic viewing is speculative given current SNR evidence. |

---

## Cross-strand patterns

### 1. Universal developmental coverage gap

Every strand has the same structural gap: all evidence — EEG and fMRI alike — comes from adult cohorts. The HBN dataset (ages 5–21) is the natural vehicle for filling this gap across all four perspectives simultaneously. The direction paper should treat this as a unifying motivation, not four separate gaps.

Anchors: [hasson-2004-isc](../collection/psychophysics/hasson-2004-isc/card.md), [hasson-2008-neurocinematics](../collection/action/hasson-2008-neurocinematics/card.md), [huth-2016-semantic-maps](../collection/language/huth-2016-semantic-maps/card.md), [saarimaki-2016-discrete-emotions](../collection/emotion/saarimaki-2016-discrete-emotions/card.md)

### 2. EEG translation lag varies by strand

Each strand has at least one fMRI anchor paper; the lag to the EEG analogue varies:

| Strand | fMRI anchor | EEG translation status |
|---|---|---|
| Psychophysics | hasson-2004-isc (2004) | dmochowski-2012 (8-year lag); translation substantially complete |
| Language | lerner-2011 (2011) | crosse-2016 toolbox (5-year lag); naturalistic application pending |
| Action | hasson-2008-neurocinematics (2008) | Laboratory mu-suppression (Pineda 2005, pre-dates fMRI anchor); naturalistic EEG translation still absent |
| Emotion | nummenmaa-2012 (2012) | No naturalistic EEG; fMRI discrete-emotion work ongoing (Saarimaki 2016, Kragel 2019); scalp-EEG translation speculative |

### 3. fMRI dominance across the corpus

11 of 15 corpus entries are primarily fMRI studies (including the 3 iEEG-adjacent entries). The 4 entries with EEG content are: dmochowski-2012 (EEG ISC), dmochowski-2014 (EEG ISC), pineda-2005 (EEG lab review), crosse-2016 (EEG toolbox). This is not a failure of the collection — it reflects the actual state of the literature. The direction paper should acknowledge this explicitly.

### 4. Stimulus heterogeneity is a confound risk

Stimuli across the corpus are highly heterogeneous: Walking Dead (dmochowski-2014), Dog Day Afternoon (honey-2012), James Bond (bartels-2004), Hitchcock shorts (hasson-2008, dmochowski-2012), emotionally categorised clips (nummenmaa-2012, saarimaki-2016), audiobook stories (lerner-2011, brennan-2016), Moth Radio Hour stories (huth-2016). None of these is The Present (the HBN movie stimulus). The direction paper should flag that cross-study generalisation assumes the EEG-SNR gradient is stimulus-independent — an assumption that has not been formally tested.

---

## Boomerang log (appended by Phase 4 paper-review)

### Review run — 2026-06-12

**Overall verdict:** Major revision. Theoretical framing and SNR-ladder argument are coherent; developmental gap identification is the strongest original contribution. Two critical issues and six major concerns require action before any submission.

---

#### Critical issues (block publication)

**C1 — Corpus terminates ~2016; a decade of directly relevant work is missing.**
The absence claims in emotion (Section 5) and action (Section 3) are the paper's most policy-relevant findings, but they cannot be validated on a pre-2017 corpus. Specific missed work that directly bears on those claims:
- *EEG ISC:* Poulsen et al. 2017 (*Scientific Reports*), Kaneshiro et al. 2020 (*NeuroImage*)
- *mTRF / language:* Broderick et al. 2018 (*Current Biology*) — semantic dissimilarity tracking in EEG; Di Liberto et al. mTRF multi-level linguistic work — partially challenges the "hard SNR ceiling" claim for EEG semantics
- *Event-boundary EEG:* Baldassano et al. 2017 (*Neuron*, fMRI HMM), Pu et al. (2020/2022), Keidel et al. 2021 — some EEG boundary work exists; the "untested" framing needs scoping
- *Emotion EEG:* Zheng & Lu 2015 (*IEEE Trans. Autonomous Mental Dev.*), Duan et al. 2021 (SEED-IV) — continuous EEG emotion recognition under film clips; these are counterexamples to "three nested absences" as written
- *HBN dataset:* Alexander et al. 2017 (*Scientific Data*) — primary HBN paper is not cited; Section 6 relies on the dataset but never references its description paper

**Loop-back trigger → Phase 1:** Run targeted collection pass to add post-2016 papers in (a) EEG-ISC replication/scaling studies, (b) mTRF multilevel linguistic tracking, (c) EEG event-boundary work, (d) EEG emotion under film, (e) HBN dataset paper. Update strand cards and BibTeX files.

**C2 — Kragel et al. 2019 DOI is unverified (flagged in the manuscript itself).**
The 404-flagged citation must be resolved before submission. Reviewer notes the correct DOI is 10.1126/sciadv.aaw8262 and that it is open-access on PubMed Central (PMCID PMC6636984). Verify the claim it supports (emotion-discriminative information in visual cortex) against the full text; remove the inline error flag.

**Loop-back trigger → Phase 1 (targeted):** Retrieve and verify Kragel 2019 via PubMed Central. Update `kragel-2019-emotion-classifiers/meta.json` and card.

---

#### Major concerns (require revision)

**M1 — Language SNR ceiling vs. mTRF feasibility are not reconciled (Section 4).**
Paper simultaneously claims a "hard SNR ceiling" for EEG semantic tracking and that mTRF infrastructure is "in place." Broderick et al. 2018 and Di Liberto multi-level work partially push back on the total-collapse framing. Revise to state what EEG language tracking can and cannot recover, with quantitative calibration from these post-2016 studies.

**M2 — Action absence claim needs precise scoping (Section 3).**
"Has not been tested in this corpus" implies a field-wide absence. Must be scoped explicitly as "within the reviewed literature through [year]" so as not to mislead readers about the current state.

**M3 — Honey et al. 2012 TRW → scalp EEG inference is not in the cited paper (Section 2, para 4).**
The claim that scalp EEG integrates short- and long-TRW contributions is the author's inference, not a Honey et al. finding. Should be flagged as interpretive.

**M4 — Developmental gap claim needs quantitative grounding and HBN citation (Section 6).**
The absence of developmental cohorts is real but rests on a pre-2017 corpus. Add Alexander et al. 2017 (primary HBN paper) and any published HBN EEG movie-watching analyses. If post-2017 developmental naturalistic-viewing studies exist (from updated corpus), they should narrow or qualify the gap claim.

**M5 — Emotion section conflates deep limbic inaccessibility with ACC/PFC inaccessibility (Section 5).**
ACC frontal midline theta (Fm-theta, Fz/FCz) is a documented EEG marker of affective processing (Cavanagh & Frank 2014, *Trends in Cognitive Sciences*; Inanaga 1998). The scalp-projection argument is valid for amygdala but overstated for ACC. Revise to distinguish deep subcortical vs. prefrontal affective signals.

**M6 — EST "P300-adjacent" prediction is underspecified (Section 3, para 3).**
Needs grounding in existing ERP evidence for event-boundary responses (Chen et al. 2017 *J. Cogn. Neurosci.*; Pu et al. 2020 *Neuropsychologia*: N400 at boundaries) to justify the specific component prediction.

---

#### Minor concerns

- Section 2: ISC percentages (30% of cortex vs. 65% correlation) not contextualised as different metrics from different papers — add brief clarifying note.
- Introduction: "methodological freedom" antecedent ambiguous — specify it refers to freedom from an explicit stimulus model.
- Section 2, para 3: R² range 36–43% is slightly inconsistent with r = 0.60–0.68 (r=0.68² = 0.46, not 0.43) — verify against Dmochowski 2014.
- Abbreviation handling: "EST" defined but used only once (Section 3); bare "TRF" vs "mTRF" needs one-time parenthetical clarification in Section 4.
- Working thesis/abstract: "clear translation paths" for language should acknowledge the SNR ceiling for internal consistency with Section 4 body.
- Add acknowledgments, COI statement, and funding disclosure before any journal submission.

---

#### Phase loop-back actions

| Priority | Action | Target |
|---|---|---|
| High | Retrieve Kragel 2019 via PMC; update card and meta.json | Phase 1 targeted |
| High | Add post-2016 papers: mTRF linguistic tracking, EEG emotion under film, EEG event-boundary ERP, HBN dataset paper, EEG ISC scaling studies | Phase 1 collection pass |
| High | Revise emotion "three nested absences" claim after corpus update | Phase 3 loop-back |
| High | Revise language SNR ceiling argument with Broderick 2018 calibration | Phase 3 loop-back |
| Medium | Add HBN primary citation (Alexander et al. 2017) to Section 6 | Phase 3 loop-back |
| Medium | Scope action absence claim with explicit corpus date | Phase 3 loop-back |
| Medium | Distinguish ACC/prefrontal from deep limbic in emotion scalp-projection argument | Phase 3 loop-back |
| Low | Fix ISC percentage contextualisation, abbreviation cleanup, Dmochowski 2014 R² | Phase 3 loop-back |
