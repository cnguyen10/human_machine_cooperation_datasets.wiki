The dataset can be downloaded from [here](https://zenodo.org/records/8115942).

## Overview

**MiceBone** &#x1F42D; is the dataset of 4,736 second-harmonic generation microscopy images obtained from 35 3D-scans of 6 mice where 3 mice had the disease *osteogenesis imperfecta* -- also known as brittle bone disease, while the others do not. The images are pre-processed by using the given segmentation masks to cut the original 2D image slices into many patches, each consisting of one class, resulting in a total of 7,240 2D-images. Each image is then annotated by one to five professional annotators to classify into three classes. Among the 79 annotators, only 8 annotators annotate the whole dataset. There is no ground truth provided.

| Properties | Description |
|---|---:|
| Number of classes | 3 |
| Number of samples :card_file_box: | 7,240 |
| Number of annotators :technologist: | 79 |
| Number of "complete" annotators :woman_health_worker: | 8 |

> &#x1F4DD; **Duplication**: There are 2 cases of duplicated annotator data (i.e., `748` and `382`). In particular, the image files are the same, but about 50 percent of annotations are different.

> &#x1F4DD; **Annotation**: Given a total of 79 annotators, only 8 annotators label the whole 7,240 images, while the remaining annotators performs labelling on the same set of 724 images.

## Annotator's performance

Since the dataset does not have ground truth associated to each image, the majority vote is used as "concensus" label to measure the performance of each human annotator.

> &#x1F4CC; For annotators `748` and `382`, their corresponding "second" sets (with later `created_at` date) are removed and only the "first" sets are used as their annotations.

### Annotators labelling the whole dataset

Below is the list of 8 annotators who annotated the whole MiceBone dataset and their corresponding prediction accuracy w.r.t. majority vote:

| Annotator codename | Accuracy |
| --- | ---: |
| 47 | 86.22 |
| 290 | 85.70 |
| 533 | 86.01 |
| 534 | 86.13 |
| 580 | 80.40 |
| 581 | 85.51 |
| 966 | 86.75 |
| 745 | 84.88 |

### All annotators
List of 79 annotators, their annotations and prediction performance

| Annotator codename | Number of annotations | Accuracy |
| --- | ---: | ---: |
| 47 | 7,240 | 86.22 |
| 84 | 724 | 87.85 |
| 96 | 724 | 82.73 |
| 97 | 724 | 87.85 |
| 132 | 724 | 76.24 |
| 134 | 724 | 87.43 |
| 138 | 724 | 81.49 |
| 154 | 724 | 82.04 |
| 161 | 724 | 86.19 |
| 163 | 724 | 58.01 |
| 181 | 724 | 78.59 |
| 193 | 724 | 80.11 |
| 202 | 724 | 85.77 |
| 224 | 724 | 86.74 |
| 232 | 724 | 86.46 |
| 243 | 724 | 83.29 |
| 256 | 724 | 82.18 |
| 261 | 724 | 79.70 |
| 290 | 7,240 | 85.70 |
| 306 | 724 | 82.60 |
| 361 | 724 | 78.73 |
| 371 | 724 | 77.49 |
| 382 | 724 | 76.66 |
| 400 | 724 | 80.80 |
| 429 | 724 | 87.71 |
| 465 | 724 | 88.54 |
| 468 | 724 | 81.91 |
| 501 | 724 | 72.51 |
| 521 | 724 | 83.98 |
| 527 | 724 | 80.25 |
| 533 | 7,240 | 86.01 |
| 534 | 7,240 | 86.13 |
| 542 | 724 | 77.21 |
| 556 | 724 | 89.50 |
| 580 | 7,240 | 80.40 |
| 581 | 7,240 | 85.51 |
| 591 | 724 | 82.46 |
| 602 | 724 | 84.39 |
| 604 | 724 | 77.35 |
| 612 | 724 | 84.94 |
| 616 | 724 | 87.02 |
| 644 | 724 | 85.91 |
| 650 | 724 | 83.29 |
| 667 | 724 | 84.67 |
| 687 | 724 | 78.73 |
| 692 | 724 | 90.75 |
| 694 | 724 | 79.42 |
| 697 | 724 | 80.25 |
| 705 | 724 | 79.28 |
| 710 | 724 | 77.62 |
| 722 | 724 | 86.33 |
| 745 | 7,240 | 84.88 |
| 748 | 724 | 82.04 |
| 751 | 724 | 84.53 |
| 766 | 724 | 88.81 |
| 771 | 724 | 78.73 |
| 791 | 724 | 73.62 |
| 784 | 724 | 86.60 |
| 793 | 724 | 75.00 |
| 794 | 724 | 71.55 |
| 823 | 724 | 83.43 |
| 827 | 724 | 83.01 |
| 836 | 724 | 47.10 |
| 841 | 724 | 82.87 |
| 854 | 724 | 88.26 |
| 860 | 724 | 86.05 |
| 869 | 724 | 86.46 |
| 868 | 724 | 79.28 |
| 875 | 724 | 87.43 |
| 905 | 724 | 87.15 |
| 925 | 724 | 87.71 |
| 943 | 724 | 61.33 |
| 958 | 724 | 85.91 |
| 959 | 724 | 85.50 |
| 966 | 7,240 | 86.75 |
| 975 | 724 | 55.11 |
| 977 | 724 | 85.91 |
| 980 | 724 | 78.87 |
| 989 | 724 | 84.67 |