# Third-party attribution

This repository publishes research documentation, aggregate measurements and three illustrative images. No operational detection/tracking code, installed dependency, training script, model checkpoint or dataset is distributed. These notices describe sources used historically and rights of the actual included material; they do not relicense the excluded software or artifacts.

## Historical tools

| Tool | Historical role | Official reference |
|---|---|---|
| Python | Local research/runtime | [Python](https://www.python.org/), [license](https://docs.python.org/3/license.html) |
| OpenCV / NumPy | Image processing and numerical operations | [OpenCV](https://opencv.org/), [NumPy](https://numpy.org/) |
| PyTorch / torchvision | Model execution and transfer learning | [PyTorch](https://pytorch.org/), [torchvision](https://github.com/pytorch/vision) |
| Ultralytics | Original model interface and recorded training/evaluation | [Ultralytics](https://github.com/ultralytics/ultralytics), [AGPL-3.0 terms](https://github.com/ultralytics/ultralytics/blob/main/LICENSE), [vendor options](https://www.ultralytics.com/license) |
| Pillow, pandas, matplotlib, Jupyter | Research preparation, analysis and reporting | [Pillow](https://python-pillow.org/), [pandas](https://pandas.pydata.org/), [matplotlib](https://matplotlib.org/), [Jupyter](https://jupyter.org/) |

These tools and their implementations are upstream work, not software invented by the portfolio author. No package source or binary is bundled. The publication does not assign a new license to them.

## Pretrained model provenance

The local experiment started from [sapoepsilon/yolov11s-drone-detector](https://huggingface.co/sapoepsilon/yolov11s-drone-detector), a publisher-described drone-specific Ultralytics YOLO11s model. The model card declares Apache 2.0 and identifies an Ultralytics base; that declaration alone is not treated as complete resolution of upstream/model-image rights.

Both original and experimental checkpoint binaries are excluded. Hashes in the numerical summary identify the historical artifacts without distributing them. Publisher benchmark claims are not SYN's results.

## External data provenance

| Collection | Source and limitation | What is published |
|---|---|---|
| Bird vs Drone merged collection | Bundled [Roboflow Drone](https://universe.roboflow.com/drone-3doih/drone-76w4q) metadata states CC BY 4.0; another bundled description names Pexels imagery and conflicting counts. Complete merged-image provenance is unresolved. | Aggregate counts and research methodology only; no images, contact sheets, labels or raw manifests |
| Drone Dataset (UAV), Mehdi Özel | [Kaggle source](https://www.kaggle.com/datasets/dasmehdixtr/drone-dataset-uav), [author repository](https://github.com/dasmehdix/drone-dataset). The repository displays MIT and describes web-scraped images/YouTube frames; that does not independently establish each source image's rights. | Aggregate counts and recorded findings only; no source imagery or annotations |

The numerical record is not a dataset release. The data's uncertain source-session relationships remain an evaluation limitation.

## Actual included media

| File | Origin / attribution | Modification |
|---|---|---|
| docs/media/simulation-dashboard.jpg | Archived synthetic scene/interface from Anisa Morina's AI-assisted software implementation | Existing still selected unchanged; its target/radar information is simulated |
| docs/media/ai-dashboard.jpg | Underlying footage **Foto: Jonn Leffmann / Wikipedia**, [Hovering drone in slow motion - Ystad 2026](https://commons.wikimedia.org/wiki/File:Hovering_drone_in_slow_motion_-_Ystad_2026.webm), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | Resized footage, re-encoded without audio, annotated by SYN; still extracted from archived demonstration |
| docs/media/training-results.png | Existing plot of the local experiment's recorded numerical results, generated using Ultralytics | Nonessential metadata removed; pixels preserved; no dataset imagery |

The CC BY material retains its license; preserve its credit, source/license links and modification notice. No creator endorsement is implied. Original interface elements do not establish ownership of the underlying footage. No dataset contact sheets, original downloaded videos or demonstration videos are included.

See [rights and scope](RIGHTS_AND_LICENSING.md) and [media provenance](docs/media/README.md). A public documentation portfolio is being released without assigning an incompatible blanket software license or claiming clearance for excluded artifacts.
