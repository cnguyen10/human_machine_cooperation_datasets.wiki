The dataset can be downloaded from [here](https://zenodo.org/records/8115942).

## Overview

**MiceBone** is the dataset of 4,736 second-harmonic generation microscopy images obtained from 35 3D-scans of 6 mice where 3 mice had the disease *osteogenesis imperfecta* -- also known as brittle bone disease, while the others do not. The images are pre-processed by using the given segmentation masks to cut the original 2D image slices into many patches, each consisting of one class, resulting in a total of 7,240 2D-images. Each image is then annotated by one to five professional annotators to classify into three classes. Among the 79 annotators, only 8 annotators annotate the whole dataset. There is no ground truth provided.

| Properties | Description |
|---|---:|
| Number of classes | 3 |
| Number of samples | 7,240 |
| Number of annotators | 79 |
| Number of "complete" annotators | 8 |

## Annotator's performance

Below is the list of 8 annotators who annotated the whole MiceBone dataset.

| Annotator codename | Accuracy |
| --- | ---: |
| INVALID47 | 86.22 |
| INVALID290 | 85.70 |
| INVALID533 | 86.01 |
| INVALID534 | 86.13 |
| INVALID580 | 80.40 |
| INVALID581 | 85.51 |
| INVALID966 | 86.75 |
| INVALID745 | 84.88 |

For the full list of annotators, please see below:

<details>
    <summary>List of 79 annotators, their annotations and prediction performance</summary>

| Annotator codename | Number of annotations | Accuracy |
| --- | ---: | ---: |
| INVALID521 | 724 | 83.98 |
| INVALID748 | 724 | 82.04 |
| INVALID134 | 724 | 87.43 |
| INVALID232 | 724 | 86.46 |
| INVALID47 | 7,240 | 86.22 |
| INVALID290 | 7,240 | 85.7 |
| INVALID959 | 724 | 85.5
| INVALID692 | 724 | 90.75
| INVALID989 | 724 | 84.67
| INVALID161 | 724 | 86.19
| INVALID533 | 7,240 | 86.01
| INVALID694 | 724 | 79.42
| INVALID977 | 724 | 85.91
| INVALID534 | 7,240 | 86.13
| INVALID869 | 724 | 86.46
| INVALID823 | 724 | 83.43
| INVALID687 | 724 | 78.73
| INVALID465 | 724 | 88.54
| INVALID905 | 724 | 87.15
| INVALID382 | 724 | 76.66
| INVALID650 | 724 | 83.29
| INVALID943 | 724 | 61.33
| INVALID580 | 7,240 | 80.4
| INVALID97 | 724 | 87.85
| INVALID581 | 7,240 | 85.51
| INVALID836 | 724 | 47.1
| INVALID163 | 724 | 58.01
| INVALID644 | 724 | 85.91
| INVALID181 | 724 | 78.59
| INVALID771 | 724 | 78.73
| INVALID132 | 724 | 76.24
| INVALID860 | 724 | 86.05
| INVALID224 | 724 | 86.74
| INVALID400 | 724 | 80.8
| INVALID96 | 724 | 82.73
| INVALID527 | 724 | 80.25
| INVALID306 | 724 | 82.6
| INVALID793 | 724 | 75
| INVALID710 | 724 | 77.62
| INVALID361 | 724 | 78.73
| INVALID193 | 724 | 80.11
| INVALID501 | 724 | 72.51
| INVALID875 | 724 | 87.43
| INVALID791 | 724 | 73.62
| INVALID616 | 724 | 87.02
| INVALID722 | 724 | 86.33
| INVALID925 | 724 | 87.71
| INVALID697 | 724 | 80.25
| INVALID667 | 724 | 84.67
| INVALID958 | 724 | 85.91
| INVALID766 | 724 | 88.81
| INVALID429 | 724 | 87.71
| INVALID591 | 724 | 82.46
| INVALID751 | 724 | 84.53
| INVALID84 | 724 | 87.85
| INVALID468 | 724 | 81.91
| INVALID966 | 7,240 | 86.75
| INVALID612 | 724 | 84.94
| INVALID243 | 724 | 83.29
| INVALID261 | 724 | 79.7
| INVALID202 | 724 | 85.77
| INVALID794 | 724 | 71.55
| INVALID841 | 724 | 82.87
| INVALID138 | 724 | 81.49
| INVALID556 | 724 | 89.5
| INVALID256 | 724 | 82.18
| INVALID854 | 724 | 88.26
| INVALID827 | 724 | 83.01
| INVALID784 | 724 | 86.6
| INVALID542 | 724 | 77.21
| INVALID371 | 724 | 77.49
| INVALID604 | 724 | 77.35
| INVALID602 | 724 | 84.39
| INVALID154 | 724 | 82.04
| INVALID975 | 724 | 55.11
| INVALID980 | 724 | 78.87
| INVALID868 | 724 | 79.28
| INVALID745 | 7,240 | 84.88
| INVALID705 | 724 | 79.28

</details>