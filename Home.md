# Sense2Data documentation

Start with a single MP4 or a folder of recordings. S2D estimates 133 landmarks per person, transforms them into body-centered coordinates and tracks motion across frames. Explore the resulting DuckDB database in Studio.

![S2D workflow](https://github.com/TabErrans/Sense2Data/raw/main/docs/images/workflow.svg)

[Glossary](https://github.com/TabErrans/Sense2Data/wiki/Glossary) · [Quick start](https://github.com/TabErrans/Sense2Data/blob/main/README.md#quick-start) · [Studio walkthrough](https://github.com/TabErrans/Sense2Data/blob/main/docs/videos/studio-tour.mp4) · [Coordinate guide (PDF)](https://github.com/TabErrans/Sense2Data/blob/main/docs/pdf/S2D-coordinates.pdf)

Run all shell commands from the repository root.

| Task | Guide |
| --- | --- |
| Prepare the CPU environment | [Dependencies and downloads](https://github.com/TabErrans/Sense2Data/wiki/Dependencies) |
| Turn video into a dataset | [Processing](https://github.com/TabErrans/Sense2Data/wiki/Processing) · [Flags and resumption](https://github.com/TabErrans/Sense2Data/wiki/Processing#full-batch-and-resumption) |
| Explore the results | [Studio](https://github.com/TabErrans/Sense2Data/wiki/Studio) · [Encrypted photos](https://github.com/TabErrans/Sense2Data/wiki/Studio#download-encrypted-photos) |
| Inspect one observation | [Frame 214 and data card](https://github.com/TabErrans/Sense2Data/wiki/Studio#reading-studio-with-a-real-recording) · [DuckDB queries](https://github.com/TabErrans/Sense2Data/wiki/Processing#query-the-observations) |
| Understand the mathematics | [Observation matrix and affine transformation](https://github.com/TabErrans/Sense2Data/wiki/Mathematics) · [Changing the basis](https://github.com/TabErrans/Sense2Data/wiki/Mathematics#optional-coordinate-systems) |
| Evaluate identity tracking | [Echo Pattern tracking](https://github.com/TabErrans/Sense2Data/wiki/Tracking) · [Review short tracks](https://github.com/TabErrans/Sense2Data/wiki/Tracking#reviewing-short-tracks) |
| Verify the implementation | [Vision runtime and export tests](https://github.com/TabErrans/Sense2Data/blob/main/pipeline/vision/README.md) |

## Repository layout

- `execution_scripts/` contains the shell commands for building, processing, validating and opening Studio.
- `pipeline/` contains the video inputs in `hopper/` and the implementation in `vision/`, `echo_pattern/` and `transformations/`.
- `output/` includes the reviewed study snapshot alongside ignored local processing results.
- `docs/` contains documentation, figures and the coordinate reference.

## Models and references

- **Pose estimation.** The batch runs RTMPose-X at 384 × 288 with [OpenMMLab MMPose](https://github.com/open-mmlab/mmpose) 1.3.2 and PyTorch. See Jiang et al. (2023), [RTMPose: Real-Time Multi-Person Pose Estimation based on MMPose](https://arxiv.org/abs/2303.07399). The [download inventory](https://github.com/TabErrans/Sense2Data/wiki/Dependencies) links to the exact WholeBody checkpoint. The [installer](https://github.com/TabErrans/Sense2Data/blob/main/execution_scripts/process.sh) verifies its SHA-256 digest.
- **Landmark definitions.** Jin et al. (ECCV 2020), [Whole-Body Human Pose Estimation in the Wild](https://github.com/jin-s13/COCO-WholeBody), describes the COCO-WholeBody convention for body, feet, face and hands.
- **Person detection.** Multi-person mode uses [Torchvision Faster R-CNN MobileNetV3 Large 320 FPN](https://docs.pytorch.org/vision/stable/models/generated/torchvision.models.detection.fasterrcnn_mobilenet_v3_large_320_fpn.html) before estimating each pose. S2D performs temporal association separately.
- **Export check.** [OpenMMLab MMDeploy](https://github.com/open-mmlab/mmdeploy) is used in the separate [ONNX compatibility test](https://github.com/TabErrans/Sense2Data/blob/main/pipeline/vision/README.md#check-the-runtime).
