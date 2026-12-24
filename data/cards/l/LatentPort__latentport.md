# LatentPort/latentport

⭐ 41 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/LatentPort/latentport) · [官网](https://latentport.com) · 个人维护

**将 LLM 内部状态快照化的推理状态管理库**

把模型的运行时内部状态（工作记忆）封装为可编程快照：支持捕获上下文生成可复用快照、在不重放源上下文的情况下跨模型转移状态、用学习型选择器压缩注意力 KV 存储、组合与分叉分支、持久化保存/加载。提供 Python 包与 LPCompact/LPBridge 等变换模型，列出已验证的模型配对（Qwen、Gemma 等）及后端格式（BF16/NF4/GGUF）。运行需要 CUDA 环境的 PyTorch，Python 3.11+；vLLM 服务化与部分格式插件标记为实验性。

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

- 提供 capture/transfer/compact/combine/fork/save 七类状态操作 API
- 跨模型状态转移（LPBridge）与 KV 压缩（LPCompact）两条变换路线
- 支持 BF16、NF4、GGUF 三种权重格式，附各格式限制说明
- README 附转移与压缩的具体测量数据（4B→27B 转移、128K 上下文 8x 压缩）

## 适用场景

- 长上下文会话后压缩 KV 显存占用再继续推理
- 让大模型从另一个模型的工作记忆直接续写而不重放源上下文
- 把中间状态保存为文件供后续会话恢复或分叉分支

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **LatentPort makes LLM internal states programmable.**
> L13: Website | Get started | State operations | Supported transformations | vLLM | LPTune | Cookbook | API
> L110: ### Serve LPCompact with vLLM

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `82f4086dbe68` · [字段定义](../../DATASET.md)*
