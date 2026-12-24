# MemTensor/MemT-1.0

⭐ 678 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/MemTensor/MemT-1.0) · 组织维护 · 中文 README

**面向长对话与 Agent 场景的记忆原生基础模型系列**

MemT-1.0 是一系列以持久、动态演化的记忆为内在计算组成部分的基础模型，包含 Nano/Flash/Pro 三个型号，分别基于 Qwen、DeepSeek、NVIDIA Nemotron 骨干。其 Native Memory Block 由动态本地记忆与可训练超记忆组成，推理时无需访问原始上下文即可利用历史信息，持久状态大小恒定，在 128K 历史长度下存储约为全上下文 KV cache 的 1/66。通过 SGLang 部署与 Python 客户端对话，支持记忆读写、会话保存与恢复。仓库软件采用 PolyForm 非商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地记忆 + 可训练超记忆的 Native Memory Block 架构，Mixture-of-Storage 扩展记忆容量
- 恒定大小持久记忆状态，128K 历史下存储约减少 66 倍
- 会话记忆快照保存与恢复（save_state/restore）
- 经验引导的 agentic coding 框架，经验存于原生记忆中复用

## 适用场景

- 长期对话中保留历史记忆而不保留全部明文上下文
- 长时程编程任务中复用过程性经验
- 部署记忆增强模型做推理服务与研究评估

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L15: **MemT-1.0 is a new generation of memory foundation models that makes persistent, dynamically evolving memory an in
> L61: The examples below serve MemT-1.0-Nano with SGLang and use the `memt_sglang` Python client for conversations with n

## 星数曲线

```mermaid
xychart-beta
    title "MemTensor/MemT-1.0 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 560 --> 688
    line [570, 606, 609, 612, 626, 637, 647, 651, 653, 654, 655, 656, 664, 668, 669, 671, 672, 675, 676, 677, 676, 677, 676, 678]
```

2026-11-25 570 → 2026-12-24 678（+108）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `1adadc67966b` · [字段定义](../../DATASET.md)*
