# Trustworthy-and-Responsible-AI-Lab/Qu-ANTI-zation

⭐ 18 · Python · AGPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/Trustworthy-and-Responsible-AI-Lab/Qu-ANTI-zation) · 组织维护

**为研究者复现量化对抗攻击论文实验的源代码**

这是 NeurIPS 2021 论文 Qu-ANTI-zation 的官方代码仓库，用于复现论文结果。论文研究利用神经网络量化前后行为差异引入的安全漏洞，提出基于量化感知训练的攻击框架，实现三类攻击：无差别攻击（精度损失）、定向攻击与后门攻击，并验证单个被攻击模型可对抗多种量化方案，以及联邦学习场景下的后门注入。仓库提供数据集下载脚本、预训练模型下载、攻击注入 shell 脚本、模型属性分析与联邦学习实验脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三类攻击实现：无差别攻击、定向攻击与量化激活的后门攻击
- 提供 attack_fedlearn.py 进行联邦学习场景的合谋注入实验
- run_analysis.py 检查恶意模型属性（层激活聚类、损失曲面锐度、噪声韧性）
- run_retrain.py 验证再训练可移除攻击痕迹

## 适用场景

- 复现论文中量化对抗攻击的实验结果
- 研究量化模型部署的安全漏洞与防御对策
- 在联邦学习场景中测试后门注入风险

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: This repository contains the code for reproducing the results of our paper:
> L5: - Qu-ANTI-zation: Exploiting Quantization Artifacts for Achieving Adversarial Outcomes **[NeurIPS 2021]**
> L12: We study the security vulnerability an adversary can cause by exploiting the behavioral disparity that neural netwo

## 星数曲线

```mermaid
xychart-beta
    title "Trustworthy-and-Responsible-AI-Lab/Qu-ANTI-zation 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-20"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-14 18 → 2026-12-20 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `e0c2d6e8143f` · [字段定义](../../DATASET.md)*
