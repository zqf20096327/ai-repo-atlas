# Aero-by-AI/live-weights

⭐ 323 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Aero-by-AI/live-weights) · [官网](https://aero-by-ai.github.io/live-weights/demo/) · 个人维护 · 中文 README

**运行中本地 LLM 的实时权重编辑与调试工具**

面向已加载运行的本地 GGUF 模型：无需重载或训练，直接在内存中修改张量权重并立即提问对比效果。提供 46 个工具面板，覆盖激活追踪、MoE 专家扫描、权重编辑、修复答案、验证与导出到 GGUF；含类似 gdb 的断点调试器（可逐层停止、修改状态、单步继续）和自动定位最小修复编辑的 Pulse 流程。以 root 运行，写入其他进程内存，实验性质，当前主要在 Linux + AMD 上对 Qwen4-35B-A3B 验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 模型保持加载状态下编辑权重，改后立即提问、可撤销恢复
- 断点式调试器：逐层停止、修改状态、单步继续、与不停机结果对比
- Pulse 流程自动搜索最小修复编辑并经随机对照验证
- 可导出编辑张量到 GGUF 副本，无转换与重量化

## 适用场景

- 本地调试 LLM 给出的错误答案并定位相关层
- 做机制可解释性研究时追踪词元经过各层的过程
- 实验激活转向、专家剪枝等权重干预后导出保留

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L13: **live-weights** lets you change the weights of a local LLM while it is running. Ask a question, change a number, a
> L55: Breakpoints for a language model. The Debugger attaches from outside to an engine that is already running, like gdb

## 星数曲线

```mermaid
xychart-beta
    title "Aero-by-AI/live-weights 星数(近 8 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 354
    line [6, 9, 12, 120, 163, 266, 299, 323]
```

2026-12-24 6 → 2027-01-01 323（+317）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e7ebfddf342a` · [字段定义](../../DATASET.md)*
