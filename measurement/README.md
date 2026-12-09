# Measuring the replacement subject-detection models the way the camera scores them

This folder runs Nikon's stock detection models and the replacement models from
`expeed7-models` on a computer, turns their outputs into boxes and 0–1000 scores
with the camera's own score tables, and compares the two on labelled photos.

No model or firmware bytes are stored here. You supply:

- the `expeed7-models` checkout (stock and replacement model files),
- your own decoded Z6III C2.01 `MAIN.raw` (the score tables are read from it),
- test photos: COCO val2017 (everyday photos with outlined subjects) and
  CUB-200-2011 (close-up bird photos with eye positions).

Python 3 with numpy, torch (CPU) and Pillow.

## Files

| File | What it does |
| --- | --- |
| `pcnn.py` | Reads a model container and parses its command stream. |
| `runner.py` | Runs a model on images in ordinary float arithmetic (about 0.05 s per image). |
| `exact.py` | The accelerator's half-precision arithmetic, bit for bit (about 10 s per image). |
| `decode.py` | Camera score tables and box decoding for jobs 700, 740, 744, 750, 754. |
| `bench.py`, `bench_cub.py` | Run stock and replacement models over the test photos, clean and degraded. |
| `analyze.py`, `score_cub.py`, `matched.py`, `dig.py` | Scoring. |
| `head_bias.py`, `make_adjusted.py` | Find the confidence bias values in a model file and write an adjusted copy. |
| `check_parser.py`, `check_fast.py`, `check_exact.py`, `cross_check.py` | Checks against the public resource744 reference data. |
| `results/` | Compressed raw results of the 2026-12-09 run. |

## Checks that the reproduction is right

- The parser reproduces the public resource744 command list exactly (5,690 events) and reads all five detectors, stock and replacement, to the last byte.
- `exact.py` matches the published hardware outputs with 0 bit differences on both public test inputs.
- The fast runner gives the same detections as the exact one on 17–22 of 24 real photos per model, scores within a few points of 1000.

## Results (2026-12-09)

"Found" means a box centre lands on the labelled subject at a score at or above the
threshold stored beside the camera's score tables. The camera's real thresholds vary
by state and are not fully traced, so treat these as relative, not absolute.

| Detector | Subject found: stock → replacement | 3 stops under: stock → replacement | Frames without the subject left clean |
| --- | --- | --- | --- |
| Vehicle (750) | 23% → 36% | 0.5% → 12% | 99% → 99% |
| Airplanes (754) | 65% → 77% | 45% → 68% | 99% → 98% |
| People (700) | 67% → 67% | 35% → 46% | 93% → 94% |
| Animal (740) | 33% → 32% | 1% → 8% | 91% → 93% |
| Birds (744 V3), everyday photos | 46% → 28% | 32% → 7% | 87% → 99.5% |
| Birds (744 V3), close-ups: body | 98% → 86% | 81% → 61% | |
| Birds (744 V3), close-ups: eye | 82% → 90% | 43% → 60% | |

The bird model is a trade: better eyes and far fewer false alarms, but its body
detections score lower than the camera's thresholds expect. The cause is specific:
the stock model reports a body through three classes by box size, the replacement
reports one "whole bird" class, the camera scores that class at one box size only,
and the replacement's confidence there is low (median 0.34).

Adding a constant to the five confidence bias values of the bird model
(`make_adjusted.py`) recovers most of it:

| Bird model | Body found (clean / dark / small) | Eye found (clean / dark / small) | Clean frames without a bird (confident / any score) |
| --- | --- | --- | --- |
| stock | 98 / 81 / 94 | 82 / 43 / 27 | 87 / 48 |
| V3 | 86 / 61 / 56 | 90 / 60 / 53 | 99.5 / 80 |
| V3 + 1.0 | 91 / 79 / 77 | 94 / 75 / 68 | 93 / 8 |
| V3 + 1.25 | 92 / 82 / 80 | 95 / 78 / 71 | 90 / 2 |

The cost is many more low-score boxes, which matter only where the camera's
threshold is low. Not tested on a camera.

## Limits

Photos are resized to the detector's 384×256 input; the camera's own preparation of
that image is not reproduced. Jobs 740, 750 and 754 are decoded with the bird
detector's logic and their own tables (assumed, not traced). Tracking, target choice and focus are not modelled. The two
Auto-mode (signal-processor) models are not covered here.

## Credits and licence

The model-stream grammar, the arithmetic rules and the bird decoder logic come from
the public resource744 reproduction by WonderLantern
(https://github.com/WonderLantern/e7-bird-network); the code here is an independent
implementation checked against that project's published reference data.

Code in this folder: AGPL-3.0-only. The model files elsewhere in this repository are
not covered by that statement.
