---
slug: dmochowski-2012-eeg-correlated-components
type: paper
strand: psychophysics
year: 2012
authors: [Dmochowski, Sajda, Dias, Parra]
venue: Frontiers in Human Neuroscience
doi: 10.3389/fnhum.2012.00112
url: https://doi.org/10.3389/fnhum.2012.00112
license: CC-BY
modalities: [eeg]
tags: [correlated-components, naturalistic-viewing, isc, engagement, theta, alpha, orbitofrontal, cingulate]
relevance: high
imported_from: null
added: 2026-06-05

pdf_status: archived
pdf_path: null
md_path: source.md
md_quality: clean
---

# Correlated Components of Ongoing EEG Point to Emotionally Laden Attention

## TL;DR

Introduces correlated components analysis (CCA) for EEG: a spatial-filter decomposition that extracts maximally correlated EEG components across repeated viewings of the same film, giving the EEG analogue of the fMRI ISC measure from Hasson 2004.

## Summary

Dmochowski and colleagues present a generalized eigenvalue decomposition that finds linear combinations of EEG electrodes whose outputs are maximally correlated between two viewings of the same film clip. Unlike electrode-wise or voxel-wise correlation, the method pools signal across the scalp to recover distributed sources. Twenty subjects watched three 6-min clips (Hitchcock, Leone, outdoor control) twice each. The first correlated component was statistically significant for ~33% of the Hitchcock clip, with peaks tightly co-localised with high-suspense moments (gun trigger close-ups). A second viewing or temporal scrambling reduced correlations sharply. Spectral analysis during high-ISC windows showed frontal theta increases and parietal/occipital alpha and beta decreases; sLORETA source localisation implicated cingulate and orbitofrontal cortex.

## Relevance

This is the psychophysics strand's primary EEG ISC reference: the first paper to operationalise ISC in EEG using a principled spatial decomposition rather than electrode-by-electrode correlation. The band-specific signatures (frontal theta up, parietal alpha/beta down) provide concrete spectral targets for any EEG naturalistic-viewing analysis. The correlated components framework is the direct antecedent of the joint-decorrelation and reliable-components methods used in later HBN-adjacent work.

## Notable details

- 20 subjects, three 6-min film clips each shown twice; 64-channel BioSemi ECoG at 512 Hz.
- Correlated components analysis (CCA): symmetric generalized eigenvalue problem, regularised by truncating covariance to K strongest principal components.
- First component: ~33% of "Bang! You're Dead" clip significantly correlated (FDR-corrected). Control clip: near-zero extended significance.
- Temporal scrambling of clip: significant reduction in ISC compared to intact.
- Band-specific signatures: frontal theta increase, parietal/occipital alpha and beta decrease during high-ISC windows.
- Source localisation (sLORETA): cingulate and orbitofrontal cortex.
- 384 citations as of 2026-06-05.

## Open questions

- Sample size (20 subjects) and single-session design limit test-retest characterisation.
- The method assumes stationarity of spatial filters across time; later extensions (DSS, JD) relax this.
- Developmental trajectory of EEG ISC under naturalistic viewing is not addressed.
- Whether the frontal theta increase reflects engagement per se or an arousal confound is unresolved.

## Citations

- Primary: `dmochowski2012correlated` in `psychophysics.bib`
- Related:
  - Hasson et al. 2004, fMRI ISC (`hasson2004isc`, lives in the psychophysics strand)
  - Dmochowski et al. 2014, audience preferences and ISC (`dmochowski2014audience`)
  - Honey et al. 2012, slow timescales and TRWs (`honey2012timescales`)
