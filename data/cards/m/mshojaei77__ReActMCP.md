# mshojaei77/ReActMCP

⭐ 144 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/mshojaei77/ReActMCP) · 个人维护

**本地优先的个人 AI 助手，通过 MCP 让 ReAct agent 调用工具执行任务**

ReActor 是本地优先的开源个人 AI 助手，核心引擎 ReActMCP 用 Python 编写，通过 Model Context Protocol 连接 ReAct agent、模型与工具。当前以 CLI 与 Python API 形式提供，支持本地（Ollama、vLLM）与托管模型，内置本地存储的对话与记忆、任务调度、工具权限与成本跟踪，可搭配 Exa 搜索与 Firecrawl 抓取做网页研究。Windows 桌面应用与语音、computer use 等功能标注为规划中，仓库未发布打包安装程序，工具调用依赖所选模型能力。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 MCP 发现并调用工具，带权限策略与审批门控
- 支持 OpenAI、OpenRouter、Ollama、vLLM 或自定义 OpenAI 兼容端点
- 本地存储对话与记忆，支持导出与删除
- 任务引擎支持调度、状态检查与取消

## 适用场景

- 让 agent 替我完成检索并汇总资料的研究型任务
- 在本地保存对话与记忆并管理个人上下文
- 通过权限策略和成本跟踪控制 agent 的工具使用

## 场景标签

`AI 助手` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L24: ReActor is designed to help people turn a request into work they can review. Its Python engine, **ReActMCP**, conne
> L39: |Local and hosted models|Available|Use OpenAI, OpenRouter, Ollama, vLLM or a custom OpenAI-compatible endpoint. Too

## 星数曲线

```mermaid
xychart-beta
    title "mshojaei77/ReActMCP 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-29"]
    y-axis "stars" 143 --> 145
    line [144, 144]
```

2026-12-28 144 → 2026-12-29 144（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0f2192feabcb` · [字段定义](../../DATASET.md)*
