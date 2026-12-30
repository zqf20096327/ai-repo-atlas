# mshojaei77/ReActMCP

⭐ 144 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/mshojaei77/ReActMCP) · 个人维护

**本地优先的个人 AI 助手：ReAct agent 经 MCP 调用模型与工具完成任务**

ReActor 是本地优先的开源个人 AI 助手，其 Python 引擎 ReActMCP 通过 Model Context Protocol 将 ReAct agent 连接到模型与工具，由 CLI 和 Python 服务运行（开发分支提供）。功能包括本地/托管模型配置、Exa 与 Firecrawl 网页研究、本地存储的对话与记忆、任务调度与审批、工具权限与成本控制。桌面应用仍在规划中，仓库未发布安装包；任务引擎需持续运行才能执行定时任务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 MCP 发现并调用工具，含权限策略与审批门控
- 支持 OpenAI、OpenRouter、Ollama、vLLM 或自定义 OpenAI 兼容端点
- 本地存储对话与记忆，支持导出与删除
- 网页研究：接入 Exa 搜索与 Firecrawl 抓取/提取

## 适用场景

- 用 CLI 以自然语言驱动 ReAct agent 完成研究类任务
- 配置本地推理（如 Ollama + qwen2.5:7b）减少对付费 API 的依赖
- 管理带权限审批与成本跟踪的个人任务与记忆

## 场景标签

`AI 助手` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L24: ReActor is designed to help people turn a request into work they can review. Its Python engine, **ReActMCP**, conne
> L45: |Local and hosted models|Available|Use OpenAI, OpenRouter, Ollama, vLLM or a custom OpenAI-compatible endpoint. Too
> L65: The Python services share the engine and local store. MCP lets the engine discover and call configured tools. Polic

## 星数曲线

```mermaid
xychart-beta
    title "mshojaei77/ReActMCP 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-30"]
    y-axis "stars" 143 --> 145
    line [144, 144]
```

2026-12-28 144 → 2026-12-30 144（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `896b112b7b77` · [字段定义](../../DATASET.md)*
