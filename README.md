# DAVA

**Discrepancy-Aware View Aggregation for Multi-View Online Action Detection**

DAVA detects ongoing actions in synchronized multi-view video streams using only current and past observations. It uses discrepancies between view features to estimate their reliability and adapt how much each camera view contributes to the current prediction.

## Code Release

The code will be released in this repository upon acceptance of the manuscript.

## Architecture

DAVA encodes two synchronized camera views and aggregates their temporal features before action classification. During training, Current Boundary Supervision (CBS) and Future Boundary Trend Prediction (FBTP) provide auxiliary supervision for action boundaries and short-term transitions.

![DAVA architecture showing view encoding, adaptive aggregation, and boundary supervision](assets/dava-architecture.png)

### Discrepancy-Guided Reliability Allocation

The DGRA module compares temporal context across views to estimate channel-wise reliability. It reweights and concatenates the two view representations before action prediction.

![DGRA module showing inter-view comparison and channel-wise reliability weighting](assets/dgra-module.png)

## Datasets

| Dataset | Task and access |
| --- | --- |
| IKEA ASM | Multi-view furniture assembly. The official repository provides download links for the full dataset and a videos-only archive. [Download instructions](https://github.com/IkeaASM/IKEA_ASM_Dataset/blob/master/README.md) |
| DAHLIA | Daily activities recorded from three RGB-D views. Complete and sign the request form, then send it to [dahlia.mobilemii@cea.fr](mailto:dahlia.mobilemii@cea.fr). [CEA dataset overview](https://kalisteo.cea.fr/index.php/activity-recognition/) · [Request form and instructions](https://www-mobilemii.cea.fr/?page_id=20) |
| Breakfast | Cooking activities. The official archive provides annotations and reduced Fisher-vector features. The lab reports that the raw video mirror is incomplete. DAVA was evaluated using previously extracted I3D features from `cam01`, `webcam01`, and `webcam02`. [Serre Lab dataset page](https://serre.lab.brown.edu/breakfast-actions-dataset.html) · [Official archive](https://huggingface.co/datasets/Serrelab/breakfast-actions) |

## Results

Table I of the manuscript reports results for three camera pairs on each dataset. Scores are percentages, and the gain over FCCL, the strongest baseline by mean score, is measured in percentage points (pp). mAP stands for mean average precision, and mcAP stands for mean calibrated average precision.

| Dataset | Metric | DAVA v1 + v2 | DAVA v1 + v3 | DAVA v2 + v3 | DAVA mean | FCCL mean | Gain |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| IKEA ASM | mcAP | 89.02 | 88.87 | 88.20 | **88.70** | 88.12 | +0.58 pp |
| DAHLIA | mAP | 89.99 | 90.06 | 89.35 | **89.80** | 88.50 | +1.30 pp |
| Breakfast | mcAP | 71.59 | 74.63 | 74.52 | **73.58** | 72.76 | +0.82 pp |
