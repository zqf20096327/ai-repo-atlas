# microsoft/FreeHand

⭐ 15,404 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/microsoft/FreeHand) · [官网](https://microsoft.github.io/FreeHand/) · 组织维护 · 中文 README

**面向前沿模型的极简 agent harness：单 bash 工具自管上下文**

Freehand 是微软出品的编码/终端 agent harness，设计原则是把决策留给模型本身：仅提供约 200 词的描述性提示、一个 bash 工具、由模型自管上下文，外加显示上下文、成本与时间的仪表。配套桌面应用（beta）、浏览器界面与终端界面，支持流式 Markdown、会话恢复、按轮撤销、HTML 导出，并可通过 ACP v1 供编辑器接入。README 明确提示：无沙箱、无审批提示，命令以用户权限直接执行；弱模型场景下传统 harness 表现更好。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一 bash 工具 + 约 0.35K token 系统提示，模型自管上下文与超时
- 仪表实时显示上下文大小、token、成本与耗时
- 支持桌面应用、浏览器界面、终端 CLI 及 ACP v1 接入
- 接入 OpenAI/Anthropic/Bedrock/Azure/Vertex 等多种提供商

## 适用场景

- 在终端里让前沿模型直接完成编码与自动化任务
- 无头模式接入 Harbor 等基准评测框架
- 通过 ACP 让本地编辑器调用同一 agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: **An agent harness that leaves the decisions to the model.**
> L20: Freehand gives a frontier model a runtime description of about 200 words, one `bash` tool, and control over its own
> L216: |Any OpenAI-compatible Chat Completions API|`freehand --provider openai-chat --api-base <url> --model <id> --api-k

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/FreeHand 星数(近 24 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 0 --> 16849
    line [950, 1701, 2458, 3388, 6184, 9395, 9981, 10611, 11043, 11446, 12057, 12386, 12948, 13332, 13619, 13823, 14047, 14195, 14379, 14527, 14637, 14791, 14870, 15404]
```

2026-12-04 950 → 2026-12-31 15,404（+14,454）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3dd7c16a7e5f` · [字段定义](../../DATASET.md)*
