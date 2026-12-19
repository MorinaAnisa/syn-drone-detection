# SYN

**Computer vision research portfolio documenting dataset engineering, transfer learning and comparative model evaluation.**

**Anisa Morina** was the sole developer of the local SYN software implementation, using **AI-assisted development**. The work originated in a hackathon context. This public portfolio presents the research process and recorded findings, rather than an operational drone-detection or tracking application.

## Research focus

The study examined a practical computer vision trade-off: whether adapting a pretrained drone-specific model to additional drone and bird imagery could reduce false-positive detections without sacrificing recall. It also investigated how annotation inconsistency, pre-augmentation and related captures affect evaluation credibility.

The documented work covers:

- Reconciling source classes and normalizing box, polygon and XML annotations.
- Separating explicit bird-negative examples from uncertain or missing labels.
- Identifying duplicates and related images, preserving holdouts and versioning quality-reviewed subsets.
- Completing one CPU transfer-learning experiment and comparing the original and selected checkpoints under matching settings.
- Reporting both beneficial and adverse results, including limited small-object evidence.

See [research methodology](docs/RESEARCH_METHODOLOGY.md) and [the full recorded experiment](docs/EXPERIMENT_RESULTS.md).

## Recorded findings

The historical experiment completed **10 epochs** in **2 h 12 m 28 s** of training-call wall time. Validation selected **epoch 8** before the curated test comparison.

At confidence **0.35** and matching IoU **0.5**, the recorded test results were:

| Measurement | Original model | Fine-tuned model |
|---|---:|---:|
| Precision | 0.8851 | 0.9274 |
| Recall | 0.9686 | 0.7233 |
| Bird-negative false-positive boxes | 17 | 0 |
| Small-object recall | 19/22 | 5/22 |

Fine-tuning reduced observed bird-negative false positives but **substantially reduced recall**. It was not globally superior. The original model remained the local application's default. The test split was a curated holdout, not a fully independent field benchmark.

The [results document](docs/EXPERIMENT_RESULTS.md) distinguishes fixed-threshold precision/recall from Ultralytics operating-point metrics and AP. [Sanitized numerical summaries](docs/metrics/recorded_metrics.json) and [epoch history](docs/metrics/training_history.csv) reproduce existing records; no new experiment was run for publication.

![Existing training and validation curves from the recorded experiment](docs/media/training-results.png)

## Illustrative media

The following are archived illustrations of the historical interface, not a live service or an operational software release.

![Archived synthetic interface illustration, including a clearly labeled simulated radar](docs/media/simulation-dashboard.jpg)

The target, bearing and radar in this illustration are **synthetic**. They do not represent measured physical positions.

![Archived prediction-interface illustration on attributed close-up footage](docs/media/ai-dashboard.jpg)

Underlying footage: **Foto: Jonn Leffmann / Wikipedia**, [Hovering drone in slow motion - Ystad 2026](https://commons.wikimedia.org/wiki/File:Hovering_drone_in_slow_motion_-_Ystad_2026.webm), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). It was resized, re-encoded without audio and annotated; this still was extracted from the archived demonstration. It is a favorable close-up illustration, not evidence of general field accuracy. [Full media attribution](docs/media/README.md).

## Limitations

Unknown source-session relationships, reused mosaic panels and annotation uncertainty limit the dataset. Only eight validation and 22 test boxes met the small-object definition. The experiment's reduced bird-negative errors do not establish robustness to all birds or deployment conditions. A short validation decline is compatible with overfitting or noise, not proof of a particular cause. Historical timing is not a promise of live performance.

## Author, scope and rights

[Anisa Morina](CONTRIBUTIONS.md) is credited as the sole software implementation developer, with AI assistance. Third-party models, libraries, datasets and footage remain their creators' work.

This repository contains documents, aggregate numerical results and three illustrative images. **Operational detection/tracking code, deployable weights, training scripts, datasets and integration material are excluded.** The original local workspaces and research artifacts were preserved.

[Publication checks and exclusions](docs/PUBLICATION_CHECKS.md) explain the reviewed scope. [Third-party notices](THIRD_PARTY_NOTICES.md) and [rights information](RIGHTS_AND_LICENSING.md) identify applicable terms. No blanket open-source software license is assigned to this documentation portfolio.
