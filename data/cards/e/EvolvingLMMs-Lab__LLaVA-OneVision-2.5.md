# EvolvingLMMs-Lab/LLaVA-OneVision-2.5

⭐ 1,278 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/EvolvingLMMs-Lab/LLaVA-OneVision-2.5) · 组织维护 · 中文 README

**全开源的多模态模型家族：数据、代码与权重齐发布**

LLaVA-OneVision 系列的最新版本，发布 4B/9B 视觉-语言模型及配套训练代码，覆盖单图、多图与视频输入，支持最高 30 fps 的全帧率流式视频（同一权重与对话模板兼容离线/流式两种模式）。机制上采用基于编解码码流的 Adaptive Peak-Canvas 视觉 token 化与 fork-and-commit 双工推理。附五个开源数据集、训练快速启动脚本与按 GPU 架构选择的加速预设，MIT 许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4B/9B 模型统一支持图像、长视频、文档 OCR 与 3D 空间推理
- 同一权重与模板同时服务离线与流式视频（fork-and-commit 双工推理）
- 五个数据集随编码器权重、训练代码、配置一并开源
- 训练提供 Blackwell/Hopper GPU 预设，4B SFT 提速 2.2–3.0×

## 适用场景

- 训练或微调自己的多模态视觉-语言模型
- 对流式视频做实时问答与语音式响应判断
- 获取密集视频描述与 3D 空间推理的公开训练数据

## 场景标签

`多模态` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L3: **A Unified Vision Multimodal Model — Fully Open: Data, Code, and Weights**
> L23: **LLaVA-OneVision-2.5** is the latest release of the family. LLaVA-OneVision-2.5-4B-Instruct and LLaVA-OneVision-2.
> L41: Five datasets ship with the LLaVA-OneVision family — one new for 2.5, two new for 2, and two carried forward from 1

## 星数曲线

```mermaid
xychart-beta
    title "EvolvingLMMs-Lab/LLaVA-OneVision-2.5 星数(近 18 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 1242 --> 1281
    line [1245, 1246, 1248, 1253, 1255, 1256, 1258, 1259, 1260, 1261, 1262, 1263, 1266, 1270, 1274, 1277, 1278, 1278]
```

2026-11-22 1,245 → 2026-12-21 1,278（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8300c2a7ca85` · [字段定义](../../DATASET.md)*
