# LatentPort/latentport

⭐ 36 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/LatentPort/latentport) · [官网](https://latentport.com) · 个人维护

**把 LLM 内部状态做成可编程快照的推理状态管理库**

将模型工作记忆捕获为可复用快照（capture），支持快照跨模型迁移（bridge.translate）、压缩注意力 KV 存储（compact，默认保留 1/8）、合并、追加与分支（fork），并可持久化到磁盘后直接恢复会话。迁移是定向的，仅支持 README 列出的模型对（如 Qwen3.5-4B→9B）。提供 BF16/NF4/GGUF 权重后端，可在 vLLM 中部署 LPCompact 基座模型。以 PyPI 包分发，要求 Python 3.11+ 与 CUDA 环境，附浏览器 demo 与 cookbook。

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

- capture/fork/save 的模型状态快照 API，恢复时无需重读原 prompt
- bridge.translate 将快照迁移到兼容目标模型，无需重放源上下文
- LPCompact 学习型选择器压缩注意力 KV，保留原始 token 位置
- 7 个基座模型 profile 支持 BF16/NF4/GGUF 权重在 vLLM 中服务

## 适用场景

- 长对话场景压缩 KV 存储后继续推理
- 把小模型的上下文工作记忆迁移给大模型继续生成
- 对同一快照分支做多路实验或专家分支
- 把快照落盘以便后续恢复会话

## 场景标签

 · 领域:LLM 基础设施/推理优化

## 证据(README 行号)

> L3: **LatentPort makes LLM internal states programmable.**
> L7: Capture a model's working memory as a reusable snapshot. Use it to continue
> L42: with lp.load_model("Qwen/Qwen3.5-4B", backend="bf16") as model:

## 星数曲线

```mermaid
xychart-beta
    title "LatentPort/latentport 星数(近 13 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 10 --> 37
    line [13, 12, 13, 14, 15, 16, 23, 28, 30, 32, 34, 35, 35]
```

2026-11-20 13 → 2026-12-19 35（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `31b7e570e21f` · [字段定义](../../DATASET.md)*
