# Recorded YOLO11s fine-tuning experiment

This document summarizes **one completed local experiment recorded on 22 November 2026**. No training, hyperparameter search or new model evaluation was performed for publication preparation. The original model remained the local implementation default. This public repository is a research documentation portfolio; operational code, dataset images, weights, training scripts/notebooks and raw run folders are excluded.

## Checkpoint and data provenance

The starting checkpoint was the [sapoepsilon YOLO11s drone detector](https://huggingface.co/sapoepsilon/yolov11s-drone-detector), loaded locally through Ultralytics with the class map {0: drone}. The publisher identifies an Ultralytics YOLO11s base and declares Apache 2.0. This declaration does not resolve every upstream licensing question; see [third-party notices](../THIRD_PARTY_NOTICES.md). Publisher benchmark claims are not results from SYN.

The two supplied external collections were:

- **Bird vs Drone:** a merged local download containing bird/drone imagery, augmented frames, a Pexels-sourced description and [Roboflow Drone metadata](https://universe.roboflow.com/drone-3doih/drone-76w4q). Bundled metadata declares CC BY 4.0 but gives conflicting counts. It does not establish complete image-level provenance for the merged collection.
- **Drone Dataset (UAV)** by Mehdi Özel: [user-confirmed Kaggle source](https://www.kaggle.com/datasets/dasmehdixtr/drone-dataset-uav) and [author repository](https://github.com/dasmehdix/drone-dataset). The repository describes web imagery and extracted video frames. This collection was not identified as DUT. Individual web-image redistribution rights remain unresolved.

The completed run used these external collections, **not a retained dataset of personal drone photographs**. Downloaded originals and the frozen baseline were preserved locally; publication contains numerical summaries only.

## Annotation normalization

Final labels use one class, **0 = drone**, in YOLO center-x, center-y, width, height format normalized to source-image dimensions.

| Source format | Preparation |
|---|---|
| YOLO boxes | Validate finite coordinates, positive extents and image bounds; reconcile source class IDs before emitting class 0 |
| Normalized polygons | Validate all vertices in [0,1]; convert min/max vertex coordinates to an enclosing rectangular box |
| Pascal VOC XML | Check image dimensions and drone object names; convert xmin/ymin/xmax/ymax to normalized center/extent using actual width/height |

Bird vs Drone used inconsistent export-specific IDs: BTR training and BV validation named bird subsets used class 0, while BT test used class 1; DTR/DV/DT identified drone subsets. Mapping was reconciled using source names, metadata and visual review, rather than one universal source-class assumption. Drone Dataset's YOLO/XML mapping was drone at class 0.

Explicit bird-only source annotations became empty drone labels in the derived dataset. Missing/empty unconfirmed source labels were not automatically treated as negatives. Unknown classes, malformed labels, invalid coordinates and conflicts were excluded. Original source annotations were not overwritten.

The final manifest describes 802 images as mixed YOLO boxes/polygons, 572 as YOLO and 157 as Pascal VOC XML. These are image-format classifications, not counts of individual polygons. Source totals were 1,157 Bird vs Drone and 374 Drone Dataset (UAV) images.

## Duplicate and leakage controls

The preparation inventory recorded source paths, original splits, sessions where recoverable, annotation mappings, SHA-256 file/decoded-pixel hashes and perceptual features. Exact decoded-pixel duplicates were not repeated. Near-duplicate candidates required pHash distance ≤4, dHash distance ≤6 and mean RGB differences within 12. Recoverable Roboflow source stems and XML video folders contributed grouping.

Known groups were kept indivisible. For groups crossing existing splits, the highest-priority holdout owned the group: test, then validation, then training. Conflicting samples from lower-priority original splits were excluded, not moved into a new split. Unsplit groups used a seeded approximate 70/15/15 assignment; the initial CPU subset capped group contribution and balanced sources/target sizes/negatives.

The final review used source identifiers, visual inspection and additional image-correlation/ORB geometry checks. A bounded scan checked top-two test candidates per non-test image above normalized correlation 0.90; it was not exhaustive. Confirmed shared scenes and conservative foto/moto/yoto extraction families were grouped. Related lower-priority copies were excluded. No automatic box correction based on detector predictions was performed.

Many images were pre-augmented mosaics. Hashing cannot reconstruct every parent image or prove source-session independence; related captures may remain. Independence from the original pretrained detector's own training data was not established.

## Quality review and versions

The frozen baseline was retained alongside separate cleaned versions:

| Dataset version | Train | Validation | Test |
|---|---:|---:|---:|
| Frozen baseline | 1,200 | 240 | 240 |
| quality_review_v1, intermediate | 1,108 | 200 | 228 |
| **quality_review_v2, used for training** | **1,104** | **200** | **227** |

Visual screening covered 1,282 unique baseline images, including all 443 bird negatives and 618 images with boxes near image edges. Broad screening used contact sheets, with enlarged concerns and side-by-side pairs; it was not pixel-level certification of every instance. Useful mosaics were not categorically rejected.

Quality decisions excluded 31 images with confirmed annotation problems under a whole-visible-craft convention, 53 requiring manual review and nine unrepresentative graphics/collages. Ninety images had split-conflict exclusions; 34 overlapped the quality exclusions, for **149 unique excluded samples**. No excluded image was silently replaced, no uncertain box was guessed and retained image/label bytes were copied unchanged.

| Final split | Positive images | Bird-negative images | Small boxes, area <1% |
|---|---:|---:|---:|
| Train | 816 | 288 | 353 |
| Validation | 130 | 70 | 8 |
| Test | 154 | 73 | 22 |

The approved v2 manifest fingerprint is f96de62aad8b506a726a08853b98595b0fa44069c3f626df34bd4b48bb582af5. Version fingerprints and the selected checkpoint hashes are retained in the [sanitized metric summary](metrics/recorded_metrics.json); raw manifests containing image paths/annotations remain in the local archive.

## Training and checkpoint selection

| Setting | Recorded value |
|---|---|
| Initial weights | Original pretrained YOLO11s drone checkpoint; 499/499 items transferred |
| Dataset | quality_review_v2, runtime copy for caches |
| Epochs completed | 10/10 |
| Image size / batch | 416 / 2 |
| Device / CPU threads / workers | CPU, Intel Core i7-6500U / 2 / 0 |
| Seed / patience | 42 / 10 |
| Recorded software | Python 3.12.14, PyTorch 2.15.0+cpu, Ultralytics 8.4.216 |
| Optimizer | Ultralytics auto-selected AdamW, initial lr 0.002 |
| AMP / cache | Disabled / disabled |
| Checkpoints / plots | Saved every epoch / enabled |
| Training-call wall time | 7,948.04 seconds: 2 h 12 m 28 s |
| Whole worker duration | 8,282.92 seconds: 2 h 18 m 3 s |
| Selected epoch | **8**, using validation fitness/mAP50–95 only |

The enclosing training-call timer includes library final-validation work; the narrower CSV timer ends at 7,898.34 seconds. Validation mAP50–95 peaked at 0.47155 in epoch 8, compared with 0.43838 in epoch 10. Reevaluation of the selected saved checkpoint recorded 0.471236; this reevaluation value is used below. Selection was locked before the curated test comparison; test results did not initiate further training/tuning.

The run completed and exported its selected checkpoint successfully. The original checkpoint was not replaced. The persistent worker's error logs were empty; this does not establish that every possible library notice was absent.

![Existing ten-epoch training and validation plots, without embedded image data](media/training-results.png)

The plot is the existing recorded results image, with nonessential metadata removed and identical pixels. Its precision/recall curves are Ultralytics operating-point metrics. The [original numeric epoch history](metrics/training_history.csv) is included without machine paths. The late decline in validation AP despite improving training loss is compatible with overfitting or validation instability; it does not establish a cause.

## Validation and curated-test comparison

Both models used the same recorded dataset, CPU evaluator and 416-pixel input. **Fixed-threshold precision/recall** below use confidence **0.35** and IoU matching **0.5**. AP comes from Ultralytics validation with confidence floor **0.001**. These are distinct protocols.

| Split/model | P at .35 | R at .35 | mAP50 | mAP50–95 | Bird FP boxes / negative images affected |
|---|---:|---:|---:|---:|---:|
| Validation original | 0.7353 | 0.9124 | 0.8925 | 0.5153 | 38 / 37 of 70 |
| Validation fine-tuned | 0.9107 | 0.7445 | 0.8719 | 0.4712 | 0 / 0 of 70 |
| Test original | 0.8851 | 0.9686 | 0.9493 | 0.4613 | 17 / 17 of 73 |
| Test fine-tuned | 0.9274 | 0.7233 | 0.8965 | 0.4990 | 0 / 0 of 73 |

The separately recorded **Ultralytics operating-point** precision/recall values are:

| Split | Original P / R | Fine-tuned P / R |
|---|---|---|
| Validation | 0.8388 / 0.8467 | 0.8288 / 0.8394 |
| Test | 0.8697 / 0.9434 | 0.8042 / 0.8785 |

At fixed confidence .35, missed drone boxes increased from **12 to 35 out of 137** validation boxes and **5 to 44 out of 159** test boxes. Fine-tuning increased fixed-threshold precision and removed observed bird-negative false positives in these samples, while substantially reducing recall. Test mAP50–95 increased by 0.0377, but test mAP50 and both validation AP measures declined. **The model was not globally superior.** The original-model default was retained in the local implementation; no operational implementation is published here.

## Small-object limits and recorded speed

Small-object recall at .35 was 3/8 → 0/8 on validation and **19/22 → 5/22** on test. The sample is small; custom small-object AP in the metric JSON is approximate and is not COCO area-range AP. The curated holdout is not a fully independent real-world benchmark.

| Recorded warmed CPU predict wall time | Original | Fine-tuned |
|---|---:|---:|
| Validation | 139.29 ms / 7.18 FPS | 134.96 ms / 7.41 FPS |
| Test | 135.95 ms / 7.36 FPS | 131.20 ms / 7.62 FPS |

This batch-one timing includes preprocessing, inference and postprocessing, excludes file reads, uses confidence floor .001 and follows three warmups. It is neither model-forward-only latency nor webcam/display/video playback FPS. A single sequential run does not establish a significant speed improvement.

The useful finding is the precision/recall trade-off and its limits, not a claim of successful deployment. No additional experiments are required to present that result honestly.
