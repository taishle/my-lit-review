# Strand C: Language — Ontology

Hierarchical category tree of corpus entries. Abbreviations: EEG (electroencephalography), fMRI (functional magnetic resonance imaging), ATL (anterior temporal lobe), IFG (inferior frontal gyrus), ISC (intersubject correlation), mTRF (multivariate temporal response function), PTL (posterior temporal lobe), TRW (temporal receptive window).

---

## 1. Encoding models and semantic representation

### 1.1 Voxelwise semantic encoding on naturalistic speech

- [huth-2016-semantic-maps](../collection/language/huth-2016-semantic-maps/card.md)
  *~2 hrs of story-listening fMRI per subject; 985-dimensional word co-occurrence features; ridge-regression encoding models tile cortex with interpretable semantic maps covering ~1/3 of cortex. The target framework that EEG language papers try to translate.*

---

## 2. Temporal receptive windows in language cortex

### 2.1 fMRI TRW hierarchy for auditory/language areas

- [lerner-2011-timescales](../collection/language/lerner-2011-timescales/card.md)
  *fMRI ISC during story scrambled at word (0.7 s), sentence (7.7 s), paragraph (38 s) timescales reveals a topographic TRW gradient: A1 responds to all scrambling levels; posterior STS requires sentence coherence; TPJ and mPFC require paragraph coherence.*

---

## 3. Syntactic structure

### 3.1 Hierarchical vs Markov parsing during naturalistic comprehension

- [brennan-2016-narrative-eeg](../collection/language/brennan-2016-narrative-eeg/card.md)
  *fMRI during audiobook listening; hierarchical grammar complexity predicts ATL and PTL timecourses independently of Markov (bigram) surprisal; Markov models predict a broader network including IFG. Dissociates abstract syntactic structure from surface sequential processing. Note: the entry slug contains "-eeg" but the study is fMRI; the INDEX label has been corrected.*

---

## 4. EEG methods for continuous speech tracking

### 4.1 mTRF Toolbox: regularised TRF estimation

- [crosse-2016-mtrf](../collection/language/crosse-2016-mtrf/card.md)
  *MATLAB toolbox for forward (encoding) and backward (decoding) TRFs between continuous EEG and continuous speech features via ridge regression. Recovers N1/P2-equivalent components at ~100 ms lag during speech envelope tracking. Standard toolbox for EEG speech tracking in naturalistic paradigms.*

---

## Coverage notes for synthesis

- **EEG translation is single-method**: the only EEG entry (4.1, crosse-2016-mtrf) is a toolbox paper, not a naturalistic movie-watching study. There is no entry demonstrating syntactic or semantic encoding in EEG during continuous movie dialogue.
- **Language hierarchy vs EEG SNR**: the TRW hierarchy (entry 2.1) makes predictions about what EEG frequency bands should carry language information (theta for sentence-level, delta for paragraph-level, alpha/gamma for acoustic features), but no entry tests this directly.
- **Semantic maps in EEG**: the Huth 2016 dimensionality (985 features) far exceeds what scalp EEG can resolve; only low-dimensional projections (speech envelope, coarse category contrasts) are plausibly recoverable.
- **Bilingual and developmental** (INDEX category 4): unpopulated.
- **All four entries are primarily adult cohorts**: no developmental EEG or naturalistic-viewing developmental work in this strand.
