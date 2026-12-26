# Kiln-AI/Kiln

⭐ 5,360 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/Kiln-AI/Kiln) · [官网](https://kiln.app) · 组织维护

**团队协作的 AI 开发全流程工作台：评测、RAG、微调、合成数据**

Kiln 是覆盖 AI 开发闭环的桌面应用加 MIT 许可的 Python 库：在同一任务与数据集上运行评测、提示词优化、微调、RAG、多 agent 编排与合成数据生成。桌面应用供 PM、领域专家、QA 等非工程角色评分与添加数据，并自动同步 Git；Python 库将相同任务交付到生产，可集成 Pandas/Polars。本地运行，可自带 API key 或通过 Ollama 完全离线；内置 MCP server，可从 Claude Code、Codex 等 agent 操作 Kiln。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一数据集贯通评测、提示优化、微调、RAG、合成数据全流程
- Eval Builder 自动生成评测集，约 10 分钟对齐偏好
- 零代码微调 60+ 模型（Fireworks/Together/Vertex），含 serverless 部署
- 内置 MCP server，可从 Claude Code/Codex/OpenCode 远程操作

## 适用场景

- 团队协作地为模型输出打分并构建评测集
- 零代码微调模型并部署到生产
- 拖拽文档快速搭建带自动评测的 RAG
- 在笔记本中用 Python 库运行与集成 Kiln 任务

## 场景标签

`模型评测` `微调` `RAG` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L30: Kiln is a workbench for the full AI development loop: evals, optimization, prompts, RAG, fine-tuning, synthetic dat
> L47: - 🎛️ **Fine-Tuning** - Zero-code fine-tuning across 60+ models (Qwen, Llama, GPT, Gemini, …) on Fireworks, Together
> L91: - **190+ models tested across every provider.** Skip the guesswork — we've tested every model's capabilities across

## 星数曲线

```mermaid
xychart-beta
    title "Kiln-AI/Kiln 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 5292 --> 5366
    line [5298, 5301, 5303, 5305, 5311, 5314, 5317, 5321, 5326, 5327, 5329, 5331, 5334, 5336, 5337, 5338, 5340, 5341, 5342, 5345, 5349, 5350, 5351, 5356, 5357, 5359, 5360]
```

2026-11-27 5,298 → 2026-12-26 5,360（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `6408f03d9df2` · [字段定义](../../DATASET.md)*
