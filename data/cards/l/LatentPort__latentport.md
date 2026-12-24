# LatentPort/latentport

⭐ 41 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/LatentPort/latentport) · [官网](https://latentport.com) · 个人维护

**让 LLM 内部状态可编程：快照、迁移、压缩与分叉**

Python 库与运行时，将模型工作记忆（状态）捕获为可复用快照，支持继续推理、跨模型迁移（LPBridge）、压缩注意力 KV 存储（LPCompact）、上下文合并、分叉与持久化。面向做 LLM 推理与研究的应用场景，需 Python 3.11+ 与 CUDA 环境，快照记录来源模型与运行时。附浏览器 Demo、Cookbook 与 API 文档，vLLM 可服务 LPCompact 压缩后的模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 状态操作 API：capture/transfer/compact/combine/append/fork/save-load
- LPBridge 无需重放源上下文即可将状态迁移到兼容目标模型
- LPCompact 用学习型选择器压缩 KV，128K 上下文下 8 倍压缩
- 七个基础模型档案支持 BF16/NF4/GGUF 权重经 vLLM 服务

## 适用场景

- 长上下文对话中压缩 KV 缓存以降低显存占用
- 将小模型的工作记忆迁移给大模型继续推理
- 对同一状态分叉出多个独立分支做对比实验
- 持久化会话状态供后续恢复使用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **LatentPort makes LLM internal states programmable.**
> L7: Capture a model's working memory as a reusable snapshot. Use it to continue
> L53: |Transfer|`bridge.translate(state)`|Translate a snapshot for a compatible target model without replaying the source

## 星数曲线

```mermaid
xychart-beta
    title "LatentPort/latentport 星数(近 16 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 10 --> 43
    line [12, 13, 14, 15, 16, 23, 28, 30, 32, 34, 35, 36, 38, 40, 41, 41]
```

2026-11-25 12 → 2026-12-24 41（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9e04cec59dc9` · [字段定义](../../DATASET.md)*
