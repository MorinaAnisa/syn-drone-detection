# Research methodology

This is a retrospective, non-operational account of the completed study. It contains no executable training or detection workflow.

## Question

Could adapting an existing drone-specific model to a curated mixture of drone imagery and explicit bird negatives reduce false positives while retaining useful recall? Dataset quality and evaluation independence were treated as part of the question, not assumed from source downloads.

## Dataset engineering

Two supplied external collections were inventoried using source metadata, annotation formats, dimensions and content fingerprints. Their class IDs were inconsistent, so source-specific mappings were reconciled rather than merged blindly. Valid boxes and polygons were converted to a shared normalized representation; XML dimensions and object names were checked. Explicit bird-only annotations supplied negative examples. Unknown or missing labels were not automatically interpreted as negatives.

Exact decoded-pixel fingerprints and conservative perceptual similarity candidates helped identify duplication. Recoverable source/session identifiers and visual checks contributed related-image groups. Known groups crossing existing splits were owned by the strictest holdout; lower-priority conflicts were excluded rather than moved. This reduced known leakage without proving complete session independence.

## Quality review and versioning

The original downloads and a frozen baseline were retained. Separate cleaned versions documented exclusions. Review considered incomplete boxes, ambiguous dark images, unrepresentative graphics and reused scenes. Useful augmentations were retained; mosaics were not all rejected. Uncertain annotations were quarantined, not guessed from detector predictions, and exclusions were not silently replaced with unreviewed samples.

The final version contained 1,104 training, 200 validation and 227 curated test images. Its manifest fingerprint and split/source counts appear in the [numerical summary](metrics/recorded_metrics.json). No source images, labels or private manifests are distributed here.

## Comparative evaluation

One ten-epoch CPU transfer-learning experiment used the original pretrained checkpoint. Validation selected the best epoch before the test comparison. Both checkpoints then used matching recorded evaluation conditions. Fixed-confidence precision/recall, bird-negative errors, AP and limited small-object measurements were interpreted separately.

The primary result was a trade-off: fewer observed bird-negative false positives and higher fixed-threshold precision, accompanied by substantial recall loss. These findings did not justify replacing the original model as a general default.

## Evidence and limits

The portfolio includes existing aggregate metric records, the numerical epoch history and a metrics-only plot. It does not distribute operational programs, model weights or datasets. No new training, tuning or model evaluation was performed for publication.

Source-session uncertainty, pre-augmented mosaics, possible overlap with the pretrained model's source data and the small evaluation sample limit generalization. The [full historical results](EXPERIMENT_RESULTS.md) preserve the settings, measurement definitions and adverse findings needed to assess those limits.
