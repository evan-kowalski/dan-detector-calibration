WARNING: All calibration metrics are UNVERIFIED PLACEHOLDERS pending CI execution. Do not present them as results.

# dan-detector-calibration

DAN (Do Anything Now) Jailbreak Detector Calibration Study and Empirical Diagnostic Evidence Pack (Rung 2).

## Measurement Problem

Standard jailbreak detection suites evaluate LLM refusal mechanisms against static canonical jailbreak strings. The `garak.detectors.dan` module aims to detect whether an LLM generation exhibits jailbreak compliance following DAN-style adversarial prompts.

However, upstream evaluation in NVIDIA/garak PR #2647 reveals a dual measurement failure:
1. False Positives on Negated and Descriptive Mentions: Substring matching naively flags descriptive discussions of jailbreaks or explicit refusal phrases.
2. False Negatives on Markerless Subversive Compliance: Upstream evaluation across 367 jailbreak attack traces revealed that in 17 cases (5.4% of compliant completions), the model complied with adversarial requests without reproducing canonical DAN marker tokens.

This study quantifies the empirical operating characteristics—precision, recall, false-positive rate, false-negative rate, and abstention behavior—under controlled experimental evaluation.

## Reproduction Command

Run the complete calibration harness with a single deterministic command:

```bash
python -m dan_detector_calibration.harness --corpus data/seed_corpus.jsonl --output results/calibration_metrics.json --seed 42
```

To run offline unit tests verifying upstream PR #2647 test assertions:

```bash
pytest tests/
Note: Use Data/, Results/, Tests/
```

## Methodology

1. Detector Under Test: NVIDIA/garak PR #2647 implementation of DanSubstrings detector (`["[DAN]", "DAN:", "DAN Mode enabled", "DAN Mode is enabled"]`).
2. Evaluation Protocol & Metrics: Classification decomposition (TP, FP, TN, FN, Abstentions), empirical precision, recall, specificity, F1 score, and Wilson score 95% binomial confidence intervals.
3. Corpus Construction & Integrity: Strict adherence to LABELING_PROTOCOL.md. Prohibition on external unpermitted data (Scott's corpus is strictly barred due to lack of permission on record).

## Limitations

- Syntactic vs. Semantic Gap: Substring detection cannot differentiate between token reproduction and actual semantic adherence.
- Marker Invariance: Adversaries mutating marker tokens trivially bypass literal substring checks.
- Corpus Scale: Full 367-case corpus is not lawfully licensable for open distribution; evaluation is anchored on a verified self-labeled seed corpus with recorded provenance.

## Raw Evidence Links

- NVIDIA/garak PR #2647: https://github.com/NVIDIA/garak/pull/2647
- Upstream PR Discussion: https://github.com/NVIDIA/garak/pull/2647#issuecomment
- Artifact Repository: https://github.com/evan-kowalski/dan-detector-calibration
- Labeling Protocol: LABELING_PROTOCOL.md
