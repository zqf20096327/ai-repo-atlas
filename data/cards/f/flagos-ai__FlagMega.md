# flagos-ai/FlagMega

⭐ 7 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/flagos-ai/FlagMega) · [官网](https://flagos-ai.github.io/FlagMega/) · 组织维护 · 中文 README

**面向 FlagTree 的分段式模型编译器，可停靠编辑续跑**

FlagMega 是面向 FlagTree 的分段模型编译器与运行时：将 safetensors/GGUF 检查点导入类型化 Python IR，经图重写、目标适配、TIR 降级、运行时缓冲规划，产出可执行 artifact（生成的 Triton 内核、manifest、只读权重包）。每个编译阶段以检查点结尾，支持读取、diff、编辑与续跑（CLI/stage/resume/replay/diff/select）。命令输出统一 JSON envelope 与类型化退出码，附 AGENTS.md、llms.txt 与 flagmega-developer skill，可由编码 agent 驱动。支持 Llama 3.x、Qwen3 系列、GLM5 MoE 等模型族与 NVIDIA/AMD/沐曦等目标。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个编译阶段以可读、可 diff、可编辑、可续跑的检查点为边界
- 同一 IR 与 buffer plan 输出 Triton Python（默认）或 C++（FTT）两种后端
- agent-ready 设计：稳定 JSON envelope、AGENTS.md、llms.txt 与 flagmega-developer skill
- 示例附实测数字与匹配基线，平局如实标注

## 适用场景

- 将 Llama/Qwen/GLM 等检查点编译为指定硬件上的可执行推理 artifact
- 在 CI 或编码 agent 中分阶段编辑与验证编译决策后继续编译
- 在 NVIDIA/AMD 等目标上做解码基准对比（如 MTP 投机采样）

## 场景标签

 · 领域:AI 编译器/推理基础设施

## 证据(README 行号)

> L12:  A staged model compiler and runtime for FlagTree — with an IR you can stop, edit, and resume.
> L37: |**Agent-ready by construction**|Every command has a stable JSON envelope (`flagmega.cli/v1`) and typed exit codes.
> L90: FlagMega is designed to be driven by a coding agent without a bespoke API: the CLI is the

## 星数曲线

```mermaid
xychart-beta
    title "flagos-ai/FlagMega 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-14", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 8
    line [3, 4, 5, 6, 7, 7]
```

2026-12-04 3 → 2026-12-31 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `c463c64c620d` · [字段定义](../../DATASET.md)*
