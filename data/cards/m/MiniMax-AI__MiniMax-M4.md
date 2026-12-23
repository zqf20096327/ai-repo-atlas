# MiniMax-AI/MiniMax-M4

⭐ 1,357 · 推送 2026-12-04 · [GitHub](https://github.com/MiniMax-AI/MiniMax-M4) · 组织维护 · 中文 README

**MiniMax 开放权重多模态 MoE 大模型（权重即将发布）**

MiniMax-M4 是一款开放权重的原生多模态 MoE 模型，总参数 2.74T、每 token 激活 66B、上下文窗口 1M token。官方介绍其通过模型-系统协同设计提升算力效率，采用 MSA2 稀疏注意力与 MFlashKV 将 KV 缓存卸载到 SSD，并以多集群 RL 与多教师 on-policy 蒸馏（MOPD）训练统一模型，声称在长程编码与 agentic 任务上具有竞争力。README 声明权重即将发布，目前提供技术报告 PDF、API 入口与社区渠道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 开放权重 MoE 模型：总参数 2.74T，激活 66B，上下文 1M token
- MSA2 稀疏注意力与 MFlashKV 支持运行时 KV 缓存卸载至 SSD
- 提供技术报告 PDF 与 agentic 基准、解码吞吐数据页

## 适用场景

- 等待权重发布后本地或云端部署推理
- 关注长上下文与 agent 任务的开源模型选型
- 阅读技术报告了解模型-系统协同设计方法

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L20: We present MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts (MoE) model with
> L14: We will release the weights soon.

## 星数曲线

```mermaid
xychart-beta
    title "MiniMax-AI/MiniMax-M4 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 23 --> 1478
    line [144, 876, 1016, 1102, 1196, 1262, 1289, 1299, 1305, 1314, 1326, 1331, 1340, 1345, 1348, 1351, 1353, 1357]
```

2026-12-04 144 → 2026-12-23 1,357（+1,213）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `6ed0d8acaa8d` · [字段定义](../../DATASET.md)*
