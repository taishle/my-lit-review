# Signal-to-Noise Ladder

Ranking of the four analytical perspectives by typical EEG signal-to-noise ratio (SNR) under naturalistic movie watching, from most tractable (top) to least (bottom). Citations to specific corpus cards follow each tier. Abbreviations: EEG (electroencephalography), fMRI (functional magnetic resonance imaging), iEEG (intracranial EEG / ECoG), ISC (intersubject correlation), mTRF (multivariate temporal response function), SNR (signal-to-noise ratio), TRW (temporal receptive window).

---

## Tier 1 — Established in EEG: Psychophysics

**Basis for ranking:** ISC in EEG under naturalistic viewing is directly demonstrated in two corpus entries, with significant effects (correlated windows up to 33% of film duration) and validated against real-world audience data.

**Evidence:**
- [dmochowski-2012-eeg-correlated-components](../collection/psychophysics/dmochowski-2012-eeg-correlated-components/card.md): correlated components significant for ~33% of Hitchcock clip duration; frontal theta and parietal alpha/beta are robust ISC correlates.
- [dmochowski-2014-audience-engagement](../collection/psychophysics/dmochowski-2014-audience-engagement/card.md): EEG ISC from n = 12–16 subjects explains 36–43% of Nielsen viewership variance; r = 0.40 with Twitter activity.

**Why psychophysics leads:** ISC is inherently a measure of the shared low-level processing of the stimulus — luminance, motion energy, scene cuts, audio amplitude modulation. These are the same features that drive early sensory cortex, which has the strongest scalp EEG signal and the shortest TRW (Honey 2012, Lerner 2011). The psychophysics layer has a natural scaffold of short-TRW, high-amplitude EEG components (N1, P2, alpha suppression) that are well-characterised.

---

## Tier 2 — Infrastructure exists; naturalistic application pending: Language

**Basis for ranking:** The mTRF Toolbox provides the methodological infrastructure for continuous EEG speech tracking and recovers N1/P2-equivalent components. The fMRI TRW hierarchy (Lerner 2011) predicts which frequency bands should carry sentence-level and paragraph-level language structure. Neither is demonstrated in naturalistic movie-watching EEG in this corpus.

**Evidence:**
- [crosse-2016-mtrf](../collection/language/crosse-2016-mtrf/card.md): ridge-regression TRFs recover speech envelope → EEG N1/P2 with high fidelity; toolbox enables EEG speech tracking.
- [lerner-2011-timescales](../collection/language/lerner-2011-timescales/card.md): fMRI hierarchy predicts delta (<2 Hz) and theta (4–8 Hz) as sentence/paragraph-tracking bands in EEG, but this is an inference, not a direct measurement.

**Why language ranks second:** Speech is a strong, temporally structured continuous stimulus that should drive robust delta/theta phase tracking in superior temporal cortex. However, movie dialogue competes with soundtrack and visual action; the SNR relative to isolated story listening is lower. The fMRI-to-EEG translation gap for semantic content (Huth 2016's 985-dimensional space) is large; only low-dimensional projections (envelope, coarse category) are plausibly recoverable in scalp EEG.

---

## Tier 3 — Laboratory EEG exists; naturalistic translation absent: Action

**Basis for ranking:** Mu suppression (8–13 Hz, rolandic) is robustly established as an EEG mirror-system index in controlled action-observation paradigms. However, no corpus entry demonstrates mu suppression during continuous naturalistic movie watching. The noise floor rises under naturalistic conditions because motion energy, luminance transients, and ocular artefacts co-vary with action content.

**Evidence:**
- [pineda-2005-mu-suppression](../collection/action/pineda-2005-mu-suppression/card.md): mu suppression during action observation established in controlled laboratory paradigms; modulated by biological plausibility and motor expertise.
- [zacks-2007-event-segmentation](../collection/action/zacks-2007-event-segmentation/card.md): predicts transient P300-adjacent EEG responses at event boundaries; not tested under continuous movie EEG in this corpus.

**Why action ranks third:** Mu suppression is confounded with occipital alpha (similar frequency band, different topography) under naturalistic viewing. The action signal requires isolating rolandic from occipital sources, which is tractable but demanding. Event-boundary EEG responses under naturalistic viewing are predicted by EST (Zacks 2007) but untested. The fMRI evidence (Hasson 2008, Bartels 2004) establishes the signal exists; the EEG translation is the strand's defining open problem.

---

## Tier 4 — EEG translation absent; most underspecified: Emotion

**Basis for ranking:** No corpus entry demonstrates any emotion-specific EEG measure under naturalistic continuous viewing. The fMRI evidence establishes that emotional content drives limbic ISC (Nummenmaa 2012) and that discrete-emotion patterns are classifiable (Saarimaki 2016, Kragel 2019), but the EEG equivalent at scalp level has not been tested in naturalistic paradigms in this corpus.

**Evidence:**
- [nummenmaa-2012-emotion-sync](../collection/emotion/nummenmaa-2012-emotion-sync/card.md): emotion ISC in amygdala, insula, ACC, DMN established in fMRI.
- [saarimaki-2016-discrete-emotions](../collection/emotion/saarimaki-2016-discrete-emotions/card.md): six basic emotion patterns decodable in fMRI from naturalistic clips.

**Why emotion ranks last:** Amygdala and limbic cortex have weak scalp EEG projections. Frontal alpha asymmetry (the most common EEG affect measure) has low spatial specificity and is confounded by attention and arousal. Continuous affect time-courses are harder to annotate than discrete events, making regression-based approaches difficult. Discrete-emotion classification in EEG requires classifier generalisation from fMRI to a spatially degraded modality — an untested leap. The developmental trajectory is doubly absent.

---

## Ranking summary

| Tier | Perspective | EEG naturalistic-viewing evidence |
|---|---|---|
| 1 | Psychophysics | ISC directly established; band signatures documented |
| 2 | Language | mTRF infrastructure exists; naturalistic application pending |
| 3 | Action | Lab EEG (mu) established; naturalistic translation absent |
| 4 | Emotion | No EEG naturalistic evidence; fully fMRI-dependent |

This ladder directly instantiates the target thesis: the psychophysics layer is well established, language is emerging (tool ready, application pending), action is emerging (signal predicted, not yet demonstrated naturalistically), and emotion is the least tractable at EEG scalp level.
