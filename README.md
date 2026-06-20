# UIDE

Official implementation of **"Not All Uncertainties Are Equal: Uncertainty-Informed Decoupling Enhancement Framework for Semi-Supervised Endoscopic Object Detection"**.

> **Note:** The source code will be made publicly available upon acceptance of the paper.

## Overview

This repository provides the official implementation of **UIDE**, an uncertainty-informed decoupling enhancement framework for semi-supervised endoscopic object detection.

Semi-supervised object detection aims to improve detection performance by leveraging both labeled and unlabeled data. In endoscopic scenarios, uncertainty is particularly important due to challenging visual factors such as blurred boundaries, specular highlights, illumination changes, occlusion, and large appearance variations of lesions. However, different types of uncertainty may have different effects on pseudo-label learning.

To address this issue, we propose **UIDE**, which investigates uncertainty from a decoupled perspective and introduces an uncertainty-informed enhancement strategy for semi-supervised endoscopic object detection.

## News

* **Code release:** Coming soon after paper acceptance.
* **Pretrained models:** Coming soon.
* **Training and evaluation instructions:** Coming soon.

## Method

The proposed framework is designed to improve semi-supervised endoscopic object detection by considering that not all uncertainties contribute equally to model learning. UIDE aims to distinguish different uncertainty patterns and enhance the reliability of pseudo-label based training.

More details will be provided after the paper is accepted.

## Repository Structure

The full repository will be organized as follows:


## Installation

The installation instructions will be released together with the source code.

```bash
conda create -n uide python=3.10 -y
conda activate uide
pip install -r requirements.txt
```

## Dataset Preparation

The dataset preparation instructions will be provided after the paper is accepted.

Due to privacy restrictions, the private clinical endoscopic dataset used in this study cannot be directly released. We will provide detailed data format descriptions and instructions for preparing compatible datasets.

## Training

Training scripts and configuration files will be released after paper acceptance.

```bash
python tools/train.py configs/uide/uide_config.py
```

## Evaluation

Evaluation scripts will be released after paper acceptance.

```bash
python tools/test.py configs/uide/uide_config.py path/to/checkpoint.pth
```

## Results

Quantitative and qualitative results will be updated after the paper is accepted.

## Citation

If you find this work useful, please consider citing our paper:

```bibtex
@article{uide2026,
  title={Not All Uncertainties Are Equal: Uncertainty-Informed Decoupling Enhancement Framework for Semi-Supervised Endoscopic Object Detection},
  author={},
  journal={},
  year={2026}
}
```

The complete citation information will be updated after publication.

## Acknowledgements

We sincerely thank the open-source community for providing valuable detection frameworks and research resources. Detailed acknowledgements will be updated after the source code is released.

## License

The license will be specified when the code is released.

## Contact

For questions about this work, please contact the authors after the paper is accepted.
