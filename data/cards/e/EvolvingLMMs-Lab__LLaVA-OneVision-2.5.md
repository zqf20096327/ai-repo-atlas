# EvolvingLMMs-Lab/LLaVA-OneVision-2.5

⭐ 1,279 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/EvolvingLMMs-Lab/LLaVA-OneVision-2.5) · 组织维护 · 中文 README

**全开源多模态模型系列：图像/视频/流式视频理解**

LLaVA-OneVision 系列的最新版本，提供 4B/9B 指令模型与配套数据集、训练代码，权重、编码器、配置与日志端到端开源。核心机制包括基于编解码码流的 Adaptive Peak-Canvas 视觉 token 化（离线自适应分配、在线每秒因果运行至 30fps）、fork-and-commit 双工流式推理（父进程持续感知、fork 子进程生成回答后提交为记忆），以及离线/在线样本统一打包的联合训练。模型支持单图、多图、视频输入与文档 OCR、空间推理。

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

- 4B/9B 模型统一支持单图、多图与视频输入，无任务专属适配器
- 同一权重与聊天模板同时服务离线与流式视频模式（至 30fps）
- 发布 5 个配套数据集及编码器权重、训练代码与配置
- 提供 Blackwell/Hopper GPU 训练加速预设（2.2–3.0×）

## 适用场景

- 部署支持长视频与流式视频理解的多模态模型
- 复现从数据到权重的完整多模态训练流程
- 在实时视频流上做按需应答的流式问答
- 文档 OCR 与 3D 感知空间推理任务

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L23: **LLaVA-OneVision-2.5** is the latest release of the family. LLaVA-OneVision-2.5-4B-Instruct and LLaVA-OneVision-2.
> L49: And unlike most "open" releases, *everything* ships alongside them: encoder weights, training code, configs, and da

## 星数曲线

```mermaid
xychart-beta
    title "EvolvingLMMs-Lab/LLaVA-OneVision-2.5 星数(近 17 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 1243 --> 1282
    line [1246, 1248, 1253, 1255, 1256, 1258, 1259, 1260, 1261, 1262, 1263, 1266, 1270, 1274, 1277, 1278, 1279]
```

2026-11-23 1,246 → 2026-12-22 1,279（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `f7c1785e6992` · [字段定义](../../DATASET.md)*
