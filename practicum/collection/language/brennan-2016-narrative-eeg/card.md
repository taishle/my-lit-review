---
slug: brennan-2016-narrative-eeg
type: paper
strand: language
year: 2016
authors: [Brennan, Stabler, Van Wagenen, Luh, Hale]
venue: Brain and Language
doi: 10.1016/j.bandl.2016.04.008
url: https://doi.org/10.1016/j.bandl.2016.04.008
license: publisher-paywall
modalities: [fmri]
tags: [syntax, hierarchical-grammar, markov, anterior-temporal-lobe, naturalistic-comprehension, fmri]
relevance: medium
imported_from: null
added: 2026-06-05

pdf_status: archived
pdf_path: null
md_path: source.md
md_quality: clean
---

# Abstract Linguistic Structure Correlates with Temporal Activity During Naturalistic Comprehension

## TL;DR

fMRI during naturalistic narrative listening shows that hierarchical grammars independently predict left anterior and posterior temporal lobe activity, while Markov (linear) models predict a broader network including IFG, dissociating abstract syntactic structure from surface-sequential processing.

## Summary

Brennan and colleagues recorded fMRI from subjects listening to an audiobook narrative while quantifying word-by-word processing complexity under two parsing models: a hierarchical context-free grammar and a Markov chain. Hierarchical grammar complexity independently predicted BOLD timecourses in left anterior temporal lobe (ATL) and left posterior temporal lobe (PTL), whereas Markov model predictions were significant across a broader network including inferior frontal gyrus (IFG). The dissociation suggests that ATL and PTL encode abstract, hierarchical syntactic representations, while IFG and the broader network reflect more general sequential processing. The naturalistic fMRI paradigm enables detection of continuous, incremental syntactic processing that is inaccessible in blocked designs.

## Relevance

For the language strand: provides evidence that abstract syntactic structure — not just acoustic features or semantic content — is reflected in fMRI timecourses during naturalistic narrative listening. This is directly relevant to the EEG translation question: if ATL encodes hierarchical structure during naturalistic listening, what EEG frequency bands carry this signal? The paper motivates searching for theta/gamma correlates of syntactic processing in EEG TRF analyses (Crosse 2016 toolbox).

## Notable details

- Parsing models: hierarchical probabilistic context-free grammar (surprisal-based) vs Markov chain (bigram surprisal).
- Stimulus: audiobook narrative; continuous fMRI during listening.
- Hierarchical grammar → left ATL and left PTL (independent of Markov predictor).
- Markov models → broader network including IFG (BA44/45) in addition to temporal regions.
- Result: ATL encodes hierarchical structure; IFG tracks linear sequential statistics.
- Note: this paper is fMRI-based, not EEG; the INDEX label "EEG signatures" is inaccurate.
- 191 citations as of 2026-06-05.

## Open questions

- fMRI-only; EEG/MEG equivalent for hierarchical syntax during naturalistic listening not demonstrated in this paper.
- Whether ATL hierarchical effects generalise from audiobook to movie soundtrack (with richer acoustic context) is untested.
- Developmental trajectory of syntactic processing during naturalistic narrative listening is uncharacterised.

## Citations

- Primary: `Brennan2016AbstractLS` in `language.bib`
- Related:
  - Lerner et al. 2011, TRW hierarchy in language cortex (`lerner2011timescales`)
  - Huth et al. 2016, semantic voxel maps (`huth2016semanticmaps`)
  - Crosse et al. 2016, mTRF toolbox for EEG speech tracking (`crosse2016mtrf`)
