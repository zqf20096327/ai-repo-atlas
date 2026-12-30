# Aero-by-AI/live-weights

⭐ 266 · Python · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/Aero-by-AI/live-weights) · [官网](https://aero-by-ai.github.io/live-weights/demo/) · 组织维护 · 中文 README

**运行中本地 LLM 的实时权重编辑面板与自检实验台**

面向本地运行的大模型提供权重级调试与编辑面板：可在模型运行中查看/修改张量数值（乘、加、置零、加噪、撤销），支持层间断点调试、逐层追踪词的激活路径、专家剪枝、方向转向与编辑验证等 16 个标签页功能，并含让模型作为 agent 研究并编辑自身权重的沙盒。不做训练，磁盘文件不被改动，改动可回滚。平台为 Linux，需 root 运行，目前仅在 Qwen4-35B-A3B（Gufo 引擎）上完整验证，多数功能尚未在该模型上实测，且尚无编辑通过封存测试。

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

- 模型运行中直接写入内存编辑权重，无需重载、不改动磁盘文件
- 外部附加式逐层调试器：停在任一层读取/修改状态后单步继续
- Pulse 流程自动扫描各层寻找恢复正确答案的最小编辑
- Agent 沙盒让模型提出并应用对自身权重的编辑

## 适用场景

- 调试本地 LLM 在特定问题上的内部行为
- 对运行中模型的权重做可回滚的实验性修改
- 研究模型各层激活与专家路由情况
- 让模型在沙盒中尝试修改自身权重并验证

## 场景标签

 · 领域:LLM 工具/模型调试与可解释性

## 证据(README 行号)

> L13: **live-weights** lets you change the weights of a local LLM while it is running. Ask a question, change a number, a
> L134: You need Linux, root, Python 3 and a GGUF model already running on **Gufo**, the engine this was developed on. The
> L57: As far as we know, this is the first debugger for language models that works from the outside, like gdb: it attache

## 星数曲线

```mermaid
xychart-beta
    title "Aero-by-AI/live-weights 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 0 --> 292
    line [6, 9, 12, 120, 163, 266]
```

2026-12-24 6 → 2026-12-30 266（+260）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `cb811c7fba63` · [字段定义](../../DATASET.md)*
