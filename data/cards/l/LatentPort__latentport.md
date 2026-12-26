# LatentPort/latentport

⭐ 45 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/LatentPort/latentport) · [官网](https://latentport.com) · 个人维护

**让 LLM 内部状态可编程的 Python 运行时与工具包**

LatentPort 提供 Python 库与 lptune/LPBridge/LPCompact 等组件，把模型工作记忆捕获为可复用快照，支持继续推理、跨模型迁移、压缩注意力 KV 存储、合并上下文、分支与持久化。LPTune 通过对运行时循环记忆施加学习到的编辑来减少编码 agent 的输出 token。支持 llama.cpp、vLLM 与 Baself 等后端，经 PyPI 安装，需 CUDA 环境。快照记录来源模型与运行时，包含提示派生张量与对话文本。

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

- 状态操作：capture/transfer/compact/combine/fork/save-load
- LPBridge 将快照迁移到兼容目标模型而无需重放源上下文
- LPCompact 用学习选择器保留原 token 位置的 KV 压缩
- LPTune 兼容 OpenAI 客户端接入的本地推理服务

## 适用场景

- 把长上下文从一个小模型迁移到更大的模型继续推理
- 压缩超长对话的 KV 缓存以降低显存占用
- 为编码 agent 减少推理输出 token 与耗时

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Capture a model's working memory as a reusable snapshot. Use it to continue
> L117: |Capture|`model.capture(context)`|Read context into a reusable inference snapshot.|
> L148: LPCompact uses a learned selector to reduce attention KV storage while preserving

## 星数曲线

```mermaid
xychart-beta
    title "LatentPort/latentport 星数(近 16 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 10 --> 48
    line [13, 14, 15, 16, 23, 28, 30, 32, 34, 35, 36, 38, 40, 41, 43, 45]
```

2026-11-27 13 → 2026-12-26 45（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `6ab3b449d5a1` · [字段定义](../../DATASET.md)*
