# LatentPort/latentport

⭐ 61 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/LatentPort/latentport) · [官网](https://latentport.com) · 个人维护

**面向 LLM 推理的状态快照库：捕获/迁移/压缩模型内部状态**

以 Python 包形式提供，将 LLM 的内部状态（working memory）变为可编程对象：capture 把上下文读成可复用快照，bridge 可将快照迁移给兼容的目标模型而无需重放原文，compact 用学习到的选择器减少注意力 KV 存储，另有 combine/append/fork/save-load 等状态操作。LPTune 子功能在编码 agent 场景中于首 token 后对循环记忆做一次学习到的调整，声明不改权重与提示。依赖 NVIDIA GPU 与 CUDA 构建的 PyTorch，支持 llama.cpp、vLLM 等运行时与 BF16/NF4/GGUF 权重格式，Apache-2.0 许可。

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

- 状态操作集：capture/transfer/compact/combine/append/fork/save-load
- 快照跨模型迁移（LPBridge 定向桥接表）
- LPCompact 学习式 KV 压缩，保留原始 token 位置
- LPTune 输出 token 节省模式，兼容 OpenAI 客户端端点

## 适用场景

- 编码 agent 中减少输出 token 与等待时间
- 长上下文会话的 KV 内存压缩
- 把一个模型的上下文状态迁移给另一模型
- 分支、保存与恢复推理状态以复用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: **LatentPort makes LLM internal states programmable.**
> L135: ## State operations
> L183: ### Serve LPCompact with vLLM

## 星数曲线

```mermaid
xychart-beta
    title "LatentPort/latentport 星数(近 21 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 65
    line [14, 15, 16, 23, 28, 30, 32, 34, 35, 36, 38, 40, 41, 43, 45, 47, 48, 56, 58, 61, 61]
```

2026-12-04 14 → 2027-01-02 61（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `aca3e6407d82` · [字段定义](../../DATASET.md)*
