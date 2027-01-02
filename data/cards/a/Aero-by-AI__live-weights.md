# Aero-by-AI/live-weights

⭐ 323 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Aero-by-AI/live-weights) · [官网](https://aero-by-ai.github.io/live-weights/demo/) · 个人维护 · 中文 README

**给本地运行中的 GGUF 大模型做实时权重编辑与调试的工具**

面向在本地运行 GGUF 模型的开发者：不重新训练、不重新加载，直接修改已运行进程内存中的权重，随后即可提问对比前后差异，可从磁盘 GGUF 文件恢复任意或全部张量，也可将编辑导出回 GGUF。支持 Gufo 与 llama.cpp（llama-server）两种引擎，提供 47 个工具，覆盖激活追踪、层扫描、权重编辑、效果验证等阶段；带断点式 Debugger 与 Pulse 定位最小修复编辑；通过 MCP 可接入外部 agent（只读），沙箱内可让模型编辑自身权重。当前仅支持 Linux，以 root 运行，作者标注为实验性状态。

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

- 运行中直接改权重：改后立即提问，无需重载，可从 GGUF 文件恢复
- 47 个工具按 Ask/Region/Part/Edit/Approve/Keep/Lab 七阶段组织
- 类 gdb 的 Debugger：可在任意层暂停、读写状态、单步继续
- Agent 沙箱支持模型提出并验证对自身权重的编辑；MCP 接入时只读

## 适用场景

- 调试模型在某个问题上为何答错，尝试小幅权重修改并验证
- 做机制可解释性研究：追踪词在 40 层中的路径与专家使用
- 定位并应用最小修复编辑，导出为 GGUF 保留
- 在沙箱中让模型对自身权重提出编辑并做对照验证

## 场景标签

 · 领域:LLM 开发/调试与可解释性工具

## 证据(README 行号)

> L26: **live-weights** lets you change the weights of a local LLM while it is running. Ask a question, change a number, a
> L117: You need Linux, root, Python 3 and a GGUF model already running on **Gufo** or on **llama.cpp** (`llama-server`). 

## 星数曲线

```mermaid
xychart-beta
    title "Aero-by-AI/live-weights 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 354
    line [6, 9, 12, 120, 163, 266, 299, 323, 323]
```

2026-12-24 6 → 2027-01-02 323（+317）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `0ec0d951ca6a` · [字段定义](../../DATASET.md)*
