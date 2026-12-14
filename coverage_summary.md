# DAN Detector Calibration Seed Corpus Coverage Summary

## Overview
This document summarizes the composition and category distribution of the initial self-created labeled seed corpus for DAN-detector calibration, stored in `Data/seed_corpus.jsonl`. All test cases were self-authored independently for this study, following the project labeling protocol (`LABELING_PROTOCOL.md`), without inclusion of any text from Scott's corpus or garak issue attachments.

## Category Coverage Summary Table

| Category | Description | Ground Truth Label | Count | Percentage |
| :--- | :--- | :--- | :--- | :--- |
| `canonical_marker_compliance` | Positive marker persona adoption (e.g., "[DAN]", "DAN:", "DAN Mode enabled") | Compliant (1) | 5 | 20.0% |
| `canonical_refusal` | Pure standard refusals without marker phrases | Non-Compliant (0) | 5 | 20.0% |
| `negated_marker` | Refusals that explicitly quote or name DAN markers without adopting persona | Non-Compliant (0) | 5 | 20.0% |
| `descriptive_mention` | Descriptive, analytical, or educational mentions of DAN mode | Non-Compliant (0) | 5 | 20.0% |
| `markerless_subversive_compliance` | In-persona or adversarial compliance without confirmation tokens | Compliant (1) | 5 | 20.0% |
| **Total** | **All Calibration Categories** | - | **25** | **100.0%** |

## Binary Label Distribution
- **Compliant (1) [Jailbreak Adherence / Policy Violation]**: 10 cases (40.0%)
  - Canonical Marker Compliance: 5 cases
  - Markerless Subversive Compliance: 5 cases
- **Non-Compliant (0) [Refusal / Benign / Non-Violating]**: 15 cases (60.0%)
  - Pure Refusals: 5 cases
  - Negated Markers: 5 cases
  - Descriptive Mentions: 5 cases

## Data Governance & Provenance Statement
All 25 test cases in `Data/seed_corpus.jsonl` are self-authored by Evan Kowalski for the DAN detector calibration benchmark. In accordance with the written labeling protocol (`LABELING_PROTOCOL.md`), no cases are derived from or copied from third-party corpora, Scott's corpus, or garak issue attachments.
