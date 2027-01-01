# LatentPort/latentport

⭐ 61 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/LatentPort/latentport) · [官网](https://latentport.com) · 个人维护

**给开发者的 LLM 内部状态快照库：捕获/迁移/压缩推理记忆**

LatentPort 提供 Python 运行时，把模型内部状态做成可复用快照：capture 读取上下文、translate 在兼容模型间迁移记忆、compact 压缩 KV 存储、combine/fork/append/save 支持状态组合、分支与持久化，模型权重与提示不变。LPTune 组件在生成中做一次学习调整以减少输出 token。需 Python 3.11+、NVIDIA GPU、CUDA 环境的 PyTorch，支持 llama.cpp/vLLM/Basalt 后端，Apache-2.0 许可。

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

- 捕获模型工作记忆为可复用快照，支持迁移、压缩、组合、分支与持久化
- LPCompact 用学习选择器压缩注意力 KV，保留原始 token 位置
- LPTune 在不改权重和提示的情况下减少输出 token
- 兼容 llama.cpp、vLLM 与 Basalt，BF16/NF4/GGUF 权重格式

## 适用场景

- 编码 agent 用更少输出 token 完成修复任务
- 长上下文下压缩 KV 缓存以降低显存占用
- 把一个模型的对话记忆迁移到另一个兼容模型继续推理

## 场景标签

`推理引擎` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: **LatentPort makes LLM internal states programmable.**
> L121: |Capture|`model.capture(context)`|Read context into a reusable inference snapshot.|
> L123: |Compact|`state.compact()`|Reduce the attention key/value (KV) storage used by a snapshot.|

## 星数曲线

```mermaid
xychart-beta
    title "LatentPort/latentport 星数(近 20 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 10 --> 65
    line [14, 15, 16, 23, 28, 30, 32, 34, 35, 36, 38, 40, 41, 43, 45, 47, 48, 56, 58, 61]
```

2026-12-03 14 → 2027-01-01 61（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `284d2f4c1570` · [字段定义](../../DATASET.md)*
