---
slug: crosse-2016-mtrf
type: paper
strand: language
year: 2016
authors: [Crosse, Di Liberto, Bednar, Lalor]
venue: Frontiers in Human Neuroscience
doi: 10.3389/fnhum.2016.00604
url: https://doi.org/10.3389/fnhum.2016.00604
license: CC-BY
modalities: [eeg]
tags: [mtrf, temporal-response-function, speech-tracking, ridge-regression, forward-model, backward-model, toolbox, matlab]
relevance: high
imported_from: null
added: 2026-06-05

pdf_status: archived
pdf_path: null
md_path: source.md
md_quality: clean
---

# The Multivariate Temporal Response Function (mTRF) Toolbox: A MATLAB Toolbox for Relating Neural Signals to Continuous Stimuli

## TL;DR

Introduces the mTRF Toolbox: regularised ridge regression for computing forward (encoding) and backward (decoding) temporal response functions between continuous EEG and continuous speech features, the standard toolbox for EEG speech-tracking in naturalistic listening paradigms.

## Summary

Crosse and colleagues describe the mathematical foundations and implementation of the mTRF Toolbox, a MATLAB package for fitting temporal response functions (TRFs) between continuous stimuli and continuous EEG signals using regularised ridge regression. Forward TRFs (stimulus → EEG) are neurophysiologically interpretable; backward models (EEG → stimulus) enable stimulus reconstruction. The paper motivates the approach by contrasting it with event-related potential methods, which require discrete trial structure. The toolbox provides optimised regularisation via leave-one-out cross-validation and includes examples for speech envelope tracking, establishing that TRFs at lag ~100 ms recover the canonical N1/P2 response components. The mTRF framework enables analysis of continuous naturalistic speech without segmentation.

## Relevance

The language strand's primary methodological reference for EEG speech tracking. Any EEG study of narrative comprehension during naturalistic movie or story listening requires a framework for relating continuous acoustic features to continuous EEG; the mTRF toolbox is the standard solution. Its forward model gives a spatial and temporal encoding fingerprint analogous to an ERP, while backward models enable decoding. In the context of HBN movie-watching EEG, the mTRF approach would allow characterisation of how speech tracking varies across development.

## Notable details

- Forward model: TRF = (SᵀS + λI)⁻¹SᵀR, where S = lagged stimulus matrix, R = multichannel EEG, λ = ridge regularisation.
- Backward model: projects from all EEG channels simultaneously to stimulus domain (multivariate).
- Regularisation: λ selected by leave-one-out cross-validation on held-out segments.
- Speech envelope tracking: TRFs at ~100 ms lag recover N1/P2 components; negative deflection at 60–100 ms in auditory regions.
- Open-source MATLAB; also available in Python (MNE-compatible port).
- 662 citations as of 2026-06-05.

## Open questions

- Assumes linear, time-invariant (LTI) stimulus–response relationship; non-linearities (attention modulation, context) are absorbed into residuals.
- Channel selection for forward models requires pre-specification; the backward model sidesteps this but is not directly neurophysiologically interpretable.
- Application to developmental EEG (HBN) raises questions about how TRF shape and magnitude change across age and SNR varies with head size.

## Citations

- Primary: `Crosse2016TheMT` in `language.bib`
- Related:
  - Brennan et al. 2016, syntactic structure in naturalistic fMRI (`brennan2016narrative`)
  - Lerner et al. 2011, TRW hierarchy for language (`lerner2011timescales`)
  - Huth et al. 2016, semantic maps from continuous listening (`huth2016semanticmaps`)
