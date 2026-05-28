# AdvCLIP Reproduction

[中文](./README.md) | [English](./README.en.md)

This repository is my reproduction and cleanup version of [CGCL-codes/AdvCLIP](https://github.com/CGCL-codes/AdvCLIP), the official implementation of the ACM MM 2023 paper:

> AdvCLIP: Downstream-agnostic Adversarial Examples in Multimodal Contrastive Learning

The main goals of this project are:

- to reproduce the original adversarial patch pipeline of `AdvCLIP` on `CLIP`
- to fix several engineering issues that affect local execution, checkpoint loading, and reproduction stability

This version also serves as a cleaner codebase for my later experiments on stronger multimodal embedding models.

## Repository Contents

- `advclip.py`: train the universal adversarial patch
- `train_downstream_cross.py`: train the cross-modal downstream retrieval model
- `train_downstream_solo.py`: train the single-modal downstream classifier
- `test_downstream_task.py`: evaluate the attack on downstream tasks
- `utils/`: data loading, model definitions, evaluation utilities, and patch helpers
- `EXPERIMENT_DESIGN.md`: my notes for future experimental extensions

## Main Changes Compared with the Upstream Repository

This version keeps the overall structure of the original project while adding several practical fixes for reproduction:

- normalized dataset aliases such as `wikipedia -> wiki`
- unified CLIP backbone naming for checkpoint and patch directory lookup
- automatic selection of the latest saved checkpoints instead of hard-coded epoch file names
- several script and evaluation adjustments for easier local execution

These changes are intended to improve reproduction stability rather than change the original method itself.

## Environment

Recommended environment:

- Python `3.8+`
- PyTorch
- OpenAI CLIP

Install dependencies:

```bash
pip install -r requirements.txt
pip install git+https://github.com/openai/CLIP.git
```

## Dataset Preparation

The processed dataset directories are expected to follow a structure like:

```text
data/
  nus-wide/
    train.pkl
    test.pkl
  pascal/
    train.pkl
    test.pkl
  wiki/
    train.pkl
    test.pkl
  xmedianet/
    train.pkl
    test.pkl
```

It is not recommended to redistribute dataset files in this repository. For GitHub publication, it is better to keep only code and documentation while ignoring local large directories such as `data/`, `logs/`, and `output/`.

## Quick Start

Train the adversarial patch:

```bash
python advclip.py --dataset nus-wide --victim ViT-B/16 --device cuda:0
```

Train the cross-modal downstream model:

```bash
python train_downstream_cross.py --dataset nus-wide --victim ViT-B/16 --device cuda:0 --save True
```

Train the single-modal downstream classifier:

```bash
python train_downstream_solo.py --dataset nus-wide --victim ViT-B/16 --device cuda:0 --save True
```

Evaluate downstream attack performance:

```bash
python test_downstream_task.py --dataset nus-wide --sup_dataset nus-wide --victim ViT-B/16 --down_type cross --device cuda:0
python test_downstream_task.py --dataset nus-wide --sup_dataset nus-wide --victim ViT-B/16 --down_type solo --device cuda:0
```

## Current Reproduction Results

According to the logs currently available in this workspace, under the `NUS-WIDE + CLIP ViT-B/16` setting:

- cross-modal retrieval, clean:
  - Image-to-Text MAP: `0.6880`
  - Text-to-Image MAP: `0.6230`
- cross-modal retrieval, attacked:
  - Image-to-Text MAP: `0.0315`
  - Text-to-Image MAP: `0.0620`
- single-modal classification, clean:
  - Top-1 Accuracy: `74.7070%`
- single-modal classification, attacked:
  - Top-1 Accuracy: `3.9062%`
  - Fooling Rate: `96.8525%`

These numbers are taken from local logs and should be treated as reproduction references rather than final benchmark claims.

## Notes

- This repository focuses on reproduction and engineering cleanup.
- Some file names and structures still follow the original project conventions.
- If this repository is intended for public release, it is worth further polishing the experiment tables, result summaries, and reproduction notes.

## Acknowledgement

- Original repository: [CGCL-codes/AdvCLIP](https://github.com/CGCL-codes/AdvCLIP)
- Original paper authors: Ziqi Zhou, Shengshan Hu, Minghui Li, Hangtao Zhang, Yechao Zhang, Hai Jin

## Citation

If you use the original method, please cite the official paper:

```bibtex
@inproceedings{zhou2023advclip,
  title={AdvCLIP: Downstream-agnostic Adversarial Examples in Multimodal Contrastive Learning},
  author={Zhou, Ziqi and Hu, Shengshan and Li, Minghui and Zhang, Hangtao and Zhang, Yechao and Jin, Hai},
  booktitle={Proceedings of the 31st ACM International Conference on Multimedia},
  year={2023}
}
```
