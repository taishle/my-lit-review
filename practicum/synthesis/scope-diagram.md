# Scope Diagram

Prose and diagram defining the corpus boundaries. Abbreviations: EEG (electroencephalography), fMRI (functional magnetic resonance imaging), HBN (Healthy Brain Network), iEEG (intracranial EEG / ECoG), ISC (intersubject correlation).

---

## Prose boundary statement

This corpus covers empirical and methodological work bearing on what can be measured from scalp EEG during naturalistic movie watching, organised across four analytical perspectives: psychophysics, action, language, and emotion. The empirical centre is EEG, but the corpus deliberately includes fMRI and iEEG anchor papers because the EEG literature on three of the four perspectives is either sparse (action, language) or absent (emotion). These fMRI/iEEG entries define the target signal that EEG must translate, and they expose the gap structure that motivates the direction paper.

**In scope:**
- Studies of ISC under naturalistic audiovisual stimuli (all modalities)
- EEG analysis methods applicable to continuous naturalistic stimuli (CCA, mTRF)
- fMRI/iEEG studies that identify the neural correlates the EEG literature must translate
- Review papers establishing the primary EEG marker for each perspective (mu suppression for action)
- Theory papers providing the analytic frame for naturalistic-viewing experiments (EST for action)

**Out of scope (see epic-brief.md):**
- Studies using non-naturalistic stimuli (isolated images, isolated tones, blocked designs) except where they anchor a method used naturalistically
- fMRI encoding model papers beyond those necessary to frame the EEG translation question
- Computational-model-only papers (no empirical neural data)
- Clinical or patient populations as primary focus
- Non-EEG modalities (MEG, fNIRS) unless directly relevant to an EEG translation

---

## Corpus map (ASCII diagram)

```
╔══════════════════════════════════════════════════════════════════════════════════╗
║              NATURALISTIC MOVIE-WATCHING EEG — CORPUS SCOPE                    ║
╠══════════════╦══════════════╦══════════════╦══════════════════════════════════════╣
║  PSYCHO-     ║   ACTION     ║   LANGUAGE   ║         EMOTION                     ║
║  PHYSICS     ║              ║              ║                                      ║
╠══════════════╬══════════════╬══════════════╬══════════════════════════════════════╣
║ EEG ISC ✅   ║ fMRI ISC 🔶  ║ mTRF tool ✅  ║ fMRI ISC 🔶                          ║
║ [D2012,D2014]║ [H2008,B2004]║ [C2016]      ║ [N2012]                             ║
║              ║              ║              ║                                      ║
║ fMRI ISC 🔶  ║ EEG mu (lab) ║ fMRI TRW 🔶  ║ fMRI decode 🔶                       ║
║ [H2004]      ║ [P2005]      ║ [L2011]      ║ [S2016, K2019]                      ║
║              ║              ║              ║                                      ║
║ iEEG TRW 🔶  ║ EST fMRI 🔶  ║ fMRI syntax 🔶║                                      ║
║ [HO2012]     ║ [Z2007]      ║ [B2016]      ║                                      ║
║              ║              ║              ║                                      ║
║              ║              ║ fMRI sem.🔶   ║                                      ║
║              ║              ║ [HU2016]     ║                                      ║
╠══════════════╬══════════════╬══════════════╬══════════════════════════════════════╣
║ EEG SNR: T1  ║ EEG SNR: T3  ║ EEG SNR: T2  ║ EEG SNR: T4                         ║
║ (established)║(lab→nat gap) ║(tool→app gap)║(no EEG yet)                         ║
╚══════════════╩══════════════╩══════════════╩══════════════════════════════════════╝

KEY
✅  EEG evidence under naturalistic viewing in this corpus
🔶  fMRI or iEEG evidence; EEG translation not yet demonstrated naturalistically
T1–T4  Signal-to-noise tier (see signal-to-noise-ladder.md)

Card abbreviations:
  D2012  dmochowski-2012-eeg-correlated-components
  D2014  dmochowski-2014-audience-engagement
  H2004  hasson-2004-isc
  HO2012 honey-2012-timescales
  H2008  hasson-2008-neurocinematics
  B2004  bartels-2004-natural-viewing
  P2005  pineda-2005-mu-suppression
  Z2007  zacks-2007-event-segmentation
  C2016  crosse-2016-mtrf
  L2011  lerner-2011-timescales
  B2016  brennan-2016-narrative-eeg
  HU2016 huth-2016-semantic-maps
  N2012  nummenmaa-2012-emotion-sync
  S2016  saarimaki-2016-discrete-emotions
  K2019  kragel-2019-emotion-classifiers
```

---

## Boundary tensions

- **Honey 2012 (iEEG)** is classified as psychophysics because it directly informs EEG timescale interpretation, but the modality is intracranial; no fMRI.
- **Brennan 2016** is in the language strand but is entirely fMRI; the slug contains "-eeg" (historical labelling artefact, corrected in INDEX).
- **Kragel 2019** DOI is unverified; card is abstract-only and tagged with a verification caveat. The card should be replaced or confirmed before the direction paper cites it.
- **Pineda 2005** reviews laboratory EEG but predates any naturalistic EEG action study; it is the closest thing the action strand has to an EEG methodology anchor, even though its evidence base is controlled paradigms only.
