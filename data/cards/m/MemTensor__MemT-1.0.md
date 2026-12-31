# MemTensor/MemT-1.0

⭐ 686 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/MemTensor/MemT-1.0) · 组织维护 · 中文 README

**持久记忆基础模型系列，让长期记忆成为模型计算的内在部分**

MemT-1.0 是一组记忆基础模型，将动态局部记忆与可训练的超记忆集成到骨干注意力之外，推理时无需访问原始上下文即可保留并利用历史信息；记忆状态大小恒定，在 128K 历史长度下相对全上下文 KV 缓存减少约 66 倍存储。模型家族含 Nano/Flash/Pro 三档，基于 Qwen、DeepSeek、NVIDIA Nemotron 骨干。提供 SGLang 推理服务与 Python 客户端，支持记忆读写、快照保存与恢复会话，并演示经验引导的 agentic coding 应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Native Memory Block 含动态局部记忆与可训练超记忆两部分
- 恒定大小持久记忆状态，128K 历史下存储较全上下文 KV 缓存约省 66 倍
- Mixture-of-Storage (MoS) 提供可扩展记忆容量
- 提供 SGLang 服务端与 memt_sglang Python 客户端，支持会话快照保存与恢复

## 适用场景

- 本地部署带持久记忆的对话服务，跨轮次保留历史信息
- 长历史场景下替代全上下文 KV 缓存以降低存储
- 在长时程编码任务中复用过程经验的 agent 应用

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L17: **MemT-1.0 is a new generation of memory foundation models that makes persistent, dynamically evolving memory an in
> L19: MemT-1.0 integrates dynamic local memory and trainable hyper memory to retain and leverage historical information w
> L63: The examples below serve MemT-1.0-Nano with SGLang and use the `memt_sglang` Python client for conversations with n

## 星数曲线

```mermaid
xychart-beta
    title "MemTensor/MemT-1.0 星数(近 22 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 644 --> 689
    line [647, 651, 653, 654, 655, 656, 664, 668, 669, 671, 672, 675, 676, 677, 676, 677, 676, 678, 680, 682, 686, 686]
```

2026-12-02 647 → 2026-12-31 686（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `88f48c6ebb3d` · [字段定义](../../DATASET.md)*
