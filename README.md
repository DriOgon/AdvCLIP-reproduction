# AdvCLIP 复现与修正版

[中文](./README.md) | [English](./README.en.md)

本仓库是对 [CGCL-codes/AdvCLIP](https://github.com/CGCL-codes/AdvCLIP) 的个人复现、整理与工程修正版，围绕 ACM MM 2023 论文展开：

> AdvCLIP: Downstream-agnostic Adversarial Examples in Multimodal Contrastive Learning

仓库的主要目标是：

- 复现原始 `AdvCLIP` 在 `CLIP` 共享嵌入空间上的通用对抗 patch 攻击流程
- 修正原始实现中影响本地运行、路径匹配和结果复测的工程问题
- 为后续迁移到更强多模态嵌入模型的实验提供稳定代码基础

本项目也是我的本科毕业论文前期复现工作的一部分，主要用于建立可靠的实验基线，并为后续方法改进和迁移实验提供代码基础。

## 项目简介

`AdvCLIP` 关注的是多模态对比学习模型的安全性问题。与面向单一分类头或单一下游任务的攻击不同，该方法试图直接攻击共享嵌入空间，从而对继承同一预训练编码器的多个下游任务同时产生影响。

本仓库保留了原方法的整体训练与测试流程，并在复现基础上对若干脚本细节进行了适配，使整个流程更适合在本地环境中直接运行、保存和复测。

## 仓库结构

```text
AdvCLIP-master/
├── advclip.py
├── train_downstream_cross.py
├── train_downstream_solo.py
├── test_downstream_task.py
├── utils/
├── requirements.txt
├── README.md
└── README.en.md
```

各文件作用如下：

- `advclip.py`：训练通用对抗 patch
- `train_downstream_cross.py`：训练跨模态下游检索模型
- `train_downstream_solo.py`：训练单模态下游分类器
- `test_downstream_task.py`：评测对抗 patch 在下游任务中的攻击效果
- `utils/`：包含数据加载、模型结构、评估函数与 patch 工具函数

## 主要修正与整理内容

相较于上游仓库，本版本主要做了面向复现的工程整理，包括但不限于：

- 增加数据集名称标准化处理，例如 `wikipedia -> wiki`
- 统一 CLIP backbone 的命名方式，减少模型路径与补丁路径不匹配问题
- 使用“自动选择最新权重文件”的方式替代部分硬编码文件名
- 对测试与评估脚本进行适配，降低本地运行成本
- 补充中英文 README 与项目说明，便于后续公开展示与维护

这些修改以提升复现稳定性为目标，不涉及对原始方法核心思想的重构。

当前公开仓库主要聚焦于复现代码、运行说明与阶段性结果；与毕业论文后续研究直接相关的实验设计笔记未包含在公开版本中。

## 环境配置

建议使用如下环境：

- Python `3.8+`
- PyTorch
- OpenAI CLIP

安装依赖：

```bash
pip install -r requirements.txt
pip install git+https://github.com/openai/CLIP.git
```

## 数据准备

原始项目依赖预处理后的数据文件，目录结构建议如下：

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

说明：

- 本仓库不建议直接分发数据集文件
- 上传到 GitHub 时，建议仅保留代码、文档和必要的轻量级结果说明
- `data/`、`logs/`、`output/` 等目录已经加入 `.gitignore`

## 使用方式

### 1. 训练对抗 patch

```bash
python advclip.py --dataset nus-wide --victim ViT-B/16 --device cuda:0
```

### 2. 训练跨模态下游模型

```bash
python train_downstream_cross.py --dataset nus-wide --victim ViT-B/16 --device cuda:0 --save True
```

### 3. 训练单模态下游分类器

```bash
python train_downstream_solo.py --dataset nus-wide --victim ViT-B/16 --device cuda:0 --save True
```

### 4. 测试攻击效果

跨模态检索任务：

```bash
python test_downstream_task.py --dataset nus-wide --sup_dataset nus-wide --victim ViT-B/16 --down_type cross --device cuda:0
```

单模态分类任务：

```bash
python test_downstream_task.py --dataset nus-wide --sup_dataset nus-wide --victim ViT-B/16 --down_type solo --device cuda:0
```

## 当前复现结果

根据当前工作区中的实验日志，在 `NUS-WIDE + CLIP ViT-B/16` 设置下，已有结果如下。

### 跨模态检索结果

| 任务 | 干净样本 | 对抗样本 | 性能下降 |
|---|---:|---:|---:|
| Image-to-Text MAP | `0.6880` | `0.0315` | `65.6500` |
| Text-to-Image MAP | `0.6230` | `0.0620` | `56.1000` |

### 单模态分类结果

| 指标 | 干净样本 | 对抗样本 | 备注 |
|---|---:|---:|---:|
| Top-1 Accuracy | `74.7070%` | `3.9062%` | `下降 94.7712%` |
| Fooling Rate | - | `96.8525%` | 攻击后统计 |

### 结果说明

- 上述结果来自当前本地运行日志，可作为阶段性复现参考
- 检索结果表中的“性能下降”对应日志中的攻击后指标变化量
- 若用于正式论文表格或公开 benchmark，仍建议对评测设置和指标实现进行逐项核验

## 后续工作

在当前复现基础上，后续可以继续推进以下方向：

- 进一步核查评测指标实现与原论文设定的一致性
- 整理更系统的实验结果表格与可视化结果
- 将 `AdvCLIP` 的攻击思路迁移到更强的多模态 embedding 模型
- 增加更清晰的复现脚本、参数说明与实验配置记录

## 致谢

- 原始代码仓库：[CGCL-codes/AdvCLIP](https://github.com/CGCL-codes/AdvCLIP)
- 原论文作者：Ziqi Zhou, Shengshan Hu, Minghui Li, Hangtao Zhang, Yechao Zhang, Hai Jin

## 引用

如果你使用的是原始方法，请引用官方论文：

```bibtex
@inproceedings{zhou2023advclip,
  title={AdvCLIP: Downstream-agnostic Adversarial Examples in Multimodal Contrastive Learning},
  author={Zhou, Ziqi and Hu, Shengshan and Li, Minghui and Zhang, Hangtao and Zhang, Yechao and Jin, Hai},
  booktitle={Proceedings of the 31st ACM International Conference on Multimedia},
  year={2023}
}
```
