# EvolvingLMMs-Lab/LLaVA-OneVision-2.5

⭐ 1,294 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/EvolvingLMMs-Lab/LLaVA-OneVision-2.5) · 组织维护 · 中文 README

**面向研究者的全开源多模态模型训练框架与模型/数据发布**

LLaVA-OneVision 系列的官方训练仓库：发布 4B/9B 等多模态模型权重、5 个配套数据集、视觉编码器与完整训练代码，支持单图、多图、视频输入及最高 30 fps 的流式视频理解（fork-and-commit 双工推理、APC 编码流 token 化）。训练侧提供 Megatron-Core 单节点/多节点启动脚本、HF↔Megatron 权重转换和可选训练加速 preset，通过 Docker 容器运行。适合需要复现或继续训练多模态模型的团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 发布 4B/9B 等模型权重、5 个训练数据集与完整训练代码
- 支持单图、多图、视频与全帧率流式视频理解（同权重同模板）
- 提供 Megatron-Core 单节点 demo 训练脚本与 HF 权重互转脚本
- 提供可选的训练加速 preset（Blackwell/Hopper 架构）

## 适用场景

- 复现或微调 LLaVA-OneVision 系列多模态模型
- 使用 released 数据集做视频/图像理解相关的训练研究
- 基于流式视频能力构建实时视频问答实验

## 场景标签

`多模态` `模型训练` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L3: **A Unified Vision Multimodal Model — Fully Open: Data, Code, and Weights**
> L23: **LLaVA-OneVision-2.5** is the latest release of the family. LLaVA-OneVision-2.5-4B-Instruct and LLaVA-OneVision-2.
> L104: All training launch scripts in this repository are **single-node demo scripts** (multi-node training is supported 

## 星数曲线

```mermaid
xychart-beta
    title "EvolvingLMMs-Lab/LLaVA-OneVision-2.5 星数(近 18 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1244 --> 1298
    line [1248, 1253, 1255, 1256, 1258, 1259, 1260, 1261, 1262, 1263, 1266, 1270, 1274, 1277, 1278, 1279, 1281, 1294]
```

2026-11-25 1,248 → 2026-12-24 1,294（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `5b54cb3380cd` · [字段定义](../../DATASET.md)*
